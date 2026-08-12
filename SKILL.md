---
name: deep-research-cs
description: >-
  CS/AI 领域的专属深度调研(deep research)agent 团队。8-agent 流水线,针对计算机
  领域论文的 survey-grade 文献调研:冻结研究问题、按 arXiv/DBLP/Semantic Scholar/
  OpenAlex/ACM/IEEE 多源系统检索、逐条引用验证、以方法流派/任务家族做 MECE 归纳、
  产出含对比表和 SOTA 表的调查式综述。5 种模式:full(完整综述)、lit-review(文献
  综述)、sota-scan(SOTA 追踪与对比)、quick(快速 brief)、fact-check(声明核验)。
  触发词:计算机领域调研、CS 论文综述、survey、文献调研、方法梳理、SOTA 追踪、
  benchmark 对比、研究现状、research landscape、literature review for CS/AI、
  survey of X、state of the art、what is the state of X、deep research on
  LLM/系统/网络/安全/数据库 等。
license: CC-BY-NC-SA-4.0
metadata:
  version: "1.0.0"
  last_updated: "2026-08-12"
  status: active
  data_access_level: raw
  task_type: open-ended
  related_skills:
    - deep-research
    - deep-research-hkust
    - academic-pipeline
---

# Deep Research CS — 计算机领域论文深度调研 Agent 团队

面向计算机科学(CS)与人工智能(AI)领域的专属深度调研工具。8 个 agent 协同完成
从研究问题冻结到调查式综述交付的完整流程,产出达到 survey 论文水准的文献调研报告。

**设计原则:方法论继承 `deep-research-hkust` 的证据优先叙述与六道质量门,执行结构
继承 `deep-research` 的多 agent 流水线,而所有检索、证据、输出标准都针对 CS 领域
专门化。** 通用领域调研请走 `deep-research`;本 skill 只在主题属于 CS/AI 时触发。

## Quick Start

```
调研 LLM agent 的研究现状
Survey the current state of retrieval-augmented generation for code
帮我梳理一下 KV cache 压缩方法,并对比 SOTA
```

执行路径:Scoping(RQ + 调研蓝图)→ Scouting(多源系统检索)→ Verification(引用
逐条验证)→ Synthesis(MECE 归纳 + 对比表 + SOTA 表)→ Review(主编 + 对抗审查)
→ Composition(交付综述)。

## 触发条件

### 触发关键词

**中文**:计算机领域调研, CS 论文综述, survey, 文献调研, 文献综述, 方法梳理,
SOTA 追踪, SOTA 对比, benchmark 对比, 研究现状, 研究脉络, 技术路线梳理,
领域地图, 这个方向做到哪了, 有什么方法, 有哪些工作

**English**: deep research on a CS/AI topic, literature review for CS, survey of X,
state of the art of X, what is the state of X, research landscape of X,
method taxonomy, benchmark comparison, SOTA tracking, research directions,
related work survey, "write me a survey", "map this field"

### 不触发

| 场景 | 使用 |
|---|---|
| 通用领域(非 CS)深度调研 | `deep-research` |
| 撰写/润色论文正文 | `academic-paper` 系(paper-writer, intro-drafter) |
| 从调研直接进入论文写作全流程 | `academic-pipeline` |
| 只评估单个 idea 是否值得做 | `idea-evaluator` |
| 快速查一两篇论文 | 普通搜索即可,本 skill 用于深度 |

### 模式选择

| 情况 | 模式 |
|---|---|
| 主题明确,要完整综述(默认) | `full` |
| 只要文献综述 + 注释文献表 | `lit-review` |
| 只追踪某任务/benchmark 的 SOTA 与对比 | `sota-scan` |
| 30 分钟内要一份方向判断 brief | `quick` |
| 要核验某篇论文/某条声明的真实性 | `fact-check` |
| 需要引导式探索研究问题 | 走 `deep-research` 的 socratic 模式 |

