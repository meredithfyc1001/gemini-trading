<sub>🌐 [English](../../claude/workflows.md) · **简体中文** · [日本語](../../ja/claude/workflows.md)</sub>

> [!NOTE]
> 本页由英文原文翻译而来。如有出入，以[英文原文](../../claude/workflows.md)为准。

<sub>[用 Gemini 做交易](README.md)</sub>

# 🔁 用 Gemini 做研究的工作流

一条可重复的流水线：把一个模糊的想法变成你被允许进行模拟交易的策略。每一步都有一条可直接复制给 Gemini 的中文提示词，以及（如果有的话）[quants.md](https://quants.md) 上对应的智能体组件。

```mermaid
flowchart LR
    A[1 · 想法 → 规格] --> B[3 · 回测]
    P[2 · 论文 → 规则] --> B
    B --> C[4 · 滚动前推]
    C --> D[5 · 审核]
    D -->|修改| B
    D -->|通过| E[6 · 模拟交易]
    E --> F[7 · 复盘与日志]
    F -->|达到标准| G[小资金实盘]
```

---

## 1. 想法 → 规格

把「买正在涨的东西」变成精确、可检验的规则：选股范围、信号、入场、出场、仓位、调仓、成本，以及什么能证明它是错的。

> **Gemini 提示词：** 帮我把一个交易想法变成一页策略规格。一次问我一个问题，依次关于：选股范围、信号（精确公式）、入场、出场、仓位、调仓频率、成本、数据来源、基准，以及什么结果会让我否定这个想法。完成后用 markdown 输出完整规格。请用简体中文回答。

🧰 quants.md 上的 [/strategy-spec](https://quants.md/commands/strategy-spec/) 可在 Gemini 中完成这一步。

## 2. 论文 → 规则

阅读一篇研究论文（或一条爆火的帖子），提取精确规则、标注出的假设和复现计划。

> **Gemini 提示词：** 我会粘贴一篇量化研究论文（或它的摘要和方法部分）。请提取：精确的交易规则、使用的数据和选股范围、样本期、报告的表现（夏普、收益、t 统计量）、复现它需要我做的每一个假设、它为什么有效的经济逻辑，以及一个带样本外检验的复现计划。标记出任何有数据挖掘嫌疑的地方。等我粘贴。请用简体中文回答。

🧰 quants.md 上的 [strategy-from-paper skill](https://quants.md/skills/strategy-from-paper/) · [x2strategy](https://quants.md/skills/x2strategy/)

## 3. 回测

用诚实的默认设置实现规格：下一根K线成交、计入成本、样本外检验。

> **Gemini 提示词：** 阅读 `zh-CN/backtesting/checklist.md` 和 `code/qtlib.py`。向我索要策略规格（如果存在 `my-strategy-spec.md` 就直接使用）。用 `qtlib` 在 `code/strategies/` 中把策略实现为一个新脚本，先用 `--synthetic` 运行，再用真实数据运行，并给我看结果表。请用简体中文回答。

🧰 [/backtest](https://quants.md/commands/backtest/) · [honest-backtest skill](https://quants.md/skills/honest-backtest/) · [lookahead-bias-check hook](https://quants.md/hooks/lookahead-bias-check/)

## 4. 滚动前推

只用过去的数据选择参数，向前推进，重复，然后把各段样本外结果拼成一条曲线。

> **Gemini 提示词：** 用 Python 为均线交叉策略写一个滚动前推优化：训练窗口 3 年，测试窗口 1 年，滚动向前；每一步在训练窗口中选出夏普最高的快/慢均线长度，然后只应用于下一个测试窗口。把所有测试窗口拼成一条资金曲线，并与样本内优化的曲线比较。解释两者的差距。请用简体中文回答。

🧰 quants.md 上的 [/walkforward](https://quants.md/commands/walkforward/)

## 5. 审核

一位独立、挑剔的审核员，最好是一个没写过这段代码的全新 Gemini 会话。

> **Gemini 提示词：** 你是量化基金里一位持怀疑态度的投资组合经理。我会粘贴策略规格、代码和结果。找出未来函数、幸存者偏差、缺失成本、不可能的成交、过拟合、对市场体制的依赖和隐藏的贝塔。输出：结论（通过 / 修改 / 否决）、按严重程度排序的前 5 个问题，以及要运行的具体检验。不要客气。等我粘贴。请用简体中文回答。

🧰 quants.md 上的 [backtest-skeptic agent](https://quants.md/agents/backtest-skeptic/)

## 6. 模拟交易

把策略接入模拟账户，使用幂等订单、每日亏损熔断和日志。

> **Gemini 提示词：** 为我每日调仓的策略设计一个使用券商模拟账户 API（例如 Alpaca）的模拟交易方案。包括：每日调度器、计算目标权重、与当前持仓做差、幂等的下单、每日亏损熔断、把每笔订单和成交记录到 CSV，以及收盘报告。给我带清晰 TODO 的 Python 骨架，并解释可能的失败方式。请用简体中文回答。

🧰 [paper-trading-runbook skill](https://quants.md/skills/paper-trading-runbook/) · [Alpaca 工具](https://quants.md/brokers/alpaca/) · [Safe-start 组合](https://quants.md/collections/#safe-start) · 请先阅读[安全护栏](guardrails.md)

## 7. 复盘与日志

把实盘/模拟成交与回测比较，跟踪滑点和错误，每天写下一条教训。

> **Gemini 提示词：** 为系统化交易者创建一个交易日志模板（CSV 列 + markdown 每日复盘）：计划入场 vs 实际入场、以基点计的滑点、R 倍数、是否遵守规则、错误类别、情绪和一条教训。然后写一段 Python，从这个 CSV 汇总胜率、期望值、平均滑点和我代价最高的 3 个错误。请用简体中文回答。

🧰 quants.md 上的 [/trade-journal](https://quants.md/commands/trade-journal/) · [post-trade-reviewer agent](https://quants.md/agents/post-trade-reviewer/)

---

## 毕业规则（开始之前写下你自己的）

> 只有在**至少 30 笔模拟交易**（或 2 个月）之后，模拟夏普不低于回测的一半，平均滑点低于我的成本假设，最近 2 周没有违反规则，并且仓位小到即使熔断全亏也不到我净资产的 2%，我才进入实盘。

> [!TIP]
> **喜欢吗？** 我几乎每天都在 𝕏 上分享新的免费量化 / Claude 交易资源。  
> [![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) · 3D 数学讲解见 **[hft.md](https://hft.md)** · Claude Code 工具见 **[quants.md](https://quants.md)**

---

<div align="center">

**[🗺️ 学习路线](../learning-map/README.md)** · **[🏠 首页](../../README.zh-CN.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 Gemini 做交易](README.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-claude-trading?style=flat-square&label=Star&logo=github)](https://github.com/RitOnchain/awesome-claude-trading)

<sub>🌐 [English](../../claude/workflows.md) · **简体中文** · [日本語](../../ja/claude/workflows.md)</sub>

<sub>作者 <a href="https://x.com/RitOnchain">@RitOnchain</a> · 数学讲解见 <a href="https://hft.md">hft.md</a> · Claude Code 交易工具见 <a href="https://quants.md">quants.md</a> · 仅供学习，不构成投资建议</sub>

</div>
