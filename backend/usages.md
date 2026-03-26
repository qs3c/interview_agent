`backend/chatApp/agent_service` 是项目中封装底层大模型（LLM）调用、提供 AI 智能体服务的核心基础包。

通过全局搜索该包的引入情况，在当前后端项目中，主要有以下 **3 个地方（按业务逻辑可归为两类场景）** 调用了 `agent_service` 提供的能力。

---

### 场景一：在面试过程引擎中调用（实时生成面试题）

当用户正在进行模拟面试，系统需要根据用户的回答实时生成下一个问题时，会调用面试智能体（Interview Agent）。

**调用位置 1**：`backend/api/handler/interview/mianshi/engine.go` (面试引擎核心逻辑)

*   **引入的包**：`ai-eino-interview-agent/chatApp/agent_service/interview`
*   **具体调用链路**：
    1.  在用户建立 SSE 连接开始面试后，会启动 `RunInterviewLoop` 循环。
    2.  循环内调用 `interview.NewInterviewAgentService(userID)` 初始化服务实例。
    3.  通过 `selectAgentType(session)` 决定调用哪个细分的领域模型（比如是 Java 面试还是 MySQL 面试专属模型 `interview.SpecializedJava`）。
    4.  核心调用点代码段：
        ```go
        // 调用智能体生成一道问题 (流式回调)
        err := agentSvc.RunInterviewWithCallback(ctx, agentType, session.HasResume, prompt, func(message string) error {
            // ...处理流式返回的结果块...
        })
        ```
    5.  引擎拿到 AI 生成的问题后，再通过 SSE 推送给前端展示。

---

### 场景二：在面试结束后生成总评估报告/回答报告

当用户结束一场面试，或者请求查看历史面试报告时，系统需要调用评估智能体来汇总之前的问答记录，并生成打分报告。这部分逻辑既有同步触发，也有通过 MQ（消息队列）异步触发的情况。

**调用位置 2：API 接口直接兜底生成**
`backend/api/handler/interview/mianshi_service.go` (HTTP 接口层)

*   **引入的包**：`ai-eino-interview-agent/chatApp/agent_service/evaluation`
*   **调用一**：在 `GetMianshiEvaluation`（获取整场面试综合报告）接口中。如果数据库没查到已缓存的报告，会当场调用 AI 兜底生成：
    ```go
    // 如果没获取到面试评估报告则进行评估（同步调用）
    resp, err := evaluation.GenerateRecordEvaluation(ctx, userId, reportID)
    ```
*   **调用二**：在 `GetMianshiAnswerRecord`（获取每道题的详细点评）接口中。和上面类似，如果没查到数据，会调用 AI 补全：
    ```go
    // 如果数据库中获取失败则调用智能体生成答题评估（同步调用）
    resp, err := evaluation.GenerateAnswerRecordEvaluation(ctx, userId, uint64(reportId))
    ```

**调用位置 3：MQ 消费者异步生成 (主流程)**
`backend/internal/mq/consumer.go` (消息队列消费者)

*   **引入的包**：`ai-eino-interview-agent/chatApp/agent_service/evaluation`
*   **具体调用链路**：
    当面板发出面试结束的信号后，为了不让用户在前台死等缓慢的大模型生成完报告，系统将任务扔进了 Redis 队列。随后 Consumer 在后台接盘：
    1.  如果收到 `MessageTypeEvaluationReport` 消息，调用处理函数：
        ```go
        // 调用评估服务生成整场综合报告
        _, err := evaluation.GenerateRecordEvaluation(ctx, uint(userID), uint64(reportID))
        ```
    2.  如果收到 `MessageTypeTopicEvaluation` 消息，调用处理函数：
        ```go
        // 调用评估服务生成每道题的详细答题报告
        _, err := evaluation.GenerateAnswerRecordEvaluation(ctx, uint(userID), uint64(reportID))
        ```

---

### 总结
整个架构非常清晰地将“大模型如何配置/编排图节点”隔离在 `agent_service` 内部。
外部的高层业务主要从两个口子调用它：
1.  **交互引擎 (`mianshi/engine.go`)**：在面试时同步、流式地调用以获取 AI 动态提问。（依赖 `agent_service/interview` 包）
2.  **API/MQ 的后处理 (`mianshi_service.go`, `consumer.go`)**：在面试结束后，调用 AI 进行总结评估打分。优先用 MQ 异步跑，必要时在接口处兜底同步跑。（依赖 `agent_service/evaluation` 包）
