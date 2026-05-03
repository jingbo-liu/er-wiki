---
event_id: RDDT-2026Q1
ticker: RDDT
period: 2026Q1
updated_at: 2026-05-02
---

# Acquisition Log

记录找过什么、能不能访问、为什么接受或拒绝。这里是审计轨迹，不是读者正文。

| Checked At | Source | Result | Reason / Note |
|---|---|---|---|
| 2026-05-02 | SEC EDGAR (browser) | accepted | CIK 1713445。找到 8-K 2026-04-30，Accession 0001713445-26-000067。浏览器工具可正常访问，WebFetch 返回 403。 |
| 2026-05-02 | SEC EX-99.1 (press release) | accepted | earningspressreleaseq126.htm。完整财报新闻稿，含 P&L、Balance Sheet、Cash Flow、ARPU 表、non-GAAP reconciliations。 |
| 2026-05-02 | SEC EX-99.2 (shareholder letter) | accepted | exhibit992q126.htm。完整股东信，含 CEO/COO/CFO 业务叙述、详细指引、图表数据、all financial tables。 |
| 2026-05-02 | The Motley Fool transcript | accepted_structured_extraction | fool.com 完整 transcript 可访问，无需登录。因版权限制不能逐字复制，已做完整结构化提取：全部 prepared remarks 主题 + 全部 12 个 Q&A（发言人 + 话题 + 内容要点）。 |
| 2026-05-02 | Seeking Alpha transcript | not_attempted | Motley Fool 已覆盖，不需要 Seeking Alpha。 |
| 2026-05-02 | Reddit IR 官方页面 | accepted_webcast_anchor | investor.redditinc.com 确认 2026-04-30 发布 Q1 results，webcast 时间 1:30pm PT / 4:30pm ET。transcript 将在 webcast 结束后发布在 IR 网站。 |
| 2026-05-02 | Market data (WebSearch) | accepted_third_party | 通过 WebSearch 获取：regular close $147.23，盘中区间 $143.39–$150.20，盘后区间 low $142 / high $164.64，盘后约 5pm ET 报价 $161.02 (+9.37%)。来源为财经媒体综合报道（CNBC, public.com 等）。 |
| 2026-05-02 | Consensus estimates | accepted_third_party | WebSearch 获取：EPS consensus $0.58，Revenue consensus $611M。来源：CNBC 财报报道。 |

## Open Source Tasks

- post_1d / post_5d 价格和成交量：需财报后 1D（2026-05-01 收盘）和 5D（2026-05-07 收盘）数据，届时更新 validation.md。
- 富途盘后精确数据：本次通过 WebSearch 获取第三方报道数据，如需精确盘后 OHLCV 建议用富途桌面端手动确认。
