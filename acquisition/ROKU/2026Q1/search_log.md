---
event_id: ROKU-2026Q1
ticker: ROKU
period: 2026Q1
updated_at: 2026-05-01
---

# Acquisition Log

记录找过什么、能不能访问、为什么接受或拒绝。这里是审计轨迹，不是读者正文。

| Checked At | Source | Result | Reason / Note |
|---|---|---|---|
| 2026-05-01 | SEC submissions / archives | accepted | 找到 ROKU 2026-04-30 8-K，Exhibit 99.1 为 Q1 2026 shareholder letter。SEC archive 可稳定访问。 |
| 2026-05-01 | Roku newsroom | accepted_discovery | 官方新闻稿确认 2026-04-30 发布 Q1 2026 results，并指向 Roku investor relations。 |
| 2026-05-01 | Roku investor relations | accepted_webcast_anchor | 官方 IR / newsroom 确认 2026-04-30 2pm PT / 5pm ET earnings call webcast，作为 call 真实性锚点。 |
| 2026-05-01 | Seeking Alpha transcript | fallback_partial | 页面可访问到标题、时间、参与者和部分开场内容；完整 transcript 受 JS / 登录限制影响，不作为 fully accepted raw。 |
| 2026-05-01 | MarketScreener transcript | rejected | 页面显示 transcript 来源为 S&P Capital IQ，但正文订阅锁定，不作为 raw。 |
| 2026-05-01 | Investing.com transcript | rejected | 可发现 transcript 页面，但此前 CLI 访问不稳定/403；不作为稳定 raw source。 |
| 2026-05-01 | MarketBeat transcript highlights | rejected_for_raw | 可作为搜索线索，但不是官方或完整 transcript，不进入 raw。 |
| 2026-05-01 | Futu user-provided after-hours data | accepted_market_manual | 用户手动确认：盘后最高 132，最低 115.05，成交额 1.77 亿美元，成交量 142 万股。 |
| 2026-05-01 | Yahoo chart API | rejected_for_after_hours | 普通 OHLCV 可作为 fallback，但盘后成交量不完整，不用于 AH market reaction。 |

## Open Source Tasks

- 若后续需要完整 earnings call 逐字稿，优先寻找 Roku 官方 transcript；若无官方文字稿，再使用 third-party transcript with official webcast anchor，并在 source_profile 中降级标注。
