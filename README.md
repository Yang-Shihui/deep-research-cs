# Deep Research CS — CS/AI 领域论文深度调研 Agent 团队

> A dedicated deep-research skill for Computer Science / AI literature, delivered as an 8-agent pipeline that produces survey-grade research reports with comparison tables and SOTA tables.

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

`deep-research-cs` 是面向计算机科学(CS)与人工智能(AI)领域的专属深度调研 skill。它以 8 个 agent 的流水线,把模糊主题转化为 survey 论文水准的文献调研报告——从研究问题冻结、多源系统检索、逐条引用验证,到方法流派/任务家族的 MECE 归纳、对比表与 SOTA 表,再到主编与对抗审查。

This is the CS-specialized sibling of general-purpose deep research tools: it inherits the evidence-first methodology of `deep-research-hkust` and the multi-agent execution structure of `deep-research`, while specializing **every** search, evidence, and output standard for computer science.

---

## Why CS-specific?

| Dimension | General deep research | This skill (CS) |
|---|---|---|
| Primary sources | Any scholarly index | **arXiv-first**, cross-verified with DBLP / Semantic Scholar / OpenAlex, ACM DL / IEEE as supplement |
| Recency | Slow-moving fields | **Last 6–12 months can decide the conclusion** (arXiv moves fast) |
| Evidence | Generic hierarchies | **Benchmark scores, ablations, reproducibility, model versions, eval conditions, data contamination** |
| Comparison | Generic tables | **Method×task, method×benchmark comparison tables; SOTA tables are standard** |
| Failure traps | Generic | SOTA claims without budget/scale alignment, benchmark overfitting, test-set contamination, preprint version drift, unreproducible results |
| Quality gates | 6 | **7 — adds a Reproducibility gate (CS-specific)** |

---

## Quick Start

```text
调研 LLM agent 的研究现状
Survey the current state of retrieval-augmented generation for code
帮我梳理 KV cache 压缩方法,并对比 SOTA
```

Execution path:

```
Scoping (RQ + blueprint) → Scouting (multi-source search)
→ Verification (citation checks) → Synthesis (MECE + comparison tables + SOTA)
→ Review (editor + devil's advocate) → Composition (survey report)
```

### Modes

| Mode | Output | Use when |
|---|---|---|
| `full` (default) | Complete survey report | Topic is clear, need the full landscape |
| `lit-review` | Annotated bibliography + synthesis | Only the literature, no full report |
| `sota-scan` | SOTA tracking + comparison table | Tracking a task/benchmark leaderboard |
| `quick` | Direction brief (~30 min) | Need a fast judgment call |
| `fact-check` | Verification report | Verifying a paper or claim |

---

## Installation

### WorkBuddy / Claude-style skill install

Clone or copy the repository into your user-level skills directory:

```bash
# Linux / macOS
git clone https://github.com/Yang-Shihui/deep-research-cs.git ~/.workbuddy/skills/deep-research-cs

# Windows (Git Bash)
git clone https://github.com/Yang-Shihui/deep-research-cs.git "$USERPROFILE/.workbuddy/skills/deep-research-cs"
```

Or copy the `deep-research-cs/` folder into your skills directory (user-level or project-level) and restart the assistant. The skill is then triggered naturally by CS/AI research requests.

> If you are in the WorkBuddy ecosystem, the sibling skills `deep-research` (general) and `deep-research-hkust` (methodology) are recommended companions.

---

## Architecture

### Agent team (8 agents)

| # | Agent | Role | Phase |
|---|---|---|---|
| 1 | `research_question_agent` | Turns vague topics into precise, answerable RQs (CS-flavored FINER scoring) | 1 |
| 2 | `research_architect_agent` | Blueprint: subfield positioning, search plan, taxonomy axes, corpus targets | 1 |
| 3 | `literature_scout_agent` | Systematic multi-source search (arXiv/DBLP/S2/OpenAlex/ACM/IEEE), search log | 2 |
| 4 | `source_verification_agent` | Citation verification: arXiv ID / DOI / DBLP triangulation, preprint normalization | 2, 5 |
| 5 | `evidence_synthesis_agent` | MECE taxonomy, in-sentence weaving, comparison & SOTA tables, gap analysis | 3 |
| 6 | `report_compiler_agent` | Writes the survey report | 4, 6 |
| 7 | `editor_in_chief_agent` | CS venue editorial review: novelty, coverage, evidence, reproducibility | 5 |
| 8 | `devils_advocate_agent` | Adversarial review: cherry-picking, confirmation bias, SOTA claim inflation, benchmark fairness | 1, 3, 5 |

