---
tags: [rag, weknora, tag-retrieval, faq, retrieval-evaluation, chunk, map-reduce, duckdb, agent]
created: 2026-11-09
updated: 2026-11-09
---

# WeKnora 知识检索、标签召回与大数据量总结

## 一、核心结论

WeKnora 里 FAQ 与上传文档**不是同一个东西，但共用底层 Chunk 存储和检索引擎**。文档标签召回是"先把标签解析成文档 ID，再在文档范围内检索"的**前置范围限定**，不是"召回后再按标签过滤"。大数据量的精确统计/总结不能依赖 top-k 召回，必须用结构化聚合（SQL/DuckDB）或全量遍历。

## 二、FAQ 与文档知识库的关系

| 维度 | FAQ | 上传文档 |
|------|-----|----------|
| KB 类型 | `faq` | `document` |
| 数据来源 | 用户录入的结构化问答（标准问/相似问/反例/答案） | 文件解析后自动分块 |
| Chunk 类型 | `chunk_type = "faq"` | `text` / `image_ocr` / `summary` 等 |
| Metadata | `FAQChunkMetadata`（问答结构） | 文档元数据（AI 生成问题等） |
| 索引内容 | 由问题合成，**反例永不参与索引** | 原文片段 |
| 检索后处理 | 反例过滤、迭代召回、标签两级优先、FAQ 直接回答 | 常规融合、阈值、rerank |

关键点：

- 一个 FAQ 条目 = 一条 `Chunk`，归属 KB 里类型为 `faq` 的 `Knowledge`。
- FAQ 的 `Content` 由标准问/相似问拼成（`buildFAQChunkContent`），不是原文。
- 文档是"原文被切块"，走 DocReader 解析管线。
- 两者可共存于同一检索范围；范围内只要有 FAQ 库，反例过滤就生效。

## 三、文档多标签召回逻辑

1. 请求带 `tag_ids`（文档标签，按 KB 隔离），来自 `@标签` / `mentioned_items` / `knowledge-search`。
2. 按 KB 归并标签：`mergeTagScopesByKB`。
3. 标签 → 文档 ID，**OR 语义**（命中任一标签即可）：

```sql
SELECT DISTINCT knowledges.id
FROM knowledges
JOIN knowledge_tag_relations ktr ON knowledges.id = ktr.knowledge_id
WHERE knowledges.tenant_id = ? AND knowledges.knowledge_base_id = ?
  AND ktr.tag_id IN (?)
```

4. 生成 `SearchTarget{Type: Knowledge, KnowledgeIDs: <命中文档>, ScopeTagIDs, DisableRecallThresholds: true}`。
5. 检索后端按 `knowledge_id IN (...)` 做**硬过滤**（Milvus / ES / Doris）。
6. `DisableRecallThresholds` 把阈值降到 0，避免标签范围内候选被清空，最终交 rerank 排序。

要点：

- 文档标签是**文档级、多对多**，存在 `knowledge_tag_relations`，不写 chunk 的 `tag_id`。
- 命中任一标签 → 整篇文档进入范围，其所有 chunk 都可召回。
- 标签的作用是"缩小范围"，不是加权或二次过滤。
- FAQ 库走另一条路：直接用 `TagIDs` 过滤 chunk 的 `tag_id`（单标签）。

## 四、FAQ 标签两级优先召回

`first_priority_tag_ids`（一级）永远排在 `second_priority_tag_ids`（二级）前：

1. 两组标签 `seq_id` 转 tag UUID。
2. **分两次并发检索**：一级、二级各跑一次 `HybridSearch`，各自用 `TagIDs` 限定范围——避免一级结果在 TopK 截断时被高分二级结果挤掉。
3. 合并：先追加全部一级结果，再追加二级并去重。
4. 排序：一级=0、二级=1、无标签=2；先按级别升序，同级别按相似度降序。
5. 按 `match_count` 截断。

一句话：一级命中优先返回，二级次之，同级按相似度排序；标签是"限定范围"，不是给所有结果打分。

## 五、文档与 FAQ 的"二次过滤"能力差异

- **FAQ 独有**：反例问过滤、结果不足时的迭代召回、标签两级优先排序。
- **文档只有常规收尾**：融合去重、阈值过滤、rerank，不是"按内容再筛一遍"。
- **文档标签是前置范围**，进去后不再按标签二次筛或加权。

结论：文档标签只是缩小范围，没有 FAQ 那套基于内容/优先级的二次过滤。

## 六、标签外负例测试参数构造

测试集条目：

