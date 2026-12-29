# 简历审查 Agent 设计

## State 字段表（v1）

| 字段 | 类型 | 谁写（产出节点） | 谁读（消费节点） | 说明 |
|---|---|---|---|---|
| review_id / student_id / tenant_id | str | API 接口 | 保存节点、日志 | 请求上下文 |
| pdf_local_path | str | API 接口 | extract_text | 临时 PDF 路径 |
| raw_text / page_count | str / int | extract_text | extract_structured、六维评审、诊断、总评 | PDF 全文与页数 |
| structured | dict | extract_structured | 六维评审、诊断、总评、保存 | ResumeStructured.model_dump() |
| dimension_scores | list[dict] | run_six_dimensions | 诊断、总评、保存 | 6 条，含 key/name/weight/score/issues/suggestions |
| weighted_score | float | run_six_dimensions | 诊断、总评、保存 | Σ score×weight |
| issues | list[dict] | diagnose_issues | 生成总评、保存 | 按 high>medium>low 排序 |
| summary | dict | generate_summary | 保存 | ResumeSummary.model_dump() |
| structured_output / fallback_used | dict / bool | save_results | 上层调用方 | 完整结果附件 |

## 节点表

| 节点 | 一句话职责 | 返回的 state 键 |
|---|---|---|
| extract_text | PDF → 全文文本（处理双栏） | raw_text, page_count |
| extract_structured | 文本 → 结构化简历（LLM + Pydantic 校验） | structured |
| run_six_dimensions | 六维度 asyncio.gather 并行评分 + 加权总分 | dimension_scores, weighted_score |
| diagnose_issues | Think 分析 → IssueList，按优先级排序 | issues |
| generate_summary | 亮点 / 改进方向 / 综合评语 / 岗位匹配 | summary |
| save_results | 写 DB status=done，清理临时文件 | structured_output, fallback_used |

## 默认规则（先写死，后面不踩坑）
- 无 Reducer 注解的字段 = 新值覆盖旧值；每个字段只由**一个**节点写。
- messages 在 v1 用不到，先不放进 State。