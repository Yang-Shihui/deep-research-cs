# Deep Research CS — CS/AI 领域论文深度调研 Agent 团队

**中文 | [English](README.en.md)**

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

`deep-research-cs` 是面向计算机科学(CS)与人工智能(AI)领域的**专属深度调研 skill**。它以 8 个 agent 的流水线,把模糊主题转化为 survey 论文水准的文献调研报告——从研究问题冻结、多源系统检索、逐条引用验证,到方法流派/任务家族的 MECE 归纳、对比表与 SOTA 表,再到主编与对抗审查。

它是通用 deep research 工具的 **CS 专属版**:继承了 `deep-research-hkust` 的证据优先方法论与 `deep-research` 的多 agent 执行结构,同时把**每一项**检索、证据与输出标准都针对计算机科学专门化。

---

## 为什么要做 CS 专属版?

| 维度 | 通用 deep research | 本 skill(CS) |
|---|---|---|
| 数据源 | 任意学术索引 | **arXiv 优先**,DBLP / Semantic Scholar / OpenAlex 交叉验证,ACM DL / IEEE 补充 |
| 时效性 | 慢变领域 | **近 6-12 个月可能决定结论**(arXiv 更新快) |
| 证据 | 通用层级 | **benchmark 分数、消融、可复现性、模型版本、评估条件、数据集污染** |
| 对比 | 通用表格 | **方法×任务、方法×benchmark 对比表;SOTA 表是标配** |
| 陷阱识别 | 通用 | SOTA 声明未对齐预算/规模、benchmark 过拟合、测试集污染、预印本版本漂移、不可复现结果 |
| 质量门 | 6 道 | **7 道 —— 新增 Reproducibility 门(CS 专属)** |

---

## 快速开始

```text
调研 LLM agent 的研究现状
Survey the current state of retrieval-augmented generation for code
帮我梳理 KV cache 压缩方法,并对比 SOTA
```

执行路径:

```
Scoping(RQ + 调研蓝图)→ Scouting(多源系统检索)
→ Verification(引用验证)→ Synthesis(MECE + 对比表 + SOTA 表)
→ Review(主编 + 对抗审查)→ Composition(综述报告)
```

### 模式

| 模式 | 输出 | 适用场景 |
|---|---|---|
| `full`(默认) | 完整综述报告 | 主题明确,需要完整版图 |
| `lit-review` | 注释文献表 + 综合 | 只要文献,不要完整报告 |
| `sota-scan` | SOTA 追踪 + 对比表 | 追踪某任务/benchmark 榜单 |
| `quick` | 方向判断 brief(约 30 分钟) | 需要快速判断 |
| `fact-check` | 验证报告 | 核验某篇论文或声明 |

---

## 安装

### WorkBuddy / Claude 系 skill 安装

将仓库克隆或复制到用户级 skills 目录:

```bash
# Linux / macOS
git clone https://github.com/Yang-Shihui/deep-research-cs.git ~/.workbuddy/skills/deep-research-cs

# Windows(Git Bash)
git clone https://github.com/Yang-Shihui/deep-research-cs.git "$USERPROFILE/.workbuddy/skills/deep-research-cs"
```

或者把 `deep-research-cs/` 文件夹复制到你的 skills 目录(用户级或项目级),重启助手即可。之后 CS/AI 方向的调研请求会自动触发本 skill。

> 在 WorkBuddy 生态中,建议搭配兄弟 skill:`deep-research`(通用版)与 `deep-research-hkust`(方法论)。

---

## 架构

### Agent 团队(8 个 agent)

| # | Agent | 角色 | 阶段 |
|---|---|---|---|
| 1 | `research_question_agent` | 把模糊主题转成精确、可回答的 RQ(CS 版 FINER 评分) | 1 |
| 2 | `research_architect_agent` | 调研蓝图:子领域定位、搜索计划、taxonomy 轴、语料目标 | 1 |
| 3 | `literature_scout_agent` | 多源系统检索(arXiv/DBLP/S2/OpenAlex/ACM/IEEE),检索日志 | 2 |
| 4 | `source_verification_agent` | 引用验证:arXiv ID / DOI / DBLP 三角验证,预印本归一化 | 2, 5 |
| 5 | `evidence_synthesis_agent` | MECE taxonomy、句内对比、对比表与 SOTA 表、gap 分析 | 3 |
| 6 | `report_compiler_agent` | 撰写综述报告 | 4, 6 |
| 7 | `editor_in_chief_agent` | CS 顶会/期刊主编审查:新颖性、覆盖度、证据、可复现性 | 5 |
| 8 | `devils_advocate_agent` | 对抗审查:cherry-picking、确认偏误、SOTA 声明失真、benchmark 公平性 | 1, 3, 5 |

