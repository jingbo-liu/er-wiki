---
event_id: RDDT-2026Q1
ticker: RDDT
company: Reddit, Inc.
period: 2026Q1
company_fiscal_period: FY2026Q1
earnings_season: 2026Q1
earnings_season_tag: "#26Q1财报季#"
report_date: 2026-04-30
report_time: after_market

source_state: accepted
extract_state: reviewed
analysis_state: reviewed
behavior_review_state: pass
event_state: draft
thesis_state: watch_candidate
column_state: not_started
validation_state: not_due

source_profile: raw/RDDT/2026Q1/source_profile.md
extracts: extracts/RDDT/2026Q1/extracts.md
analysis: analysis/RDDT/2026Q1/analysis.md
behavior_finance_review: reviews/RDDT/2026Q1/behavior_finance_review.md
validation: validation/RDDT/2026Q1/validation.md
column:

behavior_rules_applied:
  - earnings_is_information_not_trade_signal
  - breakout_is_action_permission
  - validity_before_sustainability
  - volume_confirms_life
next_check:
  - post_1d
  - post_5d
  - post_20d
  - next_quarter
---

# Reddit 2026Q1 财报事件

## 一句话判断

RDDT 2026Q1 交出了增速（+69%）与利润率（EBITDA 40%、FCF 47%）并存的"1 of 1"财务模型，大幅超越共识预期；核心弱点是 U.S. DAUq 仅 +7%，post_1d/post_5d 价格确认待验证，当前最多是 evidence_only。

## 事件身份

- Ticker: RDDT
- 公司: Reddit, Inc.
- 公司财报期: FY2026Q1
- 归档财报季: 2026Q1 / #26Q1财报季#
- 发布日期: 2026-04-30
- 发布时间: after market（call 4:30pm ET）
- 核心 source labels: RDDT_2026Q1_SEC_EX99_1, RDDT_2026Q1_SEC_EX99_2, RDDT_2026Q1_CALL_FOOL_EXTRACTED, RDDT_2026Q1_IR_WEBCAST, RDDT_2026Q1_PRE_EARNINGS_WEBSEARCH, RDDT_2026Q1_AH_WEBSEARCH

## 当前状态

- source_state: accepted
- extract_state: reviewed
- analysis_state: reviewed
- behavior_review_state: pass
- thesis_state: watch_candidate
- validation_state: post_5d_confirmed
- column_state: not_started

## 财报前状态

- 财报前价格 / 趋势状态: 2026-04-30 regular close $147.23，日内区间 $143.39–$150.20。
- 关键支撑 / 阻力: 上方先看 $164–165（盘后高位区间）；近端支撑看 $143–147。
- 有效 / 无效交易区间: 财报前价格和 52 周高低、MA 数据未完整记录（待补充）。
- 财报前市场预期: 共识 EPS $0.58、Revenue $611M；实际大幅超越，说明财报前市场预期偏保守。
- 上一次事件留下的验证计划: none（首次归档）

## 已披露事实

