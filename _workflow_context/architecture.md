# Earnings Wiki Architecture

## 设计目标

用分层 pipeline 把"找到什么"、"说了什么"、"意味着什么"、"现在能说到哪里"严格分开，防止判断漂移和信号跳跃。财报是信息，不是交易信号。

## 目录结构

```
er-wiki/
│
├── _workflow_context/              # 规则与模板，不存数据
│   ├── AGENT_RULES.md              # agent 行为规则（必读）
│   ├── architecture.md             # 本文件
│   ├── behavior_finance_rules.md   # 行为金融 guardrail 规则
│   └── templates/                  # 各层文件模板
│       ├── acquisition_log.md
│       ├── source_profile.md
│       ├── extracts.md
│       ├── analysis.md
│       ├── behavior_finance_review.md
│       ├── earnings_event.md
│       ├── validation.md
│       └── column.md
│
├── acquisition/TICKER/YYYYQX/      # 来源搜索审计轨迹
│   └── search_log.md
│
├── raw/TICKER/YYYYQX/              # 原始材料存档
│   ├── source_profile.md           # 来源登记与接受 / 拒绝记录
│   ├── originals/                  # 原始文件（html, md, txt, pdf）
│   └── derived/                    # 派生副本（格式转换后的可读版本）
│
├── extracts/TICKER/YYYYQX/         # 从 raw 抽取的事实，不做判断
│   └── extracts.md
│
├── analysis/TICKER/YYYYQX/         # 对 extracts 的解读与判断
│   └── analysis.md
│
├── reviews/TICKER/YYYYQX/          # Behavior Finance guardrail
│   └── behavior_finance_review.md
│
├── events/TICKER/                  # ticker 级别入口
│   ├── index.md                    # 跨季度历史汇总（手动维护）
│   └── YYYYQX/
│       └── event.md                # 当季事件主文件（wiki 长期记忆）
│
├── validation/TICKER/YYYYQX/       # 财报后验证
│   └── validation.md
│
└── columns/TICKER/YYYYQX/          # 对外发布层（知识星球等）
    └── column.md
```

## 数据流向

每一层只能向上引用，不能向下写入：

```
column
  ↑ event
      ↑ behavior_finance_review
          ↑ analysis
              ↑ extracts
                  ↑ raw
                      ↑ acquisition
```

**raw** 不做判断 → **extracts** 不做投资判断 → **analysis** 不引入 extracts 之外的信息 → **behavior_review** 不生成交易信号 → **event** 不超越 behavior_review 的 thesis_state → **validation** 不重写新分析 → **column** 不反向升级证据等级

## 为什么用 stage-first 而不是 ticker-first

当前结构：`stage/TICKER/YYYYQX/`（如 `extracts/ROKU/2026Q1/`）

备选结构：`TICKER/YYYYQX/stage/`（如 `ROKU/2026Q1/extracts/`）

选择 stage-first 的原因：
- pipeline 逻辑直接映射到顶层目录，职责清晰
- 加新 ticker 只是在每个 stage 下加子目录，零结构改动
- Obsidian 全文搜索解决跨文件夹导航问题
- `events/TICKER/index.md` 作为 ticker 级别的统一入口，补充单 ticker 集中视角

## events/TICKER/index.md 的作用

这是每个 ticker 唯一需要跨季度手动维护的文件。它记录：
- 每季度的 thesis_state 和一句话判断
- 关键验证节点是否兑现（confirmed / weakened / invalidated）
- 跨季度关键指标对比表
- 持续需要追踪的管理层承诺

## 添加新 ticker

1. 在每个 stage 文件夹下创建 `TICKER/YYYYQX/` 子目录
2. 从 `_workflow_context/templates/` 复制对应模板
3. 创建 `events/TICKER/index.md`
4. 先读 `AGENT_RULES.md`，再开始填写 acquisition log

## 添加同一 ticker 的新季度

1. 在每个 stage 文件夹下创建新的 `TICKER/YYYYQX/` 子目录
2. 复制模板
3. 更新 `events/TICKER/index.md`，新增一行

## 文件命名规范

- 所有文件夹名称使用大写 TICKER（如 `ROKU`、`RDDT`）
- 季度格式：`YYYYQX`（如 `2026Q1`、`2025Q4`）
- 文件名统一小写加下划线（如 `source_profile.md`、`search_log.md`）