### 流水线(6 阶段)

```
Phase 1  SCOPING      RQ Brief + 调研蓝图  -- Devil's Advocate CHECKPOINT 1 -- 用户确认
Phase 2  SCOUTING     检索日志 + 已验证语料(5 个视角 × 2 轮)
Phase 3  SYNTHESIS    MECE taxonomy + 对比表 + SOTA 表 + gap 分析
                      -- Devil's Advocate CHECKPOINT 2
Phase 4  COMPOSITION  综述草稿
Phase 5  REVIEW       主编 + Devil's Advocate CHECKPOINT 3 + 30% 引用抽检
Phase 6  REVISION     最终报告(最多 2 轮修订)
```

### 七道内部质量门

Angle · Coverage · Citation · Taxonomy · Calibration · Weaving · **Reproducibility**(CS 专属)

质量门失败触发**定向**修复(补搜 / 重写章节),绝不推倒重来。详见 `references/quality-gates.md`。

---

## 仓库结构

```
deep-research-cs/
├── SKILL.md                  # 入口:触发词、模式、编排
├── agents/                   # 8 个 agent 定义
│   ├── research_question_agent.md
│   ├── research_architect_agent.md
│   ├── literature_scout_agent.md
│   ├── source_verification_agent.md
│   ├── evidence_synthesis_agent.md
│   ├── report_compiler_agent.md
│   ├── editor_in_chief_agent.md
│   └── devils_advocate_agent.md
├── references/               # CS 专属方法论
│   ├── cs-search-strategy.md     # 数据源、限速、关键词模式、子领域适配
│   ├── cs-evidence-standards.md  # benchmark、消融、污染、可复现性
│   ├── synthesis-framework.md    # MECE taxonomy、句内对比、对比表与 SOTA 表设计
│   ├── quality-gates.md          # 七道质量门
│   ├── citation-protocol.md      # arXiv/DOI/DBLP 三角验证、五级判定
│   ├── hedge-calibration.md      # 语气阶梯(CS 措辞)
│   └── output-structure.md       # 综述骨架与格式纪律
├── templates/                # research-brief / literature-matrix / sota-table
└── examples/                 # 端到端 LLM agent 综述示例
```

---

## 设计血统与致谢

本 skill 是在两个既有工作之上做的 CS 专门化改编:

- **方法论**(证据优先叙述、五视角侦察、MECE taxonomy、六道质量门、语气阶梯、灰区即弃引用规则):启发自 `deep-research-hkust`(CC BY-NC-SA 4.0)。
- **执行结构**(多 agent 流水线、阶段边界、对抗检查点、模式系统):启发自 `deep-research`(Academic Research Skills, ARS)。

**CS 专属内容为本项目原创**:arXiv API 协议与限速纪律、DBLP/S2/OpenAlex 三角验证、benchmark 与污染证据标准、SOTA 表格式、第七道 Reproducibility 门、子领域适配表。

**许可说明**:由于方法论派生自 CC BY-NC-SA 4.0 作品,本项目以 **CC BY-NC-SA 4.0**(相同方式共享)发布。允许非商业使用,必须署名。

---

## 贡献

欢迎各种形式的贡献:

- **新增子领域适配**(PL、理论、图形学、机器人…)— 扩展 `references/cs-search-strategy.md`。
- **新模式** — 起草模式规格并接入 `SKILL.md`。
- **Bug 报告** — 开 issue,说明失败现象与发生阶段。

请保持七道质量门完整——它们是本 skill 的契约。

---

## 许可证

[CC BY-NC-SA 4.0](LICENSE) — Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International。

---

**中文 | [English](README.en.md)**
