# 从零开始做 EduAgent：开发思路与步骤

## 先换一个视角：真实开发者不是“按课程顺序学完再做”

课程顺序是**按水平分层**的：先花 5 天讲 async、Pydantic、FastAPI、LangGraph，再开始做业务。真实开发是**按垂直切片**的：先让“上传一份简历 → 返回一份报告”从入口到出口跑通（哪怕全是假数据），再一块块把假零件换成真实现。

这样做的三个直接好处：

- 每一两天都有**能演示的东西**，反馈快、不容易放弃；
- 你会发现真正的问题出在接口/数据流上，而不是“某个 API 没学会”；
- 本地那套资料只在你**需要用到它的时候**才打开，不需要通读。

下面是我会用的做法，按阶段走，每个阶段都有“产出”和“验收”。

---

## 阶段 0｜需求和边界：先写一页纸（半天）

**做什么**：写 `docs/PRD.md`，只回答 6 个问题：

1. 用户是谁：学生上传 PDF 简历，想看自己简历哪里不行。
2. 输入输出：输入 PDF；输出 `review_id`，轮询得到 `status` + 六维分数 + 加权总分 + 带定位的问题清单 + 总评。
3. v1 **不做什么**（写下来！）比如：不做 MinIO 上传、不做前端、不做多租户、不做 SSE。
4. 验收标准（可测量）：一份样例 PDF 能产出 6 个维度、加权分、≥3 条带 `location` 的问题；错误输入有 400/413；任务失败有 `error_msg`。
5. 技术选型与版本：Python 3.12、FastAPI、LangGraph、Pydantic、SQLAlchemy async + PostgreSQL（或先 SQLite 过渡）。
6. 里程碑：6 个，每个都能演示。

**产出**：`PRD.md` + 一张“用户上传 → 轮询”的用例图。

---

## 阶段 1｜搭骨架：目录、字段表、第一张决策记录（半天）

**做什么**：

1. `git init`，按下面的约定建目录（这就是项目的“户型图”）：

```
backend/
  api/v1/resume.py        # 路由：只要接口，不要业务
  agents/resume/
    state.py              # 数据总线（TypedDict）+ 输出模型（Pydantic）
    prompts.py            # 提示词集中放，方便单独调试
    nodes.py              # 每个节点一个函数：state -> 部分 state
    graph.py              # 只做接线
  core/                   # llm_factory / retry / logger / exceptions
  db/                     # session、建表/迁移
  main.py                 # FastAPI 入口
tests/
docs/
```

2. 写 **State 字段表**（最容易犯错的文档，一张表定生死）：

| 字段 | 类型 | 谁写 | 谁读 |
|---|---|---|---|
| `pdf_local_path` | str | API | extract_text |
| `raw_text` / `page_count` | str / int | extract_text | structured |
| `structured` | dict | extract_structured | 六维、诊断、总评 |
| `dimension_scores` / `weighted_score` | list / float | run_six_dimensions | 诊断、总评 |
| `issues` / `summary` | list / dict | 诊断 / 总评 | 保存、API |

3. 写 3 行决策记录（`docs/decisions.md`）：为什么用 LangGraph、为什么简历 Agent 不用 checkpointer、为什么上传接口返回 202。

**产出**：目录 + 字段表 + `git commit` 第一条。

---

## 阶段 2｜Walking Skeleton：先让一条假链路跑起来（1 天）

**做什么**：不接 LLM、不接 DB、不读真 PDF，把**整条链路**先接通：

1. 一张最小 LangGraph 图：1 个节点，返回固定报告；
2. FastAPI：`POST /upload` 存临时文件 → 写一条 `processing` 到内存 dict → `create_task(ainvoke(...))` → **立即返回 202**；`GET /reviews/{id}` 查内存 dict；
3. 用 `httpx`/`pytest` 写 2 个测试：上传返回 202、轮询最终 `done`。

**验收**：`curl` 能跑出假报告。**这一步的价值**：此后所有工作都只是“把假零件换成真零件”，结构不再变。

---

## 阶段 3｜定数据形状：Schema + Prompt 原型验证（0.5–1 天）

**做什么**：

1. 按字段表写 Pydantic 模型：`ResumeStructured`、`DimensionScore`、`IssueItem`、`IssueList`、`ResumeSummary`，以及 `ResumeState`（只放用到的字段）；
2. 写提示词，然后**用一个独立小脚本**（不要放进图）验证“模型能不能按 Schema 返回”：

```python
llm = get_structured_llm("resume", ResumeStructured)
obj = await llm.ainvoke([SystemMessage(...), HumanMessage(...)])
```

3. 这是 **spike（探针）**：写成不成就改 Prompt/换模型，别在节点里反复跑了才发现。

**验收**：同一份样例文本，连续 3 次都能通过 Pydantic 校验。

---

## 阶段 4｜第一个真切片：`extract_text` → `extract_structured`（1–2 天）

**做什么**：

1. 纯函数 `read_pdf(path)`（PyMuPDF）：输出 `raw_text`、`page_count`；先单栏、再双栏（按 x 坐标分成左右两栏分别按 y 排序）；空 PDF 抛 `ValueError`；
2. 节点 `extract_text_node` 把这个纯函数包一层（同步阻塞代码放到 `to_thread`）；
3. `extract_structured_node`：调 LLM + Pydantic 校验 + 失败重试 1 次；
4. 测试：单栏 PDF、双栏 PDF、空 PDF、非 PDF 文件。

**验收**：一条命令能从 PDF 得到 `structured` 字典，且双栏文本不乱序。

---

## 阶段 5｜核心算法：六维并行评分（1 天）

**做什么**：

