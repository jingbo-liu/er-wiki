# Earnings Wiki

美股上市公司财报事件归档系统，基于 Karpathy LLM Wiki 思路构建。

## 快速开始

- 了解设计原则：[architecture.md](_workflow_context/architecture.md)
- 了解 agent 行为规则：[AGENT_RULES.md](_workflow_context/AGENT_RULES.md)
- 了解行为金融 guardrail：[behavior_finance_rules.md](_workflow_context/behavior_finance_rules.md)

## 已归档 Ticker

| Ticker | 公司 | 最新季度 | thesis_state | ticker 索引 |
|---|---|---|---|---|
| ROKU | Roku, Inc. | 2026Q1 | evidence_only | [events/ROKU/index.md](events/ROKU/index.md) |
| RDDT | Reddit, Inc. | 2026Q1 | evidence_only | [events/RDDT/index.md](events/RDDT/index.md) |

## Pipeline 层级

```
acquisition → raw → extracts → analysis → behavior_finance_review → event → validation → column
```

每层职责见 [AGENT_RULES.md](_workflow_context/AGENT_RULES.md)。

## ROKU 2026Q1 示例（完整流程）

建议阅读顺序：

1. [_workflow_context/AGENT_RULES.md](_workflow_context/AGENT_RULES.md)
2. [_workflow_context/architecture.md](_workflow_context/architecture.md)
3. [acquisition/ROKU/2026Q1/search_log.md](acquisition/ROKU/2026Q1/search_log.md)
4. [raw/ROKU/2026Q1/source_profile.md](raw/ROKU/2026Q1/source_profile.md)
5. [extracts/ROKU/2026Q1/extracts.md](extracts/ROKU/2026Q1/extracts.md)
6. [analysis/ROKU/2026Q1/analysis.md](analysis/ROKU/2026Q1/analysis.md)
7. [reviews/ROKU/2026Q1/behavior_finance_review.md](reviews/ROKU/2026Q1/behavior_finance_review.md)
8. [events/ROKU/2026Q1/event.md](events/ROKU/2026Q1/event.md)
9. [validation/ROKU/2026Q1/validation.md](validation/ROKU/2026Q1/validation.md)
10. [columns/ROKU/2026Q1/column.md](columns/ROKU/2026Q1/column.md)

## 检查重点

- source_profile 是否清楚区分了接受 / 拒绝的来源。
- raw / extracts / analysis 是否真的分层，没有把原文、抽取和判断混在一起。
- behavior_finance_review 是否有效限制了"财报好 = 行动信号"的跳跃。
- event.md 是否适合作为未来 agent 的长期记忆入口。
- column.md 是否只是表达层，没有反向升级证据等级。
- events/TICKER/index.md 是否在下季度报告后更新了验证状态。
