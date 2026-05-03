---
event_id: ROKU-2026Q1
ticker: ROKU
company: Roku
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
thesis_state: evidence_only
column_state: approved
validation_state: not_due

source_profile: raw/ROKU/2026Q1/source_profile.md
extracts: extracts/ROKU/2026Q1/extracts.md
analysis: analysis/ROKU/2026Q1/analysis.md
behavior_finance_review: reviews/ROKU/2026Q1/behavior_finance_review.md
validation: validation/ROKU/2026Q1/validation.md
column: columns/ROKU/2026Q1/column.md

behavior_rules_applied:
  - earnings_is_information_not_trade_signal
  - volume_confirms_life
  - validity_before_sustainability
  - breakout_is_action_permission
next_check:
  - post_1d
  - post_5d
  - post_20d
  - next_quarter
---

# Roku 2026Q1 财报事件

## 一句话判断

Roku 2026Q1 把平台业务的增长和利润兑现同时摆到了台面上，尤其是 Advertising / Subscriptions 拆分后更容易看清平台质量；电话会进一步确认管理层对 Platform 增长、广告毛利和 margin 扩张有信心，但 post_1d/post_5d 市场确认还没进入系统，当前最多是 `evidence_only`。

## 事件身份

- Ticker: ROKU
- 公司: Roku
- 公司财报期: FY2026Q1
- 归档财报季: 2026Q1 / #26Q1财报季#
- 发布日期: 2026-04-30
- 发布时间: after market
- 核心 source labels: ROKU_2026Q1_SEC_EX99_1, ROKU_2026Q1_NEWSROOM, ROKU_2026Q1_CALL_USER_PROVIDED, ROKU_2026Q1_PRE_EARNINGS_FUTU_APP, ROKU_2026Q1_AH_FUTU_USER

## 当前状态

- source_state: accepted
- analysis_state: reviewed
- behavior_review_state: pass
- thesis_state: evidence_only
- validation_state: not_due
- column_state: approved

## 财报前状态

- 财报前价格 / 趋势状态: 2026-04-30 regular close 116.560，+3.50%，成交量 645.230 万股；价格高于 MA5 113.820、MA10 114.212、MA30 103.795，处在 4 月快速修复后的高位。2026-04-24 已在 115.220 收盘，说明财报前已有高位整理。
- 关键支撑 / 阻力: 上方先看 118.28-120；近端支撑先看 110-112.62，其次 MA30 附近 103.8。
- 有效 / 无效交易区间: 财报前已接近 52 周高点 120，不能视为低位反转；财报后若继续上行，需要成交量和 follow-through 证明有效。
- 财报前市场预期: 价格已经提前修复并接近前高，说明市场并非低预期状态。
- 上一次事件留下的验证计划: none

## 已披露事实

只放来自 accepted raw / extracts 的关键事实。

| 字段 | 数值 | Source Label | 备注 |
|---|---:|---|---|
| Total net revenue | $1.248879B | ROKU_2026Q1_SEC_EX99_1 | +22% YoY |
| Platform revenue | $1.131230B | ROKU_2026Q1_SEC_EX99_1 | +28% YoY |
| Advertising revenue | $612.705M | ROKU_2026Q1_SEC_EX99_1 | +27% YoY |
| Subscriptions revenue | $518.525M | ROKU_2026Q1_SEC_EX99_1 | +30% YoY |
| Devices revenue | $117.649M | ROKU_2026Q1_SEC_EX99_1 | -16% YoY |
| Advertising gross margin | 60.5% | ROKU_2026Q1_SEC_EX99_1 | segment gross margin |
| Subscriptions gross margin | 41.1% | ROKU_2026Q1_SEC_EX99_1 | segment gross margin |
| Devices gross margin | -16.3% | ROKU_2026Q1_SEC_EX99_1 | hardware remains gross-loss making |
| Operating income | $51.772M | ROKU_2026Q1_SEC_EX99_1 | GAAP profitable |
| Net income | $85.700M | ROKU_2026Q1_SEC_EX99_1 | Diluted EPS $0.57 |
| Adjusted EBITDA | $148.382M | ROKU_2026Q1_SEC_EX99_1 | +165% YoY |
| TTM free cash flow | $538.769M | ROKU_2026Q1_SEC_EX99_1 | TTM |
| Q1 share repurchase | $100M | ROKU_2026Q1_SEC_EX99_1 | $250M since Q3 under $400M program |
| FY2026E Adjusted EBITDA | $675M | ROKU_2026Q1_SEC_EX99_1 | company outlook |

## 电话会 / Transcript 解读

