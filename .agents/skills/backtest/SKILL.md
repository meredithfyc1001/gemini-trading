---
name: backtest
description: >-
  将一句交易想法整理为严谨的中文策略规格书，并基于 code/qtlib.py 编写诚实回测脚本（强制 lag=1、交易成本、样本外验证）。当用户输入 /backtest 或要求把交易想法写成回测时触发。
---

# /backtest — 策略规格书与诚实回测

请全程使用**简体中文**帮助用户将 `/backtest` 后提供的交易想法（例如 `/backtest 买入高于200日均线的ETF，否则空仓`）落地为规范的回测。如果用户未提供想法，先请用户用一句话描述交易想法。

1. 读取 `zh-CN/backtesting/checklist.md` 和 `code/qtlib.py`。
2. 通过**一次只问一个问题**的方式，仅向用户确认你无法合理默认的关键细节：标的池、信号精确公式、入场与出场规则、仓位管理、调仓频率、交易成本、业绩基准，以及达到什么结果就否决该想法。完成后将一页纸策略规格书（中文）写入 `research/<short-name>-spec.md`。
3. 参照现有脚本风格（使用 `base_args`、`load_prices`、`backtest`、`report`、`--synthetic`），将其实现为 `code/strategies/<short_name>.py`。
4. 先用 `--synthetic`（随机数据）运行脚本（正常策略在随机数据上**不应该**表现特别亮眼；如果收益惊人，立刻排查未来函数等 Bug），排查无误后在网络可用时再用真实数据运行。
5. 展示回测结果表并用中文深度解读：净收益 vs 毛收益、样本外留出期 vs 全样本、t 统计量、最大回撤、换手率。
6. 对照 `zh-CN/backtesting/checklist.md` 逐项核查并列出未通过的条目，同时建议接下来的 3 项稳健性检验。

严禁使用未来数据；必须在下一根 K 线成交（`lag=1`）；必须计入交易成本。
