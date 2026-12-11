<sub>[Gemini for trading](README.md)</sub>

# 🚀 Getting started with Gemini for trading

## Gemini vs Gemini CLI / Antigravity

| | **Gemini** (gemini.google.com, mobile) | **Gemini CLI / Antigravity** (terminal, IDE, desktop) |
|---|---|---|
| Best for | Learning, explaining, planning, quick analysis | Building and running code in a project |
| Reads your files | Uploads you attach | Your whole repo |
| Runs code | In its sandbox for analysis | On your machine / cloud environment, with your permission |
| Connects to tools | Extensions | MCP servers, skills, hooks, subagents, slash commands |
| In this repo | Copy-paste prompts | `.agent/workflows/` commands: `/learn` `/explain` `/backtest` `/quiz` `/critique` |

## Step 1: Learn with Gemini (2 minutes)

Copy any prompt in this repo into Gemini, edit it to your situation, and send:

> **Starter prompt for Gemini:** You are my quant trading tutor. Before teaching anything, ask me 3 questions one at a time about my background. Then explain what systematic trading is using an example from the market I care most about, and end with a 5-question quiz.

## Step 2: Set up Gemini CLI / Antigravity

Install Gemini CLI or open this repository in Antigravity following the official Google documentation (installation, requirements and authentication change over time, so always check the official guide).

## Step 3: Open this repo

```bash
git clone https://github.com/RitOnchain/awesome-claude-trading
cd awesome-claude-trading
pip install -r code/requirements.txt
gemini
```

Then type `/learn`. Gemini reads [GEMINI.md](../GEMINI.md), which tells it to act as your tutor and follow the honest-backtesting rules.

Or paste this starter prompt into your Gemini agent session:

> **Workspace prompt for Gemini:** Read `GEMINI.md`, `README.md` and `learning-map/README.md`. Act as my tutor and run the `/learn` flow: ask my level one question at a time, then start Stage 1 with me.

## Step 4: Start your own research project

1. Create a new folder for your strategy research.
2. Copy the **[GEMINI.md template](templates/CLAUDE.md)** into it as `GEMINI.md`. It sets research rules Gemini will follow (no look-ahead, costs, hold-out, paper-only).
3. Copy `code/qtlib.py` in, or let Gemini build your own engine.
4. Add guardrails **before** any broker connection: [guardrails](guardrails.md).
5. Add data tools: [MCP servers, skills & agents](mcp-skills-agents.md).

## Step 5: Use the workflows

Follow the [research workflows](workflows.md): idea → spec → backtest → walk-forward → skeptic review → paper.

## Tips that make a big difference

- **Ask for the plan first.** “Before coding, write the plan and wait for my OK.”
- **Make it test itself.** “Run the script and show me the output”, not “write a script”.
- **Ask it to disagree.** “What's the strongest argument this strategy doesn't work?”
- **Keep a spec file.** Gemini does better when the rules live in a file it can re-read.
- **Never paste secrets.** Use environment variables / `.env` files, and the [api-key-leak-guard hook](https://quants.md/hooks/api-key-leak-guard/).

> [!TIP]
> **Enjoying this?** I post a new free quant / Claude trading resource almost every day on 𝕏.  
> [![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) · maths in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Gemini for trading](../claude/README.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-claude-trading?style=flat-square&label=Star&logo=github)](https://github.com/RitOnchain/awesome-claude-trading)

<sub>Made by <a href="https://x.com/RitOnchain">@RitOnchain</a> · learn the maths at <a href="https://hft.md">hft.md</a> · Claude Code trading tools at <a href="https://quants.md">quants.md</a> · educational only, not financial advice</sub>

<sub>🌐 English · [简体中文](../zh-CN/claude/getting-started.md) · [日本語](../ja/claude/getting-started.md)</sub>

</div>
