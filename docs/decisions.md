# 决策记录（ADR）

## D-001 用 LangGraph 而不是手写 async 流水线
- 日期: 2026-12-29
- 决定: 用 LangGraph StateGraph 组织节点，节点是 `func(state) -> 部分state` 的纯函数，graph.py 只负责接线。
- 为什么: 节点只返回增量、由框架合并；换 `ainvoke/astream` 统一调用；后面 Exam 要 `interrupt`、QA 要条件边时不用重写骨架。
- 替代方案: 手写 `async def run(state): ...` 顺序调用（v1 最简单，但无法复用流式/中断/可视化）。
- 代价: 多一层概念（State、Reducer、compile），需要学 LangGraph。

## D-002 简历 Agent 不配 checkpointer
- 日期: 2026-12-29
- 决定: `builder.compile()` 不传 checkpointer，无 `interrupt`。
- 为什么: 一次性任务，没有人工中断，不需要断点恢复；进度用数据库 status（processing/done/failed）表示即可。
- 替代方案: 配 MemorySaver/PostgresSaver 支持恢复（本项目不需要，增加复杂度）。
- 代价: 进程崩溃后无法续跑，只能靠“查询时 15 分钟超时”标 failed，让用户重传。

## D-003 上传接口返回 202 + review_id，不等待结果
- 日期: 2026-12-29
- 决定: `POST /upload` 校验并发文件 → 写 processing → `asyncio.create_task` 后台跑图 → 立即 202 返回 review_id；客户端轮询 `GET /reviews/{id}`。
- 为什么: 六维并行要调 6 次 LLM，30–60 秒，同步等会占住连接、被网关超时；202 Accepted + 轮询符合 HTTP 语义。
- 替代方案: 同步返回结果（简单，但体验差且易超时）；WebSocket/SSE 推状态（v1 不做）。
- 代价: 客户端要写轮询；后台任务要用模块级集合保留强引用，失败要走回调标 failed。