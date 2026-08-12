# CS 领域检索策略与数据源协议

## 数据源分级(按 CS 优先序)

| 数据源 | 角色 | 说明与要点 |
|---|---|---|
| **arXiv** | 主源 | CS/AI 预印本的登记处(registry of record)。搜索 `http://export.arxiv.org/api/query`,Atom XML 返回;**限速:每 3 秒 1 次请求、单连接**(ToU 硬约束,禁止多机器/多连接并行绕过);429 退避 3 秒重试,最多 3 次;5xx 直接放弃。查 arXiv ID 用 `?id_list={id}`,标题搜索用 `?search_query=ti:"{title}"&max_results=5`,标题相似度 >= 0.70 才算命中 |
| **DBLP** | 权威书目 | 会议/期刊收录的权威索引(NeurIPS/ICML/CVPR/ACL/SIGCOMM/OSDI…),区分预印本与正式发表。`https://dblp.org/search/publ/api?q={query}&format=json` |
| **Semantic Scholar** | 交叉验证 | DOI 优先查 `https://api.semanticscholar.org/graph/v1/paper/{DOI}`,标题搜索兜底;用于去重与引用网络(该文被谁引、引了谁) |
| **OpenAlex** | 交叉验证 | 开放索引,DOI 优先,标题兜底;补充覆盖非 arXiv 工作 |
| **ACM DL / IEEE Xplore** | 补充 | 覆盖无预印本的工作(部分系统/硬件/安全领域);付费墙高,标题+摘要级别信息通常够验证引用 |
| **Google Scholar** | 最后手段 | 覆盖最全但反爬严格、无官方 API;只用于人工核查,不用于批量检索 |

**检索顺序建议**:arXiv(宽)→ DBLP(确认正式发表)→ S2(去重/引用网络)→ OpenAlex
(补齐)。同一篇论文的 preprint 版与 conference/journal 版,以**正式发表版**为准,
标注 arXiv ID 作为可复现凭证。

## 关键词构造模式(CS 专用)

**Pattern 1: 方法 × 任务**
- "retrieval augmented generation" + "question answering"
- "KV cache compression" + "long context"

**Pattern 2: 方法 × 数据集/benchmark**
- "chain of thought" + "GSM8K"
- "LoRA" + "GLUE"

**Pattern 3: 机制 × 评估/局限**
- "RLHF" + "reward hacking"
- "prompt injection" + "benchmark"

**Pattern 4: benchmark 家族 × 技术**
- "MMLU" / "HumanEval" / "SWE-bench" + 方法名
- 追 benchmark 的 leaderboard 与 paper-with-code 页面,看谁在上面、用什么方法

**Pattern 5: 知名团队/作者 × 方向**(brief 点名时)
- "DeepSeek" + "MoE"
- "Lilian Weng" + "agent"(用于找综述/博客指引,博客不算正式引用)

**Pattern 6: 引用网络**(已找到核心论文后)
- 提取核心论文的关键词;搜它引了谁(往旧)和谁引了它(往新,看后续进展)
- arXiv 的 "similar papers"、S2 的 citations/references API

每个视角至少用 1-2 个模式;3-5 个视角 × 2 轮是下限,覆盖度决定上限,无硬性配额。

## 多视角侦察(Phase 1 蓝图落地)

围绕 brief 生成 3-5 个搜索视角,每个视角有独立问题与关键词:

1. **主流学派**:谁在推进这个方向,用什么方法;代表性方法与它们的关系
2. **批评与反例**:谁质疑它,拿什么反证(复现失败、benchmark 崩溃、局限分析)
3. **相邻领域**:相邻子领域怎么处理同一个问题(如 NLP 的 RAG → 代码生成的 Repo-level RAG)
4. **评测与方法**:谁在质疑评测本身——benchmark 饱和、污染、指标缺陷
5. **基准与数据集**:该任务有哪些 benchmark,谁建的,设计意图与已知局限

## 盲点检查(第二轮后必做)

1. **覆盖**:brief 的每个子方向 >= 3 篇?
2. **学派检查**:是否有整个方法学派缺席?
3. **引用链检查**:已找到论文高频引用、但不在语料里的关键工作是否补进?
4. **丢弃检查**:"找到但暂不采用"的结果指向未覆盖的子方向吗?不要丢掉,它们是盲点线索
5. **时效检查**:近一年有没有重要新作?全是老结果通常意味着关键词漏了当前浪潮(arXiv 上 6 个月就可能换代)

## 子领域适配

| 子领域 | 调整 |
|---|---|
| ML/NLP/CV/AI | arXiv 主导,近 6 个月关键;注意模型版本与评估条件;数据集名称(如 GSM8K、MMLU)是硬关键词 |
| 系统/OSDI/SOSP | 强调系统论文:工作负载、可部署性、端到端收益;ACM DL 覆盖更多;benchmark 常为自建 workload |
| 网络 | SIGCOMM/NSDI 为主;强调部署验证与真实流量;IEEE Xplore 重要 |
| 安全/隐私 | 强调攻击成功率、威胁模型、对抗能力与防御假设的对齐;注意双用途边界 |
| 数据库/DB | SIGMOD/VLDB 为主;强调 workload、规模、端到端延迟;TODS/VLDB J 期刊版 |
| HCI | 强调用户研究:样本量、实验设计、统计显著性;CHI/UIST;证据标准更接近社科 |

## 检索日志(可复现性)

每次检索记录:`日期 | 数据源 | 检索式 | 结果数 | 筛选后保留数`。这既是 Phase 2 的
产物,也是 Methodology 章节的原材料——综述的"怎么找的"必须可复现,这是 CS
survey(如 ACM Computing Surveys 风格)的硬要求。
