---
event_id: TICKER-YYYYQX
ticker: TICKER
company:
period: YYYYQX
company_fiscal_period:
earnings_season:
earnings_season_tag:
report_date:
report_time:

source_state: missing
extract_state: not_started
analysis_state: not_started
behavior_review_state: not_started
event_state: draft
thesis_state: evidence_only
column_state: not_started
validation_state: not_due

source_profile:
extracts:
analysis:
behavior_finance_review:
validation:
column:

behavior_rules_applied: []
next_check:
  - post_1d
  - post_5d
  - post_20d
  - next_quarter
---

# TICKER YYYYQX 财报事件

## 一句话判断

用一句中文说明：这次财报改变了什么、当前最多能说到哪里、是证据记录、候选池升级，还是行动候选。

## 事件身份

- Ticker:
- 公司:
- 公司财报期:
- 归档财报季:
- 发布日期:
- 发布时间:
- 核心 source labels:

## 当前状态

- source_state:
- behavior_review_state:
- thesis_state:
- validation_state:
- column_state:

## 财报前状态

- 财报前价格 / 趋势状态:
- 关键支撑 / 阻力:
- 有效 / 无效交易区间:
- 财报前市场预期:
- 上一次事件留下的验证计划:

## 已披露事实

只放来自 accepted raw / extracts 的关键事实。

| 字段 | 数值 | Source Label | 备注 |
|---|---:|---|---|
| Revenue |  |  |  |
| EPS |  |  |  |
| Gross margin |  |  |  |
| Operating margin |  |  |  |
| Capex |  |  |  |
| Guidance |  |  |  |

## 电话会 / Transcript 解读

- 管理层语气:
- 指引可信度:
- 反复出现的主题:
- 分析师追问 / 质疑:
- 回避或薄弱回答:
- 叙事变化:
- source labels:

## Analysis 摘要

- 营收与获利:
- 重点数据:
- 未来展望:
- 正面叙事:
- 负面叙事:
- 预期迭代低阶事件:

## Behavior Finance Review

- 适用规则:
- 当前最多允许的 thesis_state:
- 还缺什么确认:
- 不允许说什么:

## 市场反应

market 数据可以解释预期变化，但不能反向改写公司披露事实。

| 窗口 | 价格反应 | 成交量 / 成交额 | 相对强弱 | 关键位置 / 备注 |
|---|---:|---:|---:|---|
| After-hours |  |  |  |  |
| Post 1D |  |  |  |  |
| Post 5D |  |  |  |  |
| Post 20D |  |  |  |  |

## 判断

- thesis_state:
- 当前策略含义:
- 未来储备价值:
- 不能升级的原因:

## 可证伪 Thesis

```yaml
thesis:
confirm_if:
  -
falsify_if:
  -
next_check:
  -
```

## 下一步验证计划

- 下一份财报要验证的指标:
- 要验证的价格 / 成交量确认:
- 要验证的 transcript / 管理层说法:
- 要解决的市场分歧:

## 失效条件

- 