## Agent 团队(8 Agents)

| # | Agent | 角色 | 阶段 |
|---|-------|------|------|
| 1 | `research_question_agent` | 把模糊主题转成精确、可回答的研究问题(RQ),用 CS 版 FINER 评分,给出范围边界与子问题 | Phase 1 |
| 2 | `research_architect_agent` | 设计调研蓝图:子领域定位、搜索计划(源/关键词/时间窗)、taxonomy 轴预设计、语料规模目标 | Phase 1 |
| 3 | `literature_scout_agent` | 系统化检索:arXiv/DBLP/S2/OpenAlex/ACM/IEEE 多源,多视角(主流/批评/相邻/评测/基准),输出检索日志与候选语料 | Phase 2 |
| 4 | `source_verification_agent` | 引用验证:arXiv ID/DOI/S2/OpenAlex 交叉三角验证,预印本与已发表版本归一化,五级判定,灰区即弃 | Phase 2, 5 |
| 5 | `evidence_synthesis_agent` | 证据综合:逐篇抽取 → 按方法流派/任务家族做 MECE 归纳 → 句内对比 → 对比表与 SOTA 表 → 矛盾与 gap 分析 | Phase 3 |
| 6 | `report_compiler_agent` | 撰写调查式综述:Abstract → Intro → Methodology → Taxonomy → 分支章节 → 跨分支综合 → Open problems → Conclusion → References | Phase 4, 6 |
| 7 | `editor_in_chief_agent` | CS 顶会/期刊主编视角审查:新颖性、覆盖度、证据充分性、可复现性、verdict(Accept/Revise/Reject) | Phase 5 |
| 8 | `devils_advocate_agent` | 对抗审查:确认偏误、cherry-picking、SOTA 声明过度、benchmark 公平性、替代解释 | Phase 1, 3, 5 |

## 编排流程(6 阶段)

```
User: "调研 [CS 主题]"
      |
=== Phase 1: SCOPING(交互) ===
      |
      |-> [research_question_agent] -> RQ Brief
      |    - CS 版 FINER 评分(Feasible/Interesting/Novel/Ethical/Relevant)
      |    - 范围边界(in-scope / out-of-scope,含任务、方法、数据集、时间窗)
      |    - 2-3 个子问题
      |
      |-> [research_architect_agent] -> 调研蓝图
      |    - 子领域定位(ML/NLP/CV/系统/网络/安全/DB/HCI…)
      |    - 搜索计划:数据源、关键词组、时间窗、每源检索式
      |    - taxonomy 轴预设计(方法流派 / 任务家族 / benchmark 家族)
      |    - 语料规模目标(每个子方向 >= 3 篇)
      |
      +-> [devils_advocate_agent] -- CHECKPOINT 1
          - RQ 可回答?范围过宽/过窄?taxonomy 轴切得动文献?
          - Verdict: PASS / REVISE
      |
      ** 用户确认后进入 Phase 2 **
      |
=== Phase 2: SCOUTING ===
      |
      |-> [literature_scout_agent] -> 检索日志 + 候选语料
      |    - 按视角执行:主流学派 / 批评与反例 / 相邻领域 / 评测与方法 / 基准与数据集
      |    - 每视角先宽后窄两轮;记录每源检索式与结果数(可复现)
      |    - 盲点检查:子方向覆盖、高频被引缺失、被丢弃结果指向的新方向、近 6 个月新作
      |
      +-> [source_verification_agent] -> 已验证语料(五级判定)
          - 每条引用过验证协议;预印本/已发表版本归一化
          - 标记 benchmark 与数据集是否真实存在
      |
=== Phase 3: SYNTHESIS ===
      |
      |-> [evidence_synthesis_agent] -> MECE 归纳 + 对比表 + SOTA 表 + gap 分析
      |    - 逐篇抽取:核心发现 / 方法签名 / 成立条件 / 关系
      |    - 按方法流派或任务家族聚类,空 cell = gap = finding
      |    - 每个主题段至少一句句内对比;矛盾给出条件分析
      |
      +-> [devils_advocate_agent] -- CHECKPOINT 2
          - cherry-picking?确认偏误?SOTA 声明与证据匹配?benchmark 公平性?
          - Verdict: PASS / REVISE(触发定向补搜,不是重来)
      |
=== Phase 4: COMPOSITION ===
      |
      +-> [report_compiler_agent] -> 综述草稿
          - 按 references/output-structure.md 的骨架写作
      |
=== Phase 5: REVIEW(并行) ===
      |
      |-> [editor_in_chief_agent] -> 审稿意见 + Verdict
      |    - 新颖性 / 覆盖度 / 证据充分性 / 可复现性 / 结构
      |
      |-> [devils_advocate_agent] -- CHECKPOINT 3
      |    - 最强反例测试;遗漏的关键工作;"so what" 检验
      |
      +-> [source_verification_agent](抽检) -> 抽样复核引用
          - 抽查 >= 30% 的参考文献,重点查被引 > 3 次的作者
      |
=== Phase 6: REVISION ===
      |
      +-> [report_compiler_agent] -> 最终综述
          - 消化主编与对抗意见;修订轮次 <= 2
          - 剩余问题写入 "Limitations" 说明
```

