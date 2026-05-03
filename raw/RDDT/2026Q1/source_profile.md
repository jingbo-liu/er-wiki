---
event_id: RDDT-2026Q1
ticker: RDDT
period: 2026Q1
source_state: accepted
updated_at: 2026-05-02
---

# Source Profile

## Accepted Sources

| Data Type | Source Label | Authority | Access | Completeness | Original Path | Derived Path | Notes |
|---|---|---|---|---|---|---|---|
| company_release | RDDT_2026Q1_SEC_EX99_1 | regulatory_primary | stable | complete | originals/sec_ex99_1_press_release.md | — | SEC 8-K EX-99.1 Press Release。含 P&L、Balance Sheet、Cash Flow、ARPU metrics、non-GAAP reconciliation。浏览器工具获取，非 WebFetch（SEC 对 WebFetch 返回 403）。 |
| company_release | RDDT_2026Q1_SEC_EX99_2 | regulatory_primary | stable | complete | originals/sec_ex99_2_shareholder_letter.md | — | SEC 8-K EX-99.2 Shareholder Letter。含 CEO/COO/CFO 业务叙述、完整财务表格、分地区 metrics、指引、non-GAAP reconciliation。注：RDDT 的财务详情在 EX-99.2，ROKU 惯例是 EX-99.1；两者结构不同。 |
| earnings_call | RDDT_2026Q1_CALL_FOOL_EXTRACTED | third_party_transcript_with_official_webcast | browser | complete_structured_extraction | originals/earnings_call_transcript_extracted.md | — | The Motley Fool 完整 transcript（2026-05-01 发布）。因版权限制，以结构化提取形式存档：全部 prepared remarks 主题 + 全部 12 个分析师 Q&A。原始逐字 transcript 可在 fool.com 访问。 |
| earnings_call | RDDT_2026Q1_IR_WEBCAST | official_webcast_only | stable_discovery | webcast_anchor_only | — | — | investor.redditinc.com 确认 2026-04-30 webcast，1:30pm PT / 4:30pm ET。官方 transcript 在 webcast 后发布于 IR 网站；本次未直接使用官方文字稿。 |
| market_reaction | RDDT_2026Q1_AH_WEBSEARCH | third_party | websearch_aggregated | after_hours_summary | — | — | WebSearch 综合财经媒体：盘后 low $142 / high $164.64，5pm ET 报 $161.02 (+9.37%)。来源非交易所官方，用作 after-hours 参考。 |
| pre_earnings_state | RDDT_2026Q1_PRE_EARNINGS_WEBSEARCH | third_party | websearch_aggregated | complete_for_event_context | — | — | 2026-04-30 regular close $147.23，盘中区间 $143.39–$150.20。来源为 WebSearch 综合财经媒体。 |
| consensus_estimates | RDDT_2026Q1_CONSENSUS_WEBSEARCH | third_party | websearch_aggregated | partial | — | — | EPS consensus $0.58，Revenue consensus $611M。来源 CNBC 财报报道。 |

## Minimum Completeness Gate

- company_release: **passed**。EX-99.1（press release）和 EX-99.2（shareholder letter）均完整可访问，包含所有财务表格、non-GAAP reconciliation 和指引。
- earnings_call: **passed_structured_extraction**。Motley Fool transcript 完整页面可访问，已结构化提取全部 prepared remarks 和 12 个 Q&A。逐字转录因版权限制不存档，但信息完整性满足分析需求。
- market_reaction: **passed_third_party**。盘后数据来自 WebSearch 综合财经媒体，非交易所官方或富途用户确认。可用性足够，精确度低于富途手动确认。

## Source Exceptions Requiring Human Confirmation

- `RDDT_2026Q1_CALL_FOOL_EXTRACTED`：来源为第三方（Motley Fool），以结构化提取替代逐字记录。核心财务数据已由 SEC EX-99.1/EX-99.2 交叉验证，Q&A 内容仅来自此来源，需知悉其非官方属性。
- `RDDT_2026Q1_AH_WEBSEARCH` 和 `RDDT_2026Q1_PRE_EARNINGS_WEBSEARCH`：均来自 WebSearch 第三方媒体综合，非富途用户手动确认或交易所数据。如需精确盘后 OHLCV，建议用富途桌面端补确认。
- `RDDT_2026Q1_CONSENSUS_WEBSEARCH`：共识预期数据来自单一媒体报道，不排除不同来源有差异。

## RDDT vs ROKU 结构差异说明

ROKU 的主要财务文件是 EX-99.1（shareholder letter）。RDDT 的结构相反：
- EX-99.1 = 简短 press release（含 P&L 表、balance sheet、cash flow）
- EX-99.2 = 完整 shareholder letter（含 CEO/COO/CFO 叙述、图表、business highlights）

两份文件合并使用，等同于 ROKU 的单一 EX-99.1 shareholder letter。

## Rejected / Not Used

| Source | Reason |
|---|---|
| Seeking Alpha transcript | Motley Fool 已完整覆盖，不需要重复来源。|
| Yahoo Finance historical data | WebSearch 已获得所需价格区间，暂不需要。|
| MarketBeat / MarketScreener highlights | 非完整来源，不进入 raw。|