```json
{
  "id": "tag_negative_001",
  "kb_id": "kb-xxx",
  "query": "退款期限是多久？",
  "tag_scope_names": ["发票政策"],
  "expected_doc_ids": [],
  "forbidden_doc_ids": ["doc-refund-2024", "doc-refund-2023"],
  "test_type": "out_of_scope_negative"
}
```

运行时把 `tag_scope_names` 按语料的 `tag_names → tag_ids` 映射成真实 ID，调 `/knowledge-search`：

```json
{
  "query": "退款期限是多久？",
  "knowledge_base_ids": ["kb-xxx"],
  "tag_ids": ["tag-invoice"],
  "match_count": 10,
  "rerank": {"enabled": false}
}
```

- 单库用 `tag_ids`；多库必须用 `mentioned_items: [{"id":"tag-invoice","type":"tag","kb_id":"kb-xxx"}]`，否则标签无法附着。
- 判定看 `FalsePositiveRate`：返回结果里出现 `forbidden_doc_ids` 的比例，应为 0。

构造要点：

- 无关标签下**必须有文档**，否则范围为空、检索直接空结果，负例永远通过。
- 标签下文档要与 query 话题无关，否则可能被合法召回。
- 不能用"结果非空"判失败（范围内阈值被关，可能返回低分 chunk），只能看 `forbidden_doc_ids`。
- 负例真正能抓的 bug：`tag_ids` 未生效/被静默丢弃/附着到错误 KB，导致退回全库检索召回 forbidden 文档。

## 七、召回粒度与条数上限

- 召回粒度是 **chunk**，不是整篇文档。每条 `SearchResult` 的 `id` 是 `chunk_id`，另带 `knowledge_id`、`chunk_index`、`parent_chunk_id`。
- `match_count` 数的是 **chunk 条数**，不是文档数；同一篇文档可占多条结果。想要"一篇文档一个名额"需开 `parent_slot_aggregation`。
- `/knowledge-search`：`match_count` 上限 **200**，不传默认 **50**；`rerank.top_k` 上限 200；底层召回池 `maxRetrievalPoolSize = 500`。
- `/faq/search`：默认 10，上限 50。
- 上下文扩展（parent/相邻/关联 chunk）仍是分块级补充，不会返回整篇文档。

## 八、query 能否自动推断标签

不支持。标签范围必须显式给：`tag_ids` / `mentioned_items` / `@标签`。检索时不做"读题意→猜标签→召回"。

- 自动打标签只在**入库/解析阶段**发生，从已有标签里挑，**不会新建**。
- `query_expansion` 只扩展检索文本，不产生标签。
- 要做 query→标签，需要在调用方或新增一层分类，把结果塞进 `tag_ids`。

## 九、大数据量总结方案（不改源码）

核心：不要指望一次请求把全量数据塞进模型，按数据形态"先压缩/聚合，再总结"。

### A. 海量非结构化文档

| 方案 | 做法 | 适用 |
|------|------|------|
| Wiki 模式 | 入库时 LLM 生成摘要页/目录，后续基于 wiki 页面总结 | 文档集合长期复用 |
| 智能推理 + 技能沙箱 | 数据放 `/workspace`，脚本分批读取/统计/摘要，产物写 `/workspace/output` | 平台内批处理 |
| 平台外编排 | 分批调 `/knowledge-search`（≤200）或 `read_document`（≤100/页），分批总结再归并 | 最可控 |

### B. 单个超长文档

`read_document` 分页读（≤100 chunk/次）或用 `query`/`regex` 定位，分段总结后合并；也可用沙箱脚本先切分抽取。

### C. 结构化大表（CSV/Excel）

用内置数据分析智能体的 `data_schema` + `data_analysis`（DuckDB），**先用 SQL 聚合**，再让 LLM 只对结果做总结。最省 token。

### 通用调参与限制

- 检索广度：`knowledge-search` 的 `match_count` ≤200；Agent `search_knowledge` 单次 `limit` ≤30、送重排候选 ≤200，需多次查询。
- 降重复：开 `parent_slot_aggregation`。
- 规划：`thinking` / `todo_write` 先列任务；长轮次有上下文压缩。
- 批处理：自动化定时跑（单任务默认 30 分钟、最长 4 小时，每进程并发 4）。
- 工具输出有预算截断、模型有上下文窗口，"分批 + 归并"是硬约束。

## 十、场景：按条件求和（如 xx证券 2026 年被扣多少分）

本质是**结构化聚合**，不是"检索+总结"：RAG 是 top-k、不保证穷尽；求和要求遍历全部匹配记录逐条累加。