### Pipeline (6 phases)

```
Phase 1  SCOPING      RQ Brief + Blueprint  -- Devil's Advocate CHECKPOINT 1 -- user confirm
Phase 2  SCOUTING     Search log + verified corpus (5 perspectives, 2 rounds each)
Phase 3  SYNTHESIS    MECE taxonomy + comparison tables + SOTA tables + gap analysis
                      -- Devil's Advocate CHECKPOINT 2
Phase 4  COMPOSITION  Survey draft
Phase 5  REVIEW       Editor + Devil's Advocate CHECKPOINT 3 + 30% citation re-check
Phase 6  REVISION     Final report (max 2 revision loops)
```

### Seven internal quality gates

Angle · Coverage · Citation · Taxonomy · Calibration · Weaving · **Reproducibility** (CS-specific)

A gate failure routes to a **targeted** fix (supplementary search, section rewrite), never a restart. See `references/quality-gates.md`.

---

## Repository layout

```
deep-research-cs/
├── SKILL.md                  # Entry point: triggers, modes, orchestration
├── agents/                   # 8 agent definitions
│   ├── research_question_agent.md
│   ├── research_architect_agent.md
│   ├── literature_scout_agent.md
│   ├── source_verification_agent.md
│   ├── evidence_synthesis_agent.md
│   ├── report_compiler_agent.md
│   ├── editor_in_chief_agent.md
│   └── devils_advocate_agent.md
├── references/               # CS-specialized methodology
│   ├── cs-search-strategy.md     # Sources, rate limits, keyword patterns, subfield adaptation
│   ├── cs-evidence-standards.md  # Benchmarks, ablations, contamination, reproducibility
│   ├── synthesis-framework.md    # MECE taxonomy, weaving, comparison & SOTA table design
│   ├── quality-gates.md          # The 7 gates
│   ├── citation-protocol.md      # arXiv/DOI/DBLP triangulation, five-grade verdict
│   ├── hedge-calibration.md      # Claim-strength ladder (CS wording)
│   └── output-structure.md       # Survey report skeleton & formatting discipline
├── templates/                # research-brief / literature-matrix / sota-table
└── examples/                 # End-to-end LLM-agent survey example
```

---

## Design lineage & credits

This skill is a CS-specialized adaptation built on two prior works:

- **Methodology** (evidence-first narration, five search perspectives, MECE taxonomy, six quality gates, hedge ladder, grey-zone citation rule): inspired by `deep-research-hkust` (CC BY-NC-SA 4.0).
- **Execution structure** (multi-agent pipeline, phase boundaries, adversarial checkpoints, mode system): inspired by `deep-research` (Academic Research Skills, ARS).

The CS-specific content — arXiv API protocol with rate-limit discipline, DBLP/S2/OpenAlex triangulation, benchmark & contamination evidence standards, the SOTA-table format, the seventh Reproducibility gate, and the subfield adaptation table — is original to this project.

**Licensing note:** because the methodology is derived from a CC BY-NC-SA 4.0 work, this project is released under **CC BY-NC-SA 4.0** (share alike). Non-commercial use, attribution required.

---

## Contributing

Contributions are welcome:

- **New subfield adaptations** (PL, theory, graphics, robotics…) — extend `references/cs-search-strategy.md`.
- **New modes** — draft a mode spec and wire it into `SKILL.md`.
- **Bug reports** — open an issue describing the failure and the phase it occurred in.

Please keep the seven quality gates intact; they are the contract of this skill.

---

## License

[CC BY-NC-SA 4.0](LICENSE) — Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International.

---

## 中文简介

`deep-research-cs` 是计算机/AI 领域的专属深度调研 skill,8-agent 流水线产出 survey 级文献调研报告。与通用版 deep research 的区别:**arXiv 优先 + DBLP/S2/OpenAlex 三角验证**、**近 6-12 个月时效门**、**benchmark/消融/污染/可复现性证据标准**、**对比表 + SOTA 表输出**、以及第七道 **Reproducibility 质量门**。

安装:将本仓库复制到 `~/.workbuddy/skills/deep-research-cs/`(Windows 为 `%USERPROFILE%\.workbuddy\skills\`)后重启助手,输入"调研 XX 方向""Survey XX 方法"即可触发。许可证:CC BY-NC-SA 4.0。