- 管理层语气: 明显积极，Anthony 反复强调 outstanding quarter、super happy、great path。
- 指引可信度: Q2 可见度较强，H2 因 macro / political visibility 保守；Dan 表示 FY Platform revenue guidance 上调超过 $100M。
- 反复出现的主题: platform segmentation, programmatic DSP, advertising margin, subscriptions, AI, home screen, free cash flow path, devices memory cost。
- 分析师追问 / 质疑: Q1 到 Q2/FY bridge、memory cost、DSP 贡献、Advertising gross margin 可持续性、Subscriptions gross margin、Devices 下滑、Walmart / distribution、Howdy 规模。
- 回避或薄弱回答: 管理层没有量化 Amazon / DSP 单项贡献，也没有确认 Howdy 外部 subscriber 数字；H2 guidance 仍以保守可见度处理。
- 叙事变化: 从单一 Platform 口径进一步拆分为 Advertising 与 Subscriptions，同时电话会强化了 Roku 作为 open / interoperable CTV ad platform 的定位。
- source labels: ROKU_2026Q1_SEC_EX99_1, ROKU_2026Q1_CALL_USER_PROVIDED, ROKU_2026Q1_OFFICIAL_WEBCAST。

## Analysis 摘要

- 核心变化: Roku 从单一 Platform 叙事转向 Advertising / Subscriptions 两条可跟踪货币化曲线，同时利润率、现金流和回购进入市场可跟踪范围。
- 支持证据: Platform +28%，Advertising +27%，Subscriptions +30%；Advertising gross margin 60.5%；Adjusted EBITDA +165%；TTM FCF $538.8M；Q1 repurchase $100M。
- 管理层解释: Q1 受 Olympics / Super Bowl、订阅和 M&E spend 支撑；第三方 DSP、Home Screen、Premium Subscriptions、FCF per share 是管理层重点叙事。
- 反证风险: Devices gross margin -16.3%；H2 memory cost 可能继续压制硬件毛利；Q1 有事件性拉动；H2 macro / political visibility 仍弱。
- 后续验证变量: Q2 Platform growth 是否接近 20%；Advertising gross margin 是否维持 60% 附近；Subscriptions gross margin 是否稳定在 41%-42%；Devices loss 是否收敛；post_1d/post_5d 是否确认市场承认。

## Behavior Finance Review

- 适用规则: earnings_is_information_not_trade_signal, volume_confirms_life, validity_before_sustainability, breakout_is_action_permission。
- 当前最多允许的 thesis_state: evidence_only。
- 还缺什么确认: post_1d/post_5d 价格和成交量确认。
- 不允许说什么: 不能说已经是行动信号，不能把盘后反应等同于持续市场承认。

## 市场反应

market 数据可以解释预期变化，但不能反向改写公司披露事实。

| 窗口 | 价格反应 | 成交量 / 成交额 | 相对强弱 | 关键位置 / 备注 |
|---|---:|---:|---:|---|
| Pre-earnings close | 116.560 / +3.50% | 6.45230M shares / $756.3M | pending | 04/30 regular close，财报发布前状态 |
| After-hours | high 132 / low 115.05 | 1.42M shares / $177M | pending | 富途用户确认 |
| Pre-market 05/01 | 126.620 / +8.63%; 126.240 / +8.30% | pending | pending | 富途 05:22 和 05:27 ET 盘前观察；不能替代 post_1d |
| Post 1D | pending | pending | pending | 待 05/01 regular close 验证 |
| Post 5D | pending | pending | pending | 待验证 |
| Post 20D | pending | pending | pending | 待验证 |

## 判断

- thesis_state: evidence_only
- 当前策略含义: 财报事件值得记录，但还不能升级为行动候选。
- 未来储备价值: 较高，重点看平台拆分后增长质量、盈利杠杆和 FCF 路径能否延续。
- 不能升级的原因: post_1d/post_5d 价格承认未验证。

## 可证伪 Thesis

```yaml
thesis: Roku 2026Q1 显示平台增长质量和经营杠杆开始同时兑现，但是否形成可持续重估，需要价格 follow-through 与下一季数据验证。
confirm_if:
  - post_1d/post_5d 价格站稳 118.28-120 上方或至少守住财报后关键区间，成交量和相对强弱支持。
  - Q2/FY2026 指引兑现，Platform growth 和 adjusted EBITDA margin 延续。
  - Devices 毛利压力没有侵蚀整体盈利改善。
falsify_if:
  - 财报后涨幅快速回吐，且弱于相关指数。
  - Subscriptions 或 Advertising 增长明显放缓。
  - Devices 成本压力扩大并拖累 consolidated profitability。
next_check:
  - post_1d
  - post_5d
  - next_quarter
```

## 下一步验证计划

- 下一份财报要验证的指标: Platform revenue growth, Advertising growth, Subscriptions growth, Adjusted EBITDA margin, free cash flow。
- 要验证的价格 / 成交量确认: post_1d/post_5d 是否站稳 118.28-120 上方或至少守住财报后关键区间，成交量是否支持。
- 要验证的 transcript / 管理层说法: 后续关注管理层关于 H2 political/macro visibility、Devices memory cost、Advertising gross margin、home screen monetization 的兑现情况。
- 要解决的市场分歧: Roku 是周期性广告 beta，还是正在转为高现金流平台资产。

## 失效条件

- Q2 开始 Platform growth 明显低于指引隐含预期。
- Devices 毛利压力持续扩大并拖累整体 margin。
- Free cash flow path 被削弱或撤回。
- 财报后价格确认失败，且后续没有重新站回有效交易区间。
