---
event_id: ROKU-2026Q1
ticker: ROKU
period: 2026Q1
source_state: accepted
updated_at: 2026-05-01
---

# Source Profile

## Accepted Sources

| Data Type | Source Label | Authority | Access | Completeness | Original Path | Derived Path | Notes |
|---|---|---|---|---|---|---|---|
| company_release | ROKU_2026Q1_SEC_EX99_1 | regulatory_primary | stable | complete | originals/sec_exhibit_99_1.htm | derived/sec_exhibit_99_1.md | SEC 8-K Exhibit 99.1 shareholder letter。 |
| company_release | ROKU_2026Q1_NEWSROOM | official_primary | stable | complete_for_release_notice | originals/roku_newsroom_release.html |  | Roku 官方新闻稿，确认 Q1 2026 results 发布与 webcast。 |
| earnings_call | ROKU_2026Q1_CALL_USER_PROVIDED | manual_user_provided | user_provided | complete_transcript | originals/earnings_call_transcript_user.md |  | 用户提供完整电话会文字稿，官方 webcast 作为事件锚点。 |
| earnings_call | ROKU_2026Q1_OFFICIAL_WEBCAST | official_webcast_only | stable_discovery | webcast_anchor_only |  |  | 官方 IR / newsroom 确认 call webcast。 |
| market_reaction | ROKU_2026Q1_AH_FUTU_USER | broker_user_confirmed | manual_user_confirmed | complete_for_ah_summary | originals/futu_after_hours.md |  | 用户手动确认盘后 high/low/turnover/volume。 |
| pre_earnings_state | ROKU_2026Q1_PRE_EARNINGS_FUTU_APP | broker_user_confirmed | agent_read_from_futu_app | complete_for_event_context | originals/futu_pre_earnings_state_2026-04-30.md |  | 财报前 regular close、OHLCV、均线和关键区间观察。 |
| market_reaction | ROKU_2026Q1_PREMARKET_FUTU_APP | broker_user_confirmed | agent_read_from_futu_app | premarket_observation | originals/futu_premarket_2026-05-01.md |  | 05/01 盘前观察，不能替代 post_1d 收盘验证。 |

## Derived Copies

| Derived Path | Derived From | Method | Notes |
|---|---|---|---|
| derived/sec_exhibit_99_1.md | originals/sec_exhibit_99_1.htm | extracted / summarized | 只抽取关键表格和段落，不能替代 SEC 原始 HTML。 |

## Minimum Completeness Gate

- company_release: passed。SEC Exhibit 99.1 完整可访问，包含 shareholder letter、关键财务表、outlook 和 non-GAAP reconciliation。
- earnings_call: passed。用户提供完整电话会文字稿，包含 prepared remarks、Q&A、speaker names；官方 webcast 作为事件锚点。
- market_reaction: passed_for_after_hours_manual。用户提供 high、low、成交额、成交量，来源为富途手动确认。

## Source Exceptions Requiring Human Confirmation

- `ROKU_2026Q1_CALL_USER_PROVIDED` 是 `manual_user_provided`，用户已在当前对话中提供完整文本，用于补齐 call raw。
- `ROKU_2026Q1_AH_FUTU_USER` 会影响市场反应结论，但用户已在当前对话中手动确认。
- `ROKU_2026Q1_PRE_EARNINGS_FUTU_APP` 是 agent 从富途桌面端读取的财报前状态，用于事件上下文和后续 price validation。
- `ROKU_2026Q1_PREMARKET_FUTU_APP` 是 agent 从富途桌面端读取的盘前观察，只能作为 market reaction 补充，不作为 post_1d validation。
- 若未来使用 `third_party_transcript_only` 作为关键证据，需要另行人工确认。

## Rejected / Not Used

| Source | Reason |
|---|---|
| MarketScreener shareholder letter mirror | SEC Exhibit 99.1 可获得，因此 mirror 不进入 raw。 |
| Seeking Alpha full transcript | 页面只能稳定访问到部分内容，完整 transcript 受 JS / 登录影响；暂不作为 accepted raw。 |
| MarketScreener transcript | 订阅锁定，不完整。 |
| Investing.com transcript | 访问稳定性不足，不作为 pipeline raw source。 |
| MarketBeat transcript highlights | 非完整 transcript，不作为 raw。 |
| Yahoo after-hours data | 盘后成交量不完整，不用于 AH market reaction。 |
