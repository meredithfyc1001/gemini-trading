<sub>[Gemini for trading](README.md)</sub>

# 🔁 Research workflows with Gemini

A repeatable pipeline from a loose idea to a strategy you're allowed to paper-trade. Each step has a copy-paste Gemini prompt and, where available, the matching agent component on [quants.md](https://quants.md).

```mermaid
flowchart LR
    A[1 · Idea → spec] --> B[3 · Backtest]
    P[2 · Paper → rules] --> B
    B --> C[4 · Walk-forward]
    C --> D[5 · Skeptic review]
    D -->|fix| B
    D -->|pass| E[6 · Paper trading]
    E --> F[7 · Review & journal]
    F -->|meets criteria| G[Small & live]
```

---

## 1. Idea → spec

Turn “buy stuff that's going up” into exact, testable rules: universe, signal, entry, exit, sizing, rebalance, costs, and what would prove it wrong.

> **Gemini prompt:** Help me turn a trading idea into a one-page strategy spec. Ask me one question at a time about: universe, signal (exact formula), entry, exit, position sizing, rebalance frequency, costs, data source, benchmark, and what result would make me reject the idea. When done, output the full spec in markdown.

🧰 [/strategy-spec](https://quants.md/commands/strategy-spec/) on quants.md does this inside Gemini.

## 2. Paper → rules

Read a research paper (or a viral thread) and extract exact rules, labelled assumptions and a replication plan.

> **Gemini prompt:** I'll paste a quant research paper (or its abstract and method section). Extract: the exact trading rules, the data and universe used, the sample period, reported performance (Sharpe, returns, t-stats), every assumption I'd have to make to replicate it, the economic story for why it works, and a replication plan with an out-of-sample test. Flag anything that smells like data mining. Wait for me to paste.

🧰 [strategy-from-paper skill](https://quants.md/skills/strategy-from-paper/) · [x2strategy](https://quants.md/skills/x2strategy/) on quants.md

## 3. Backtest

Implement the spec with honest defaults: next-bar execution, costs, hold-out.

> **Gemini prompt:** Read `backtesting/checklist.md` and `code/qtlib.py`. Ask me for my strategy spec (or use `my-strategy-spec.md` if it exists). Implement the strategy as a new script in `code/strategies/` using `qtlib`, run it with `--synthetic` first and then with real data, and show me the results table.

🧰 [/backtest](https://quants.md/commands/backtest/) · [honest-backtest skill](https://quants.md/skills/honest-backtest/) · [lookahead-bias-check hook](https://quants.md/hooks/lookahead-bias-check/)

## 4. Walk-forward

Pick parameters using only past data, step forward, repeat, and stitch the out-of-sample pieces into one curve.

> **Gemini prompt:** Write a walk-forward optimisation in Python for a moving-average crossover strategy: train window 3 years, test window 1 year, rolling forward; at each step choose the fast/slow lengths that maximised Sharpe in the train window, then apply them to the next test window only. Stitch all test windows into one equity curve and compare it with the in-sample optimised curve. Explain the gap.

🧰 [/walkforward](https://quants.md/commands/walkforward/) on quants.md

## 5. Skeptic review

A separate, hostile reviewer, ideally a fresh Gemini session that didn't write the code.

> **Gemini prompt:** You are a skeptical PM at a quant fund. I will paste a strategy spec, code and results. Hunt for look-ahead, survivorship, missing costs, impossible fills, overfitting, regime dependence and hidden beta. Output: verdict (pass / fix / reject), the top 5 issues ranked by severity, and the exact tests to run. Do not be polite. Wait for me to paste.

🧰 [backtest-skeptic agent](https://quants.md/agents/backtest-skeptic/) on quants.md

## 6. Paper trading

Wire the strategy to a paper account with idempotent orders, a daily-loss kill switch and logs.

> **Gemini prompt:** Design a paper-trading setup for my daily-rebalanced strategy using a broker's paper account API (e.g. Alpaca). Include: a daily scheduler, computing target weights, diffing against current positions, idempotent order submission, a daily-loss kill switch, logging every order and fill to a CSV, and an end-of-day report. Give me the Python skeleton with clear TODOs and explain the failure modes.

🧰 [paper-trading-runbook skill](https://quants.md/skills/paper-trading-runbook/) · [Alpaca tools](https://quants.md/brokers/alpaca/) · [Safe-start stack](https://quants.md/collections/#safe-start) · read [guardrails](guardrails.md) first

## 7. Review & journal

Compare live/paper fills with the backtest, track slippage and mistakes, and write one lesson a day.

> **Gemini prompt:** Create a trade-journal template (CSV columns + a markdown daily review) for a systematic trader: planned vs actual entry, slippage in bps, R-multiple, rule followed yes/no, mistake category, emotion, and one lesson. Then write the Python that summarises win rate, expectancy, average slippage and my 3 most costly mistakes from that CSV.

🧰 [/trade-journal](https://quants.md/commands/trade-journal/) · [post-trade-reviewer agent](https://quants.md/agents/post-trade-reviewer/) on quants.md

---

## Graduation rule (write yours before you start)

> I go live only after **≥ 30 paper trades** (or 2 months), with paper Sharpe within half of the backtest, average slippage below my cost assumption, zero rule-breaks in the last 2 weeks, and with size small enough that a full kill-switch loss is less than 2% of my net worth.

> [!TIP]
> **Enjoying this?** I post a new free quant / Claude trading resource almost every day on 𝕏.  
> [![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) · maths in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Gemini for trading](../claude/README.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-claude-trading?style=flat-square&label=Star&logo=github)](https://github.com/RitOnchain/awesome-claude-trading)

<sub>Made by <a href="https://x.com/RitOnchain">@RitOnchain</a> · learn the maths at <a href="https://hft.md">hft.md</a> · Claude Code trading tools at <a href="https://quants.md">quants.md</a> · educational only, not financial advice</sub>

<sub>🌐 English · [简体中文](../zh-CN/claude/workflows.md) · [日本語](../ja/claude/workflows.md)</sub>

</div>