| 字段 | 数值 | Source Label | 备注 |
|---|---:|---|---|
| Total revenue | $663.4M | RDDT_2026Q1_SEC_EX99_1 | +69% YoY；7th consecutive Q 60%+ growth |
| Advertising revenue | $624.9M | RDDT_2026Q1_SEC_EX99_1 | +74% YoY |
| Other revenue | $38.4M | RDDT_2026Q1_SEC_EX99_1 | +15% YoY（AI 授权等） |
| Gross margin | 91.5% | RDDT_2026Q1_SEC_EX99_1 | +100 bps YoY；7th consecutive Q 90%+ |
| Net income | $204.0M | RDDT_2026Q1_SEC_EX99_1 | +680% YoY；net margin 30.7% |
| Diluted EPS | $1.01 | RDDT_2026Q1_SEC_EX99_1 | vs consensus $0.58；beat +74% |
| Adjusted EBITDA | $266.0M | RDDT_2026Q1_SEC_EX99_1 | +131% YoY；40.1% margin |
| Free Cash Flow | $311.2M | RDDT_2026Q1_SEC_EX99_1 | +146% YoY；46.9% margin |
| CapEx | $1.1M | RDDT_2026Q1_SEC_EX99_1 | 0.2% of revenue |
| Cash & investments | $2,770.6M | RDDT_2026Q1_SEC_EX99_1 | as of March 31, 2026 |
| DAUq Global | 126.8M | RDDT_2026Q1_SEC_EX99_1 | +17% YoY |
| DAUq U.S. | 53.5M | RDDT_2026Q1_SEC_EX99_1 | +7% YoY；logged-in U.S. +1% |
| DAUq International | 73.3M | RDDT_2026Q1_SEC_EX99_1 | +26% YoY |
| ARPU Global | $5.23 | RDDT_2026Q1_SEC_EX99_1 | +44% YoY |
| ARPU U.S. | $9.63 | RDDT_2026Q1_SEC_EX99_1 | +54% YoY |
| ARPU International | $2.02 | RDDT_2026Q1_SEC_EX99_1 | +51% YoY |
| Q2 Revenue guidance | $715M–$725M | RDDT_2026Q1_SEC_EX99_1 | 43%–45% YoY growth |
| Q2 Adj. EBITDA guidance | $285M–$295M | RDDT_2026Q1_SEC_EX99_1 | ~40% margin at midpoint |

## 电话会 / Transcript 解读

- 管理层语气: Huffman 明显积极，反复强调"1 of 1 company"、"oil for the modern internet"；多次引用 Rule of 109 和 300+ 科技公司比较。
- 指引可信度: Q2 指引 $715–725M 有 2-3 周可见度背书；管理层未给出全年指引，属于保守披露惯例。
- 反复出现的主题: 100M U.S. DAU 目标、Reddit Max 规模化、DPA/Shopping ads、AI 数据价值、国际增长、ML foundational improvements。
- 分析师追问 / 质疑: U.S. DAU 增速路径（多位分析师）、Reddit Max 规模化时间线、AI 授权定价是否充分、logged-in vs logged-out ARPU 差异。
- 回避或薄弱回答: Huffman 拒绝给出 100M DAU 时间线；拒绝说明 Google/OpenAI 合作的独家性；AI 授权收入未具体量化。
- 叙事变化: 从"亏损平台寻找商业化路径"转向"盈利科技平台，资本配置开始回流股东（$995M 回购项目）"。
- source labels: RDDT_2026Q1_CALL_FOOL_EXTRACTED, RDDT_2026Q1_IR_WEBCAST

## Analysis 摘要

- 核心变化: 财务模型发生质的变化——高增速与高利润率同时兑现，ARPU 是主要增长引擎，CapEx $1M 验证资本轻量模型。
- 支持证据: Revenue +69%，Adj. EBITDA +131%，FCF +146%，SBC 占比 12%（vs 27.4%），EPS beat +74%，Revenue beat +8.5%。
- 管理层解释: Reddit Max 是广告效率升级的关键新变量；AI 数据是长期战略资产；100M DAU 目标是长期重心；foundational ML improvements 正在进行中。
- 反证风险: U.S. DAUq +7%（logged-in +1%）是最重要的结构性弱点；Other revenue +15% 与 AI 叙事不匹配；Reddit Max 基于有限测试数据。
- 后续验证变量: Q2 revenue 是否落 $715–725M；EBITDA margin 是否维持 40%；U.S. DAUq 是否加速；Max 渗透率是否有数字披露；post_1d/post_5d 价格确认。

## Behavior Finance Review

- 适用规则: earnings_is_information_not_trade_signal, breakout_is_action_permission, validity_before_sustainability, volume_confirms_life。
- 当前最多允许的 thesis_state: evidence_only。
- 还缺什么确认: post_1d/post_5d 价格和成交量；财报前完整 MA 和 52 周高低数据。
- 不允许说什么: 不能说已经是行动信号；不能把盘后涨幅等同于持续市场承认；不能把 Reddit Max 早期测试结果当规模化确认。

