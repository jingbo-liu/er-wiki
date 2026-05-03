---
event_id: RDDT-2026Q1
ticker: RDDT
period: 2026Q1
behavior_review_state: pass
thesis_state_before: not_started
thesis_state_after: evidence_only
updated_at: 2026-05-02
---

# Behavior Finance Review

这是当下 guardrail，只决定"现在最多能说到哪里"，不做事后复盘。

## Review Decision

- decision: **pass**
- max_allowed_thesis_state: **evidence_only**

## Applied Rules

- **earnings_is_information_not_trade_signal**：RDDT 2026Q1 财报强劲（EPS beat +74%，Revenue beat +8.5%，EBITDA margin 40%），但财报本身不是买卖信号。盘后上涨 ~12% 是市场对财报的初步反应，不是交易动作的许可。
- **breakout_is_action_permission**：财报前 regular close $147.23，盘后高点 $164.64。这个初步涨幅需要在正式交易时段被确认（post_1d 收盘站稳、成交量支持）才构成行动许可。目前 post_1d 数据未进入系统。
- **validity_before_sustainability**：Q1 数据让"40% EBITDA margin + 69% 收入增长"的叙事"有效"，但可持续性需要 Q2 数据验证。尤其是 Reddit Max 规模化、U.S. DAU 加速、ARPU 持续扩张等关键变量尚未经过多个季度确认。
- **volume_confirms_life**：盘后成交量数据目前来自第三方媒体，不是精确的交易所官方数据。post_1d 正式交易日的成交量是第一个关键验证点。

## Drift Checks

- 是否把财报误当交易信号：**否**。analysis.md 明确标注 post_1d/post_5d 价格确认待验证，thesis_state 最多 evidence_only。
- 是否用市场反应改写公司事实：**否**。盘后涨幅作为市场反应记录在 extracts，不影响财务数据判断。
- 是否把第三方 transcript 当官方 transcript：**否**。source_profile 明确标注 RDDT_2026Q1_CALL_FOOL_EXTRACTED 为 third_party_transcript_with_official_webcast，且注明为结构化提取非逐字记录。关键财务数据均由 SEC EX-99.1/EX-99.2 交叉验证。
- 是否缺少价格 / 成交量 / 位置确认：**是（待补）**。post_1d 价格和成交量尚未记录。财报前无明确 52 周高低标注（需补充，参考 ROKU 体例）。

## Required Patches

- 补充 validation.md 的 post_1d 数据（2026-05-01 regular close）后，方可重新评估 thesis_state 是否升级至 watch_candidate。
- 建议补充财报前 52 周高低和 MA5/MA10/MA30 数据以完善 pre-earnings state（当前仅有 regular close $147.23 和日内区间）。

## Upgrade Conditions

- thesis_state → watch_candidate：post_1d/post_5d 收盘价维持在盘后高位区间（$160+）上方或至少守住 $150 以上，成交量支持，相对 NASDAQ 强。
- 升级操作必须等人工指令，agent 不能自主升级。

## Downgrade / Invalid Conditions

- 若 post_1d/post_5d 快速回吐至 $147 以下（财报前 regular close），视为市场拒绝承认基本面改善。
- 若 Q2 revenue 明显低于 $715M 或 EBITDA margin 跌破 38%，当前 thesis 削弱。
- 若 U.S. DAUq 在 Q2 继续不加速，100M 目标叙事可信度下降。
