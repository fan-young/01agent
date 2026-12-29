1. 用户是谁：学生上传 PDF 简历，想看自己简历哪里不行。
2. 输入输出：输入 PDF；输出 `review_id`，轮询得到 `status` + 六维分数 + 加权总分 + 带定位的问题清单 + 总评。
3. v1 **不做什么**（写下来！）比如：不做 MinIO 上传、不做前端、不做多租户、不做 SSE。
4. 验收标准（可测量）：一份样例 PDF 能产出 6 个维度、加权分、≥3 条带 `location` 的问题；错误输入有 400/413；任务失败有 `error_msg`。
5. 技术选型与版本：Python 3.12、FastAPI、LangGraph、Pydantic、SQLAlchemy async + PostgreSQL（或先 SQLite 过渡）。
6. 里程碑：6 个，每个都能演示。
## 里程碑

1. Walking Skeleton：上传 PDF，返回 review_id，轮询得到假报告。
2. Schema + Prompt：文本能够稳定转换为结构化简历。
3. PDF 解析：支持单栏、双栏和错误 PDF。
4. 六维评分：并行评分并计算加权总分。
5. 完整 Agent：问题诊断、总评生成、失败处理。
6. 持久化和工程化：数据库、配置、日志、测试和端到端脚本。

## 用户用例图

```mermaid
sequenceDiagram
    participant Student as 学生
    participant API as FastAPI
    participant Task as Resume Agent
    participant DB as Database

    Student->>API: POST /upload PDF
    API->>DB: 创建 processing 记录
    API-->>Student: 202 Accepted + review_id
    API->>Task: 启动后台任务
    Task->>Task: 解析、评分、诊断、生成总评
    Task->>DB: 保存 done 或 failed
    Student->>API: GET /reviews/{review_id}
    API->>DB: 查询结果
    API-->>Student: status + report