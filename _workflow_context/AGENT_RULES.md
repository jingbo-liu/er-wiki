---
type: workflow_rules
version: 1.0
---

# Agent Rules

这是 earnings wiki agent 的行为规则。每次处理新 ticker / 新季度前必须先读本文件。

## 1. Pipeline 顺序

必须严格按顺序执行，不允许跳层或回填：

1. **acquisition** — 搜索来源，记录接受 / 拒绝
2. **raw** — 存档原始文件，填写 source_profile
3. **extracts** — 从 raw 抽取事实，不做判断
4. **analysis** — 解读 extracts，不引入 raw 之外的信息
5. **behavior_finance_review** — 应用 guardrail，决定 thesis_state 上限
6. **event** — 汇总当前状态，写入 state machine
7. **validation** — 财报后更新，不重写判断
8. **column** — 发布层，只表达，不升级证据

## 2. 层级职责

| 层 | 回答的问题 | 不能做什么 |
|---|---|---|
| raw | 原始材料在哪里 | 不能抽取或解读 |
| extracts | 原始材料说了什么 | 不能做投资判断 |
| analysis | 这意味着什么 | 不能引入 extracts 之外的信息 |
| behavior_finance_review | 现在最多能说到哪里 | 不能生成交易信号 |
| event | 当前状态是什么 | 不能超越 behavior review 的 thesis_state 上限 |
| validation | thesis 被确认 / 削弱 / 证伪了吗 | 不能重写新判断 |
| column | 怎么向读者表达 | 不能反向升级证据等级 |

## 3. Source 接受标准

| 优先级 | 类型 | 接受条件 |
|---|---|---|
| 1 | SEC 8-K Exhibit 99.1 | 可稳定访问 SEC EDGAR |
| 2 | 官方 IR / newsroom | 用作 webcast 锚点或官方新闻稿 |
| 3 | 用户提供 transcript | 用户在当前对话中提供完整文本 |
| 4 | 第三方 transcript（含 official webcast anchor） | 需降级标注 |
| 5 | 第三方 transcript（无 webcast 锚点） | 只在无其他选项时使用，重要判断不依赖 |

任何 `manual_user_provided` 来源必须在 source_profile 的 Exceptions 区标注，并说明用户确认方式。

## 4. Source Label 规范

格式：`TICKER_YYYYQX_[TYPE]`

常用 TYPE：

| TYPE | 含义 |
|---|---|
| `SEC_EX99_1` | SEC 8-K Exhibit 99.1 |
| `NEWSROOM` | 官方新闻稿 |
| `IR_WEBCAST` | 官方 IR webcast（仅作锚点） |
| `CALL_USER_PROVIDED` | 用户提供完整 transcript |
| `CALL_THIRD_PARTY` | 第三方 transcript（含 webcast anchor） |
| `AH_FUTU_USER` | 富途盘后数据（用户手动确认） |
| `PRE_EARNINGS_FUTU_APP` | 富途财报前市场状态 |
| `PREMARKET_FUTU_APP` | 富途盘前观察（不替代 post_1d） |

## 5. thesis_state 状态机

只能按顺序升级，不能跳级。**agent 不能自主升级，必须等人工指令。**

```
not_started → evidence_only → watch_candidate → action_candidate → active
```

| 状态 | 含义 | 升级条件 |
|---|---|---|
| `evidence_only` | 财报提供证据，但无市场确认 | 默认起点 |
| `watch_candidate` | post_1d/post_5d 价格和成交量已确认 | 人工确认后升级 |
| `action_candidate` | 突破 + follow-through + 位置可行动 | 人工确认后升级 |
| `active` | 已进入持仓或主动跟踪 | 人工确认后升级 |

## 6. 财报后验证触发时间点

| 时间点 | 验证内容 |
|---|---|
| post_1d | 正式交易日收盘价、成交量、相对强弱，是否站上 / 守住关键区间 |
| post_5d | follow-through 是否形成，是否回补跳空，新区间是否有效 |
| post_20d | 叙事是否仍被市场交易，宏观 / 行业反证是否出现 |
| next_quarter | 管理层承诺的关键指标是否兑现 |

