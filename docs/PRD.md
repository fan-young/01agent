1. 用户是谁：学生上传 PDF 简历，想看自己简历哪里不行。
2. 输入输出：输入 PDF；输出 `review_id`，轮询得到 `status` + 六维分数 + 加权总分 + 带定位的问题清单 + 总评。
3. v1 **不做什么**（写下来！）比如：不做 MinIO 上传、不做前端、不做多租户、不做 SSE。
4. 验收标准（可测量）：一份样例 PDF 能产出 6 个维度、加权分、≥3 条带 `location` 的问题；错误输入有 400/413；任务失败有 `error_msg`。
5. 技术选型与版本：Python 3.12、FastAPI、LangGraph、Pydantic、SQLAlchemy async + PostgreSQL（或先 SQLite 过渡）。
6. 里程碑：6 个，每个都能演示。