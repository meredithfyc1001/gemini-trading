<sub>[Gemini for trading](README.md)</sub>

# 💬 100 copy-paste prompts for trading with Gemini

Copy any prompt below and paste it into Gemini (or use it directly in your Gemini / Antigravity workspace). Prompts that say *“I'll paste…”* wait for your input. Want 1,500+ more? hft.md collects **[every AI trading prompt and skill on GitHub](https://hft.md/prompts/)**, and **[The Claude Quant Playbook](https://hft.md/claude-quant/)** has 150 tested ones.

> [!TIP]
> Add context for better answers: your market, account size, coding level and time horizon.

**Jump to:** [🎓 Learning & understanding](#-learning--understanding) · [🔬 Strategy research](#-strategy-research) · [💻 Coding with Python](#-coding-with-python) · [🧪 Backtesting & validation](#-backtesting--validation) · [🛡️ Risk & sizing](#-risk--sizing) · [📡 Data](#-data) · [🪙 Crypto & on-chain](#-crypto--on-chain) · [📓 Journaling & psychology](#-journaling--psychology) · [🎯 Interview prep](#-interview-prep)

## 🎓 Learning & understanding

| # | Prompt |
|---|---|
| 1 | Explain the Sharpe ratio to me like I'm 15, with one numeric example, then quiz me with 3 questions one at a time. |
| 2 | What is the difference between alpha and beta? Use an example of a fund that beat the market only because it used leverage. |
| 3 | Explain why volatility scales with the square root of time, with a coin-flip simulation in Python I can run. |
| 4 | Teach me the difference between momentum and mean reversion, and give one strategy of each with the economic reason it might work. |
| 5 | Explain the efficient market hypothesis and the 3 strongest arguments against it, then the strongest rebuttal to each. |
| 6 | What is a factor model? Explain CAPM, Fama-French 3-factor and 5-factor models in plain English with a table. |
| 7 | Explain futures contango and backwardation with a crude oil example and what it means for someone holding an oil ETF. |
| 8 | What is a perpetual swap and how does the funding rate work? Give a numeric example over 3 days. |
| 9 | Explain implied volatility vs realised volatility and why option sellers usually make money, until they don't. |
| 10 | Teach me what market makers do, how they make money, and what adverse selection is, using a lemonade-stand analogy. |
| 11 | Explain survivorship bias with 3 real examples from finance and how it inflates backtest results. |
| 12 | What does 'risk premium' mean? List 8 risk premia in markets and who pays each one. |
| 13 | Make me a 1-page cheat sheet of the 20 most important quant trading formulas with one-line explanations. |
| 14 | Explain the bias-variance trade-off with a trading example of an overfit strategy. |
| 15 | I don't understand log returns. Explain why quants use them, when not to, and show the maths with numbers. |

## 🔬 Strategy research

| # | Prompt |
|---|---|
| 16 | Give me 10 well-documented systematic trading strategies, each with the original academic paper, the economic rationale, and the main way it fails. |
| 17 | I'll paste a trading idea from social media. Turn it into precise, testable rules and list every assumption I'd need to make. Wait for me to paste. |
| 18 | Summarise this quant paper: exact rules, data, sample, reported Sharpe and t-stats, and whether it smells like data mining. Wait for me to paste the paper. |
| 19 | Who is on the other side of a trend-following trade, and why are they willing to lose money to me? |
| 20 | Compare value, momentum, carry and low-volatility: historical behaviour in crashes, correlation with each other, and how to combine them. |
| 21 | List 5 strategies that work better for a small retail account than for a large fund, and explain why capacity matters. |
| 22 | Design 3 strategy ideas for Indian equities (NSE) using only free daily data, with exact rules. |
| 23 | What are the best-documented calendar anomalies, and which ones have survived after publication? |
| 24 | Explain how CTAs (managed futures funds) build trend-following portfolios: signals, sizing, rebalancing, asset universe. |
| 25 | Generate 10 hypotheses for why a momentum strategy might stop working, and how I'd detect each one early. |
| 26 | Give me a research plan to test whether a sentiment signal from news headlines predicts next-day returns, avoiding look-ahead bias. |
| 27 | Explain pairs trading vs cointegration-based statistical arbitrage vs PCA stat-arb, and when to use each. |
| 28 | What is the volatility risk premium, how have people harvested it, and what happened in February 2018? |
| 29 | Give me 5 prediction-market strategy ideas and the specific biases each one exploits. |
| 30 | Argue against my strategy as hard as you can. I'll paste it. Then tell me what evidence would change your mind. |

## 💻 Coding with Python

| # | Prompt |
|---|---|
| 31 | Write a clean Python function that downloads adjusted daily prices with yfinance for a list of tickers and caches them to parquet. |
| 32 | Write a vectorised pandas backtester that takes a DataFrame of target weights and prices, executes next bar, charges costs on turnover, and returns daily P&L. |
| 33 | Write Python that computes CAGR, volatility, Sharpe, Sortino, max drawdown, Calmar and time under water from a daily return series. |
| 34 | Write a function that rebalances weights monthly and holds them between rebalances, with tests. |
| 35 | Write Python to compute rolling betas of 20 stocks against SPY and plot how they changed during 2020. |
| 36 | Write a cross-sectional ranking function that returns long-short weights for the top and bottom quintile, dollar neutral. |
| 37 | Convert this TradingView Pine Script strategy to Python with pandas, making sure there's no repainting. I'll paste it. |
| 38 | Write pytest unit tests for a backtest engine that verify: no look-ahead, costs are charged, and weights are lagged by one bar. |
| 39 | Write a Python script that computes the hedge ratio, spread z-score and half-life for a pair of tickers, and plots them. |
| 40 | Write a function to compute EWMA and GARCH(1,1) volatility forecasts and compare them on SPY. |
| 41 | Build a simple Streamlit dashboard showing a strategy's equity curve, drawdown, monthly returns heatmap and rolling Sharpe. |
| 42 | Write async Python using ccxt to fetch funding rates for BTC and ETH perps across 3 exchanges and print annualised rates. |
| 43 | Refactor my backtest script for readability and speed without changing its results; show a before/after timing. I'll paste it. |
| 44 | Write a walk-forward optimisation loop that picks parameters on the train window only and stitches the out-of-sample results. |
| 45 | Explain this trading code line by line and point out any bugs or look-ahead. I'll paste it. |

## 🧪 Backtesting & validation

| # | Prompt |
|---|---|
| 46 | Review my backtest like a hostile PM. Verdict: pass, fix or reject, with reasons. I'll paste code and results. |
| 47 | Give me 12 ways a backtest lies and a concrete Python check for each. |
| 48 | How many years of data do I need to trust a strategy with a Sharpe of 0.7? Show the maths. |
| 49 | My strategy looks great in-sample and terrible out-of-sample. Walk me through a diagnosis step by step. |
| 50 | Explain the deflated Sharpe ratio and the probability of backtest overfitting in plain English, with an example. |
| 51 | Design a robustness test suite for my strategy: parameter sensitivity, sub-periods, cost stress, random-data test, bootstrap. |
| 52 | Write a Monte Carlo bootstrap of my strategy's daily returns to estimate a distribution of max drawdowns. |
| 53 | How should I model transaction costs for US large caps, small caps, FX majors and BTC perps? Give realistic ranges. |
| 54 | Explain purged and embargoed cross-validation and why normal K-fold leaks on time series. |
| 55 | My strategy has a Sharpe of 3 on daily data. List the most likely bugs that would explain it. |
| 56 | How do I build a point-in-time universe of S&P 500 members to avoid survivorship bias, using free data where possible? |
| 57 | Compare my strategy with a benchmark properly: regression on market and factors, alpha t-stat, information ratio. I'll paste returns. |
| 58 | What's the difference between a backtest, a walk-forward test, paper trading and live trading? What does each prove? |
| 59 | Write a checklist I must complete before I believe any backtest result. |
| 60 | Estimate the capacity of my strategy: how much money can it trade before market impact kills the edge? I'll describe it. |

## 🛡️ Risk & sizing

| # | Prompt |
|---|---|
| 61 | Compare fixed-fractional, volatility-target and half-Kelly sizing for my strategy with a worked example for a $10k account. |
| 62 | Simulate the Kelly criterion vs half and quarter Kelly and show drawdown probabilities. |
| 63 | Write my personal risk policy: max loss per trade, day, week, max leverage, kill switch, review schedule. |
| 64 | Stress-test my portfolio against 1987, 2008, Feb 2018 and March 2020. I'll paste positions. |
| 65 | Explain VaR vs expected shortfall and why VaR underestimates risk with fat tails. |
| 66 | How do correlations change in crashes, and how should that change my diversification assumptions? |
| 67 | Design a volatility-targeting overlay for my portfolio with a leverage cap and explain its failure modes. |
| 68 | What is risk of ruin? Calculate it for a strategy with 45% win rate and 1.5R average win at 1%, 2% and 5% risk per trade. |
| 69 | Help me pre-commit to exit criteria for my strategy: when do I stop trading it? |
| 70 | Explain how LTCM blew up and the 5 risk lessons every systematic trader should take from it. |

## 📡 Data

| # | Prompt |
|---|---|
| 71 | List the best free data sources for US stocks, Indian stocks, crypto, FX, futures and macro, with their limitations. |
| 72 | How do I handle stock splits, dividends and ticker changes in my price data? |
| 73 | Write Python to detect bad ticks, gaps and stale prices in a daily price dataset and report them. |
| 74 | Explain point-in-time fundamentals and why using today's financial statements in a backtest is look-ahead bias. |
| 75 | How do I build continuous futures prices from individual contracts? Explain back-adjusted vs ratio-adjusted. |
| 76 | Write Python to pull FRED macro series (CPI, unemployment, 10y yield) and align them with monthly stock returns without look-ahead. |
| 77 | What alternative data do quant funds use, and what can a retail trader realistically access for free? |
| 78 | How do I store years of minute-level data efficiently? Compare CSV, parquet, DuckDB and ArcticDB. |
| 79 | Write Python to download SEC 13F filings for a fund and show its top holdings changes quarter over quarter. |
| 80 | How should I align assets that trade in different time zones (US, Europe, Asia, crypto) in one backtest? |

## 🪙 Crypto & on-chain

| # | Prompt |
|---|---|
| 81 | Explain the cash-and-carry basis trade in crypto, its returns, and the counterparty risks, with FTX as an example. |
| 82 | Explain how a constant-product AMM (x*y=k) prices trades, and calculate impermanent loss for a 2x price move. |
| 83 | What is MEV? Explain front-running, sandwich attacks and arbitrage bots in plain English, and how traders protect themselves. |
| 84 | Design a crypto trend-following strategy for BTC and ETH with volatility sizing, and list the crypto-specific pitfalls. |
| 85 | Which on-chain metrics have any evidence of predicting returns, and which are mostly hype? |
| 86 | Explain how Hyperliquid perps work, including funding, liquidation and the order book, for someone used to centralised exchanges. |
| 87 | How do I backtest a funding-rate strategy honestly, including fees, borrow, and exchange risk? |
| 88 | Explain stablecoin depegs (UST, USDC March 2023), what caused them and how a trader should manage stablecoin risk. |
| 89 | How do prediction markets like Polymarket and Kalshi work, and how do I estimate whether a market is mispriced? |
| 90 | Write Python with ccxt to compute the annualised basis between BTC spot and quarterly futures on one exchange. |

## 📓 Journaling & psychology

| # | Prompt |
|---|---|
| 91 | Create a trade journal template and a weekly review routine for a systematic trader. |
| 92 | I broke my strategy's rules today after a loss. Help me analyse why, without judgement, and build a rule to prevent it. |
| 93 | What are the most common behavioural mistakes systematic traders make when a strategy is in drawdown? |
| 94 | Write a pre-market and post-market checklist for running a systematic strategy. |
| 95 | Help me write a 'strategy constitution': the rules I promise to follow and when I'm allowed to change them. |

## 🎯 Interview prep

| # | Prompt |
|---|---|
| 96 | Give me a mock quant trading interview: 5 probability questions, one at a time, with follow-ups like a real interviewer. |
| 97 | Run a market-making game with me like the Jane Street or SIG interviews: you set a fair value, I make markets. |
| 98 | Give me 10 mental maths drills of the kind used in trading interviews, timed, and score me. |
| 99 | Ask me 5 expected-value betting questions with increasing difficulty and coach me on my reasoning. |
| 100 | Explain how to answer 'How would you estimate the number of piano tuners in London?' in a quant interview, then give me a new Fermi problem. |

> [!TIP]
> **Enjoying this?** I post a new free quant / Claude trading resource almost every day on 𝕏.  
> [![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) · maths in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Gemini for trading](../claude/README.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-claude-trading?style=flat-square&label=Star&logo=github)](https://github.com/RitOnchain/awesome-claude-trading)

<sub>Made by <a href="https://x.com/RitOnchain">@RitOnchain</a> · learn the maths at <a href="https://hft.md">hft.md</a> · Claude Code trading tools at <a href="https://quants.md">quants.md</a> · educational only, not financial advice</sub>

<sub>🌐 English · [简体中文](../zh-CN/claude/prompts.md) · [日本語](../ja/claude/prompts.md)</sub>

</div>