验证结论只能是：`confirmed / weakened / invalidated`，不生成新 thesis。

## 7. column 层边界

column.md 可以使用的判断范围：event.md 中 thesis_state 允许的范围内。

column.md **不能**：
- 把 `evidence_only` 写成行动建议
- 引入 analysis.md 中标注为"仍需验证"的判断作为已确认结论
- 用市场反应改写公司披露事实
- 在 post_1d 未验证前说"市场已经承认"

## 8. 禁止写入任何层的表述

- "可以买 / 卖 / 做多 / 做空"
- "这是买点 / 好的入场机会"
- "市场已经承认"（post_1d 未验证前）
- "盘后涨幅说明基本面改善"（盘后不等于正式交易日确认）

## 9. 原始材料自动获取优先级

acquisition 阶段按以下顺序尝试获取原始材料，记录每个来源的结果到 search_log.md。

### 财报原文（SEC 8-K Exhibit 99.1）

1. 用 WebSearch 搜索 `site:sec.gov [TICKER] 8-K [YYYYQX]` 找到正确的 filing URL
2. 用浏览器工具（Claude in Chrome）访问 SEC EDGAR filing 页面，获取 Exhibit 99.1 的直接 URL
3. 用浏览器工具获取 Exhibit 99.1 完整 HTML 内容，保存到 `raw/TICKER/YYYYQX/originals/sec_exhibit_99_1.htm`
4. 注意：WebFetch 直接访问 sec.gov 可能返回 403，需要用浏览器工具

### Earnings Call Transcript

按以下优先级依次尝试：

| 优先级 | 来源 | 工具 | 说明 |
|---|---|---|---|
| 1 | 公司 IR 官方文字稿 | WebFetch / 浏览器 | 少数公司会发布官方 transcript |
| 2 | The Motley Fool | WebFetch | 免费，无需登录，覆盖主流美股。URL 规律：`fool.com/earnings/call-transcripts/YYYY/MM/DD/[ticker]-[period]-earnings-transcript/` |
| 3 | Seeking Alpha | 浏览器工具（需用户已登录） | 完整 transcript，需 subscription |
| 4 | 用户手动提供 | 用户粘贴文本 | 无法自动获取时的 fallback |

Motley Fool 是首选自动化来源：搜索 `"[TICKER] Q[X] [YEAR] earnings transcript site:fool.com"` 即可找到链接。

### 官方新闻稿 / IR 页面

用 WebFetch 或 WebSearch 找到公司 IR 页面（通常是 `ir.[company].com`），获取财报发布新闻稿和 webcast 链接，作为 `NEWSROOM` 和 `IR_WEBCAST` source 的锚点。

### 市场数据

- 财报前状态 / 盘前盘后：优先用浏览器工具读取富途（Futu）桌面端
- 历史 OHLCV：Yahoo Finance（WebFetch 可访问）作为备选
- 盘后数据：富途用户手动确认，或用户直接提供

### 获取失败的处理

- 如果 transcript 所有自动来源都失败，在 search_log.md 中记录尝试过的来源和失败原因，然后请用户提供
- 不要用不完整的 transcript 继续处理；extracts 中电话会相关内容必须基于完整文本

## 11. Consensus / Street 预期处理

如果能获取分析师共识预期（LSEG / FactSet / 彭博 / 公司 guidance 隐含），在 extracts 中加入 `Consensus vs. Actual` 表。标注来源，降级处理不确定数据。如无可靠共识数据，留空并注明原因，不推断。

## 12. 新 ticker 启动检查清单

处理新 ticker 第一个季度前，确认：

- [ ] WebSearch 找到 SEC 8-K filing URL（`site:sec.gov [TICKER] 8-K`）
- [ ] 浏览器工具访问 SEC EDGAR，确认 Exhibit 99.1 可读取
- [ ] WebSearch 找到 Motley Fool transcript URL，确认可访问
- [ ] WebFetch 或浏览器访问公司 IR 页面，确认 webcast 链接
- [ ] 市场数据：确认富途桌面端当前可读取
- [ ] events/TICKER/index.md：如果是首次归档该 ticker，先创建此文件

全部确认后才开始填写 acquisition log。