## 市场反应

market 数据可以解释预期变化，但不能反向改写公司披露事实。

| 窗口 | 价格反应 | 成交量 | 相对强弱 | 备注 |
|---|---:|---:|---:|---|
| Pre-earnings close | $147.23 | 日内区间 $143.39–$150.20 | pending | 2026-04-30 regular close |
| After-hours | Low $142 / High $164.64 | pending | pending | WebSearch 综合媒体；5pm ET 报 $161.02 (+9.37%) |
| Post 1D | $166.48 (+13.82%) | 14.25M（2.7x avg） | pending vs NASDAQ | 2026-05-01 regular close；超越 $160+ 阈值 |
| Post 5D | $167.64 (+13.86%) | 7.18M（~1.4x avg） | RDDT +13.86% vs NASDAQ +0.05% | 2026-05-07 regular close；守住 $155+ 阈值；升级至 watch_candidate |
| Post 20D | pending | pending | pending | 待验证 |

## 判断

- thesis_state: watch_candidate
- 当前策略含义: post_5d 价格确认完成，升级为 watch_candidate；下一步关注 post_20d 价格稳定性与 Q2 财报数据验证。
- 未来储备价值: 较高——如果 Q2 数据兑现指引并且 U.S. DAU 出现加速迹象，RDDT 的"盈利平台"重估可能刚开始。
- 不能升级的原因: post_1d/post_5d 价格承认未验证；U.S. DAU 结构性弱点未改善。

## 可证伪 Thesis

```yaml
thesis: RDDT 2026Q1 证明了高增速与高利润率的共存，财务模型质量明确提升；但 U.S. DAU 增速疲软是结构性弱点，是否形成可持续重估需要价格 follow-through 与下一季数据双重验证。
confirm_if:
  - post_1d/post_5d 收盘维持 $160+ 或至少守住 $150 以上，成交量支持，相对 NASDAQ 不弱。
  - Q2 revenue 落在 $715–725M，EBITDA margin 维持 40% 附近。
  - U.S. DAUq 在 Q2 出现加速（哪怕从 +7% 到 +10%+）。
  - Reddit Max 渗透率数字有具体披露，且呈上升趋势。
falsify_if:
  - post_1d/post_5d 快速回吐至 $147（财报前 close）以下，且弱于 NASDAQ。
  - Q2 revenue 明显低于 $715M 下限或 EBITDA margin 跌破 38%。
  - U.S. DAUq 在 Q2 继续 +7% 以下且管理层无法给出改善路径。
  - Other revenue（AI 授权）在 Q2 继续仅 +15% 区间，AI 叙事与财务持续脱节。
next_check:
  - post_1d
  - post_5d
  - next_quarter
```

## 下一步验证计划

- 下一份财报要验证的指标: Q2 revenue vs $715–725M 指引；Adj. EBITDA margin vs 40%；U.S. DAUq 增速；Reddit Max 渗透率（如披露）；Other revenue 增速是否加速。
- 要验证的价格 / 成交量确认: post_1d 收盘是否维持 $160+ 或至少 $150+ 上方；成交量是否支持；相对 NASDAQ 是否强。
- 要验证的 transcript / 管理层说法: U.S. DAU 加速进展；Max 规模化时间线；AI 授权合同续签或新增。
- 要解决的市场分歧: RDDT 是 DAU 增速停滞但靠 ARPU 驱动的短期窗口，还是正在发生盈利平台重估的早期阶段。

## 失效条件

- U.S. DAUq 持续低个位数增速且 ARPU 扩张放缓，说明收入增速天花板快速临近。
- Q2 EBITDA margin 跌破 38%，说明 Q1 的利润率水平是阶段性的，不是结构性的。
- Reddit Max 规模化遇阻，大规模采纳后 CPA 改善显著低于测试结果。
- 财报后价格确认失败，且后续没有重新站回 $155+ 有效区间。
