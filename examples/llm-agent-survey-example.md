# 示例:LLM Agent 方向深度调研(端到端演示)

> 本示例展示 deep-research-cs 在 `full` 模式下,从 RQ 冻结到综述交付的每个阶段
> 关键产出形态。主题:基于 LLM 的智能体(LLM Agents)。示例中的论文为示意,
> 演示的是**流程与产出结构**,不是真实检索结果。

## Phase 1:SCOPING(产物节选)

### RQ Brief

- **主 RQ**:LLM agent 的方法族有哪些,各方法族在代表性任务(推理、工具使用、
  多 agent 协作)上的证据强度如何?
- **子 RQ**:
  1. 方法族如何划分?(规划 / 记忆 / 工具使用 / 多 agent 协作)
  2. 各方法族的评测证据是否充分?评测条件是否可比?
  3. 主要瓶颈与开放问题在哪里?

### 调研蓝图(节选)

- **数据源**:arXiv 主源;DBLP 确认正式发表;S2 引用网络。
- **视角**:
  1. 主流学派:ReAct/CoT/planning 类方法
  2. 批评与反例:agent 框架评测失效、幻觉与错误传播
  3. 相邻领域:RL、程序合成、HCI
  4. 评测与方法:benchmark 饱和、评测条件不透明
  5. 基准与数据集:AgentBench、SWE-bench、GAIA、ToolBench
- **Taxonomy 预设计**:方法流派轴(规划 / 记忆 / 工具使用 / 多 agent)× 任务家族轴
  (推理 / 交互 / 代码 / 决策)。

### CHECKPOINT 1:DEVIL'S ADVOCATE

- RQ 可回答:✅
- 风险:方法族划分与评测条件不透明是最大陷阱 → 要求 Phase 3 强制对比评测条件。

## Phase 2:SCOUTING + VERIFICATION(产物节选)

### 检索日志

| 日期 | 数据源 | 检索式 | 结果数 | 保留数 |
|---|---|---|---|---|
| 2026-08 | arXiv | "LLM agent" AND (survey OR benchmark) | 214 | 18 |
| 2026-08 | arXiv | "tool use" AND "LLM" AND evaluation | 96 | 9 |
| 2026-08 | DBLP | venue:ICLR/NeurIPS agent framework | 132 | 11 |

### 验证(节选)

| # | 候选 | 验证动作 | 判定 |
|---|---|---|---|
| 1 | "ReAct: Synergizing Reasoning and Acting" | arXiv:VERIFIED; DBLP:VERIFIED(ICLR 2023) | VERIFIED |
| 5 | "AgentBench" | arXiv:VERIFIED; 数据集真实存在 | VERIFIED |
| 12 | 某"2026 最新 agent 框架" | arXiv:未命中 | UNVERIFIABLE → 删除 |

## Phase 3:SYNTHESIS(产物节选)

### MECE Taxonomy

```
方法流派轴(主):
├── 规划与推理(ReAct, CoT-SC, Plan-and-Solve…)
├── 记忆与上下文管理(记忆池, KV 压缩, RAG…)
├── 工具使用与调用(Gorilla, ToolLLM…)
├── 多 agent 协作(CAMEL, AutoGen, MetaGPT…)
└── 评估与安全(AgentBench, GAIA, 越狱与误用…)
任务家族轴(备选,交叉时用于对照)
```

### SOTA 表(节选)

| 任务 | 模型/方法 | 分数 | 条件 | 可复现性 | 来源 |
|---|---|---|---|---|---|
| SWE-bench | 某开源 agent 框架 | 49.2% | 32B 模型, 50 次预算/实例 | 可复现 | [6] |
| SWE-bench | 某闭源 SOTA | 55.0% | 私有 API, 预算未报告 | 不可复现 | [9] |

**表题结论**:开源方法在同等预算下逼近闭源 SOTA,但公开评测条件普遍不透明,
跨系统直接比较不可靠。

### Gap 分析

- **[记忆 × 长程决策] cell 几乎为空**:尚无工作系统评估 KV 压缩对长程 agent
  任务的影响 —— 分支 2 证据提示它会是吞吐瓶颈,但缺乏评测。
- **评测条件不透明是跨分支的共同方法论问题**:多数核心论文未报告预算与
  评估设置 → 可复现性门失败。

### CHECKPOINT 2:DEVIL'S ADVOCATE

- cherry-picking:✅ 已纳入批评性工作(评测失效论文)。
- SOTA 声明:⚠️ 表 2 的闭源 SOTA 未控制预算 → 修正:加条件列,正文改"据报告"。

## Phase 4 + 5:COMPOSITION + REVIEW(节选)

### 主编审查要点

- **Novelty 3/5**:与已有 survey 差异不足 → 强化"评测条件对比"角度。
- **Coverage 4/5**:多 agent 协作分支 < 3 篇可引 → 定向补搜。
- **Reproducibility 4/5**:Methodology 需补检索日志摘要。

### 修订

- 补搜多 agent 协作 2 篇 + 评测透明性工作 1 篇。
- Methodology 补检索日志表;SOTA 表条件列完善。

## 交付物形态

```markdown
# LLM Agents:方法族、评测证据与开放问题

## Abstract
[一段:问题、范围、方法、核心发现、意义]

## 1. Introduction
[为什么需要;RQ1-3;组织预览]

## 2. Methodology
[视角、关键词组、时间窗、纳入排除、语料规模(52 篇)、检索日志摘要]

## 3. Taxonomy
[方法流派轴 5 分支 + 任务家族交叉]

## 4. 规划与推理
[主题行文 + 句内对比 + 对比表]

## 5. 记忆与上下文管理
[含空 cell 讨论]

## 6. 工具使用与调用
[对比表]

## 7. 多 agent 协作
[...]

## 8. 评估与安全
[SOTA 表]

## 9. 跨分支综合
[评测条件不透明是共同问题;预算对比普遍缺失]

## 10. 开放问题
[记忆×长程决策空 cell;评测标准化;安全评估缺口]

## 11. Conclusion
[逐一回答 RQ1-3;本综述贡献]

## References
[1] Yao et al., "ReAct," arXiv:2210.03629 / ICLR 2023.
...
```

## 本示例要说明的要点

1. **流程可复现**:检索日志进 Methodology,读者能复现。
2. **CS 证据纪律**:SOTA 表条件列、可复现性列、预算对比标注贯穿始终。
3. **对抗审查生效**:CHECKPOINT 2 修正了 SOTA 声明失真;定向补搜补了覆盖缺口。
4. **七道门闭环**:Angle(评测角度)/ Coverage(补搜)/ Citation(删除 1 条
   UNVERIFIABLE)/ Taxonomy(MECE)/ Calibration(措辞降级)/ Weaving(句内对比)/
   Reproducibility(条件列)全部通过。