| 方案 | 做法 |
|------|------|
| 首选（结构化） | 整成表（机构/年份/扣分事由/分值/日期），上传 CSV/Excel，用 `data_analysis` 跑 `SELECT SUM(分值) WHERE 机构 LIKE '%xx证券%' AND 年份 = 2026` |
| 文档形态 | 一条记录一个文档/chunk，用标签标机构/年份；平台外按标签取文档 ID，分页遍历全部匹配项，代码累加 |
| 仅概括描述 | 才用 RAG/Wiki 回答"主要被扣分的原因"这类问题 |

标签帮不上的原因：文档级标签只缩范围、不含数值、定位不到某一行；范围内仍需穷尽读取再求和。

## 十一、场景：月度监管处罚动态分析报告

`帮我写一份 2026 年 7 月份的监管处罚动态分析报告` 是"时间过滤 + 汇总统计 + 成文"三段式：

1. **数据表格化**：字段 `日期 / 机构 / 处罚类型 / 罚金 / 扣分 / 事由 / 地区 / 来源`。
2. **DuckDB 统计**（不靠模型数）：

```sql
SELECT COUNT(*), COUNT(DISTINCT 机构), SUM(罚金), SUM(扣分)
FROM dataset WHERE 日期 >= '2026-07-01' AND 日期 < '2026-08-01';

SELECT 机构, COUNT(*), SUM(罚金) FROM dataset
WHERE 日期 >= '2026-07-01' AND 日期 < '2026-08-01'
GROUP BY 机构 ORDER BY 2 DESC LIMIT 10;

SELECT strftime(日期,'%Y-%m') m, COUNT(*), SUM(罚金) FROM dataset
WHERE 日期 >= '2026-06-01' AND 日期 < '2026-08-01' GROUP BY m;
```

3. **定性素材**：`search_knowledge` / `wiki_search` / `read_document` 取典型案例。
4. **分段成文**：按章节分段生成再拼，避免输出截断；产物写 `/workspace/output`。
5. **周期化**：用自动化每月初跑同一模板。

坑：日期必须是结构化字段；"动态"必须做环比/同比；别用标签或 top-k 当全量；若一篇大文档装多条记录，先 ETL 拆成一行一条。

## 十二、Agent 编排能力边界

**没有确定性编排（DAG/工作流画布）**：

- `quick-answer`：固定 RAG 管道，改不了流程。
- `smart-reasoning`：ReAct 循环，模型自选工具、自定次数。
- 类型预设（`rag-qa` / `wiki-qa` / `hybrid-rag-wiki`）只是表单预填，不是流程编排。
- 自动化是定时任务，不是步骤图。

"前置打标 → wiki/RAG" 这种固定顺序，平台拼不出来，顺序由模型决定。可用扩展点：

| 扩展点 | 说明 | 可靠性 |
|--------|------|--------|
| 自定义 Skill | `SKILL.md` + 脚本做打标/查重，提示词要求先跑 | 中（模型决定） |
| MCP 工具 | 打标逻辑做成外部 MCP 服务 | 中 |
| 平台外编排 | 调用方先分类/查建标签得 `tag_ids`，再调 `/knowledge-search` 或 `/agent-chat` | 高（推荐） |
| 多智能体协作 / 自动化 | 拆子任务或定时跑 | 模型驱动 |

关键限制：现成的"生成标签"只有入库阶段的自动打标，只从已有标签挑、不新建，也不是查询时做的。严格可控的"前置打标→RAG"要放在调用层或技能脚本里。

## 十三、易错点与限制

- 文档标签是文档级，不是 chunk 级；`hybrid-search` 直接过滤 chunk 的 `tag_ids` 主要对应 FAQ/旧单标签链路，别用来测文档多标签。
- 文档标签过滤在召回前生效，`Leakage@k` 天然接近 0；真正敏感的是 `Hit@k` / `ScopeRecall@k`。
- `match_count` 数 chunk 不数文档；要按文档去重得自己按 `knowledge_id` 处理。
- 精确数值（金额、分数、数量）必须用 SQL/脚本穷尽聚合，LLM 只负责表达。
- 标签只圈范围，不承载数值，不能替代聚合。
- 没有 query→标签推断，也没有可视化编排；强流程放调用层。

## 十四、相关笔记

- 索引：[[_MOC-ragas|🗺️ Ragas 知识地图]]
- 输入准备：[[01-输入准备-文档格式与Markdown优势]]
- 测试集生成：[[02-测试集生成-多跳查询与知识图谱构建]]
- 质量评估：[[03-质量评估-多跳测试集元评估与清洗]]
- Agent 工程：[[_Agent工程大纲|🧰 Agent 工程大纲：Skill / MCP / Harness]]