1. 把 `SIX_DIMENSIONS`（6 个 weight + focus）放在 `prompts.py`，启动时断言权重和为 1；
2. 写 `review_one_dimension(dim, state) -> dict`：一次 LLM 调用 + 校验 + 重试一次 + 二次失败返回 50 分和“建议人工复核”；
3. `run_six_dimensions_node`：`asyncio.gather` 发 6 个协程，算加权总分；
4. **先写测试再实现**：正常 6 次调用；一项失败时调用 7 次、总分公式 `80-(80-50)*0.3=71`；权重被外部覆盖时抛错。

**验收**：测试全绿，`weighted_score` 正确。

---

## 阶段 6｜补完整图 + 真持久化 + 真 API（1–2 天）

**做什么**：

1. `diagnose_issues_node`（先 Think 得整体分析，再让模型输出 `IssueList`，按 high/medium/low 排序）、`generate_summary_node`、`save_results_node`（更新 DB 为 `done`）；
2. `graph.py` 接全部节点（MinIO/下载节点可先空跑），`compile()`，用 `ainvoke` 跑全图；
3. 建表 `resume_reviews`；`POST /upload` 从内存 dict 换成真 DB（INSERT processing），`GET` 从 DB 读；
4. 失败路径：完成回调里把 `processing` 改 `failed`（`WHERE status='processing'` 幂等）；查询时 15 分钟超时判死；所有查询带 `student_id`；
5. 清理临时文件。

**验收**：重启服务后还能查到结果；另一个用户查不到（404）；坏 PDF 最终是 `failed` 且不泄露正文。

---

## 阶段 7｜工程化加固（1 天，但别省）

**做什么**：

- `pydantic-settings` 配置（`.env.local`，密钥不进代码）；
- 结构化日志（review_id 贯穿）、统一异常处理；
- `Retry` 三层兜底（调用级重试 → 节点级降级 → 接口级兜底）；
- 输入校验：非 PDF、空文件、>20MB、`file.filename` 可能为 `None`；
- 响应模型（`response_model`）、README（怎么装、怎么起、怎么测）、一个 `scripts/verify_resume.py` 端到端脚本。

**验收**：`pytest` 全绿 + README 三步启动。

---

## 阶段 8｜复制模式到其余 Agent（每个 2–3 天）

每个 Agent 都走**同一套切片流程**：字段表 → Schema/Prompt spike → 纯函数 → 节点 → 图 → API → 测试 → 评审。区别只在各自的核心难点：

| Agent | 先做的难点 | 建议顺序 |
|---|---|---|
| QA（RAG） | 检索质量 | 先做**离线建库脚本**（读文档→分块→向量→入库）并单独测试检索；再包成 `knowledge_base.retrieve()`；最后才是分类/HyDE/多 Query 节点和图。先用内存/关键词跑通，再换 Milvus + BGE-M3 + Reranker |
| Exam | 三轨并行 + HITL | 先写**最小 interrupt/resume demo**（`MemorySaver` + `Command(resume=...)`，20 行）；再做 Word 解析、客观题规则、简答题/代码题 LLM、薄弱点、教师确认发布 |
| Interview | 状态机 | 先用枚举 + 规则写“阶段推进”纯函数并测；再让 LLM 只负责“出题/评估/回应”；SSE 最后接 |
| Orchestrator | 路由与串联 | 先规则拦截 → LLM 六类意图 → 单 Agent 调用；最后 `pipeline`（简历→面试，<60 分中止）和统一 SSE 入口 |
| 前端 | —— | 最后做。之前全部用 `curl`/`httpx` 验收 |

---

## 阶段 9｜评测与“能讲出来”（1–2 天）

- 造 5–10 条小数据集（不同质量简历、不同问题），跑完记录分数/命中率/耗时，放 `docs/eval.md`；
- 写 1 页 STAR 稿（每个 Agent 一段）：S 场景、T 任务、A 2–3 个技术动作、R 一个数字；
- 做一次“停电演练”：合上代码，白板画图和讲 3 分钟。

---

## 贯穿全程的工作方式（比上面任何一步都重要）

1. **切片卡**：每个任务先写 6 行——目标 / 输入 / 输出 / 依赖 / 验收 / 预计≤半天。一次只做一张卡。
2. **先红后绿**：先写一个失败的测试/一个会报错的调用，再写实现让它通过。
3. **一个切片一个 commit**：`feat(resume): extract text from pdf (single column)`；回滚和回溯都容易。
4. **5–15–30 分钟卡点规则**：5 分钟查文档 → 15 分钟写最小 spike → 30 分钟还没结论就**简化设计**（例如先用 SQLite / 关键词检索 / 假数据），把问题记进 `docs/decisions.md` 继续推进。
5. **资料只在需要时打开**：做哪个切片，才看对应那 1–2 份课件/源码；完整代码只在你**自己写完并通过测试后**拿来 diff，对照自己漏了什么（这才是“参考”，不是“抄”）。
6. **每天收尾 5 分钟**：更新 `PRD` 上的勾、写一句“今天解决了什么”，约 30 行内。

---

## 时间与范围建议

| 你的时间 | 做完什么 |
|---|---|
| 7 天 | 阶段 0–7 全部：简历 Agent 端到端 + PG + 测试（就是前面 7 天冲刺的“做项目版”） |
| 2 周 | 再加 QA RAG（哪怕先用内存向量/关键词检索） |
| 4 周 | 再加 Exam、Interview、Orchestrator、Vue 前端、评估 |

**今天就能做的第一件事**（2 小时）：建 `docs/PRD.md` 写 10 行 → 建目录 `git init` → 写那张 State 字段表 → 画出 `upload → 轮询` 时序图。
