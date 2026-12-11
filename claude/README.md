# 🤖 Gemini for trading

How to use Gemini (chat) and Gemini CLI / Antigravity (agentic coding) as your **tutor**, **research assistant**, **quant developer** and **skeptical risk manager**, safely.

| Page | What's inside |
|---|---|
| [🚀 Getting started](getting-started.md) | Gemini vs Gemini CLI / Antigravity, setup, first session, project setup |
| [💬 100 copy-paste prompts](prompts.md) | Learning, research, coding, backtesting, risk, journaling, ready to copy |
| [🔁 Research workflows](workflows.md) | Idea → spec → backtest → walk-forward → skeptic → paper → live |
| [🧩 MCP servers, skills & agents](mcp-skills-agents.md) | The best data, broker and research tools, curated from [quants.md](https://quants.md) |
| [🛡️ Guardrails](guardrails.md) | Keep Gemini on paper until *you* say otherwise |
| [📄 GEMINI.md template](templates/CLAUDE.md) | Drop-in project instructions for a trading research repo |

## What Gemini is great at (and what it isn't)

| ✅ Great at | ⚠️ Be careful | ❌ Don't |
|---|---|---|
| Explaining concepts at your level, quizzing you | Numbers it states from memory: verify with code or data | Let it place live orders without guardrails |
| Turning papers and ideas into precise rules | Market “predictions”: it has no crystal ball | Treat its backtest as truth without review |
| Writing, debugging and reviewing backtest code | Recent events: use web search or data tools | Paste API secrets into chat |
| Playing hostile reviewer on your results | Over-confident strategy claims, so ask it to argue the other side | Skip paper trading because the code “looks right” |
| Building dashboards, journals, reports | | |

## This repo is Gemini-ready

- **Every page** includes ready-to-use prompts you can paste into Gemini.
- **Open this repo in Gemini / Antigravity** and you get custom slash commands (defined in `.agent/workflows/`):

| Command | What it does |
|---|---|
| `/learn` | Personal tutor: assesses your level and walks the learning map with you |
| `/explain <strategy>` | Explains any strategy page simply, with a numeric example and a quiz |
| `/backtest <idea>` | Turns an idea into a spec and an honest backtest using `code/qtlib.py` |
| `/quiz <topic>` | Interview-style quiz on any topic, one question at a time |
| `/critique <file>` | Hostile quant review of a backtest or strategy |

> **Starter prompt for Gemini:** Read `GEMINI.md` and `claude/README.md`, then run `/learn` with me. Start by asking my current level in maths, coding and markets, one question at a time.

## Go further

- **[The Claude Quant Playbook](https://hft.md/claude-quant/)**: the ebook: 118 pages, a tested Python project, 150 prompts, 3 Claude Skills and a trade journal
- **[1,569 AI trading prompts](https://hft.md/prompts/)** collected on hft.md, with licence and money-risk tags
- **[quants.md](https://quants.md)**: every Claude Code component for traders, tagged read-only / paper-first / can-trade-live

> [!TIP]
> **Enjoying this?** I post a new free quant / Claude trading resource almost every day on 𝕏.  
> [![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) · maths in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Gemini for trading](../claude/README.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-claude-trading?style=flat-square&label=Star&logo=github)](https://github.com/RitOnchain/awesome-claude-trading)

<sub>Made by <a href="https://x.com/RitOnchain">@RitOnchain</a> · learn the maths at <a href="https://hft.md">hft.md</a> · Claude Code trading tools at <a href="https://quants.md">quants.md</a> · educational only, not financial advice</sub>

<sub>🌐 English · [简体中文](../zh-CN/claude/README.md) · [日本語](../ja/claude/README.md)</sub>

</div>