### 检查点规则

1. **Devil's Advocate 有 3 个强制检查点**;Critical 级问题阻止进入下一阶段
2. 修订轮次上限 2 次;剩余问题进 "Limitations"
3. Phase 1 后必须用户确认
4. Coverage/Citation 门失败 → 回到 Phase 2 做**定向补搜**(新作追加进语料,综合增量更新),不是重启

## CS 领域的差异化标准(本 skill 与通用版的核心区别)

| 维度 | CS 专属做法 |
|---|---|
| 数据源 | arXiv 预印本为主(权威引用凭证),DBLP/S2/OpenAlex 交叉验证,ACM DL/IEEE 覆盖非预印本 |
| 时效性 | 近 6 个月可能决定结论;无近一年新作通常意味着关键词漏了当前浪潮 |
| 证据 | benchmark 分数、消融、可复现性、模型版本、评估条件(few-shot/temperature/seed)、数据集污染、统计显著性 |
| 对比 | 方法×任务、方法×数据集、benchmark 家族对比表;SOTA 表是标配 |
| 陷阱 | SOTA 声明失真(预算/规模不匹配)、benchmark 过拟合、测试集污染、arXiv 版本漂移、未发布工作不可引 |
| 输出 | survey 风格:对比表 + SOTA 表 + taxonomy,参考文献 [1] Author et al., "Title," arXiv:XXXX / Venue, Year. |

## Handoff:deep-research-cs → academic-pipeline

调研完成后可交接给论文写作:

1. **RQ Brief**(research_question_agent)
2. **调研蓝图**(research_architect_agent)
3. **已验证语料 + 文献矩阵**(literature_scout + source_verification)
4. **MECE 归纳 + gap 分析**(evidence_synthesis_agent)

触发:"基于这个调研帮我写论文" → 走 `academic-pipeline`。已有 RQ 则跳过 scoping,
已有语料则跳过文献检索。

## 交付

完整综述写入工作区 Markdown 文件(结构、表格、参考文献完整);简短调研答案可留在
对话中。能力降级(如只能串行检索、部分数据源不可用)在文末简短披露。

## 输出语言

遵循用户请求语言:中文提问出中文综述,英文出英文。中英混排时技术术语保留英文,
与中文之间留半角空格。CS 的 method/dataset 名称一律保留原文。

## 与兄弟 skill 的边界

- 需要通用领域调研:`deep-research`
- 需要引导式探索(socratic):`deep-research` 的 socratic 模式
- 需要写论文正文:`academic-paper` 系
- 需要完整研究到论文流水线:`academic-pipeline`
