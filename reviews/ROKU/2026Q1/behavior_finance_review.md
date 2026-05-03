---
event_id: ROKU-2026Q1
ticker: ROKU
period: 2026Q1
behavior_review_state: pass
thesis_state_before: evidence_only
thesis_state_after: evidence_only
analysis_reviewed: analysis/ROKU/2026Q1/analysis.md
updated_at: 2026-05-02
---

# Behavior Finance Review

这是当下 guardrail，只决定“现在最多能说到哪里”，不做事后复盘。

## Review Decision

- decision: pass
- max_allowed_thesis_state: evidence_only

理由：重写后的 analysis 已经把基本面改善、管理层解释、反证风险和 validation 变量分开。ROKU 2026Q1 可以进入强证据记录，但 post_1d / post_5d 的正式价格、成交量、相对强弱尚未进入 validation，因此不能升级为 `watchlist_upgrade` 或 `action_candidate`。

## Applied Rules

- `earnings_is_information_not_trade_signal`：财报改善只能提高研究重要性，不能直接变成交易动作。
- `volume_confirms_life`：盘后成交额和成交量有参考价值，但正式交易时段的成交量和收盘位置才决定市场是否承认。
- `validity_before_sustainability`：Q1 让平台货币化质量改善 thesis 更有效，但持续性仍要看 Q2 / H2。
- `breakout_is_action_permission`：没有 post_1d / post_5d 的价格位置确认，不给行动许可。

## Drift Checks

- 是否把财报误当交易信号：未发现。analysis 明确保留在 `evidence_only`。
- 是否用市场反应改写公司事实：未发现。盘后数据只作为 market reaction，不进入公司披露事实。
- 是否把人工 transcript 当官方 transcript：未发现。电话会材料在 source profile 中标记为 `manual_user_provided`，官方 webcast 只作为事件锚点。
- 是否过度放大管理层叙事：已控制。Home Screen、AI、OEM cost advantage 都被标为待验证或辅助变量。
- 是否保留反证路径：已保留。Devices margin、Subscriptions gross margin、广告毛利率、Streaming hours 和 post_1d / post_5d 都进入后续检查。

## Required Patches

- 补 post_1d 正式交易日：收盘价、成交量、日内质量、相对 NASDAQ / CTV peers 表现、是否守住 118.28-120。
- 补 post_5d follow-through：是否回吐财报反应，是否形成新有效价格区间。
- next_quarter 继续检查 Platform growth、Advertising gross margin、Subscriptions gross margin、Devices gross margin 和 H2 visibility。

## Upgrade Conditions

- 若 post_1d / post_5d 显示价格站稳财报后关键区间，且成交量和相对强弱支持，可考虑 `evidence_only -> watchlist_upgrade`。
- 若后续季度继续兑现 Platform growth、广告毛利率、订阅毛利率和 FCF 路径，并且价格结构确认，才考虑 `action_candidate`。

## Downgrade / Invalid Conditions

- 如果 Q2 Platform growth 明显低于约 20%，Q1 可能更多是事件性拉动。
- 如果 Advertising gross margin 不能维持在 60% 附近，广告平台化质量会被削弱。
- 如果 Subscriptions gross margin 跌破 41%-42% 管理层路径，订阅增长质量需要重估。
- 如果 Devices margin 在 H2 因 memory cost 明显恶化，且 OEM volume 没有验证，BOM advantage 叙事应被削弱。
- 如果 post_1d / post_5d 快速回吐盘后涨幅并弱于相关指数，市场承认不足。
