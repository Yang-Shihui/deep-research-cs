# Research Question Brief 模板(CS 版)

> Phase 1 产物。由 research_question_agent 填充,research_architect_agent 消费。

```markdown
## Research Question Brief

### 主题域
[用户原始主题,清理后;标注子领域:ML / NLP / CV / 系统 / 网络 / 安全 / DB / HCI / 其他]

### 主研究问题
[细化后的 RQ;必须包含任务 + 方法 + 评估三要素]

### CS-FINER 评估
| 标准 | 分数 | 理由 |
|---|---|---|
| Feasible | X/5 | [可答性;检索策略是否清晰] |
| Interesting | X/5 | [谜题/矛盾/张力] |
| Novel | X/5 | [与现有 survey 的差异] |
| Ethical | X/5 | [双用途内容的使用边界] |
| Relevant | X/5 | [对该子领域的指导意义] |
| 平均 | X.X/5 | |

### 范围边界
**In Scope:**
- 任务: [如 代码生成、长程 agent 任务]
- 方法族: [如 检索增强、偏好对齐]
- 数据集/benchmark: [如 SWE-bench、GSM8K]
- 时间窗: [如 2021-2026]
- 子领域: [主领域 + 相邻领域]

**Out of Scope:**
- [排除项 + 理由]

**关键假设:**
- [调研依赖的假设]

### 子问题(每项映射到综述章节)
1. [子 RQ 1] → 章节: [分支 1]
2. [子 RQ 2] → 章节: [分支 2]
3. [子 RQ 3] → 章节: [分支 3]

### 角度初判(供对抗审查)
[一句话角度:如 "共识已形成,但在条件 X 下仍有争议" / "多个不相干 benchmark
指向同一结论" / "理论担心与实践挣扎之间存在系统性落差"]
```

## 填充示例(LLM agent 主题)

```markdown
### 主研究问题
在代码相关 agent 任务(SWE-bench)上,基于 LLM 的软件工程智能体哪些方法族达到
SOTA,其评测条件(预算、检索、反馈机制)如何影响排名?

### CS-FINER 评估
| 标准 | 分数 | 理由 |
|---|---|---|
| Feasible | 5/5 | SWE-bench 有公开 leaderboard,检索策略清晰(方法×benchmark) |
| Interesting | 4/5 | SOTA 更替频繁,评测条件不透明,存在真实张力 |
| Novel | 4/5 | 现有 survey 多按技术栈梳理,少有按评测条件对比排名的角度 |
| Ethical | 5/5 | 无伦理问题 |
| Relevant | 5/5 | 直接指导该方向新工作定位 |

### 子问题
1. 哪些方法族(agent 框架/检索增强/测试驱动)在 SWE-bench 上领先? → 分支 1
2. 预算与检索条件如何改变排名? → 分支 2
3. 领先结果的可复现性如何? → 分支 3
```
