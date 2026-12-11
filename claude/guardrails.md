<sub>[Gemini for trading](README.md)</sub>

# 🛡️ Guardrails: keep Gemini on paper until you say otherwise

AI agents connected to brokers are powerful and can make expensive mistakes fast. Set up guardrails **before** you connect any tool that can place orders.

## The principles

1. **Read-only first.** Start with data-only MCP servers. Add trading tools later.
2. **Paper by default.** Live trading should require a deliberate, explicit switch.
3. **Hard limits in code, not in prompts.** A prompt can be ignored or misunderstood; a hook that blocks an order can't.
4. **Ask before every broker call.** At least until you trust the setup.
5. **Log everything.** Every order Gemini sends and every broker reply, append-only.
6. **No secrets in code or chat.** Use environment variables.
7. **Separate account.** If you go live, use a dedicated sub-account with a small balance and no withdrawal permissions for API keys.

## Ready-made guardrails (quants.md originals)

| Component | What it does |
|---|---|
| [paper-only-guard](https://quants.md/hooks/paper-only-guard/) | Blocks every order-placing MCP tool unless you start Gemini with an explicit live flag |
| [max-order-size](https://quants.md/hooks/max-order-size/) | Stops any single order above a notional cap you set |
| [market-hours-guard](https://quants.md/hooks/market-hours-guard/) | No orders outside the regular session for your exchange |
| [api-key-leak-guard](https://quants.md/hooks/api-key-leak-guard/) | Blocks broker/exchange/wallet secrets from being written into code or commands |
| [trade-audit-log](https://quants.md/hooks/trade-audit-log/) | Appends every order and broker reply to a log file |
| [lookahead-bias-check](https://quants.md/hooks/lookahead-bias-check/) | Flags code lines that could leak the future into a backtest |
| [broker-ask-first](https://quants.md/settings/broker-ask-first/) | Gemini must ask before every broker/exchange MCP call |
| [quant-sandbox](https://quants.md/settings/quant-sandbox/) | Research defaults: safe commands allowed, secrets and destructive commands off-limits |
| [trading-guardrails](https://quants.md/settings/trading-guardrails/) | All of the hooks above wired up in one settings file |
| [pre-trade-checker agent](https://quants.md/agents/pre-trade-checker/) | Final GO / NO-GO check on spec, size, stop, daily loss and paper vs live |

One-stop setup: the **[Safe start stack](https://quants.md/collections/#safe-start)** on quants.md.

## Know what a tool can do with your money

quants.md tags every resource as **Read-only**, **Paper first** or **Can trade live**. Check the tag before installing anything, and read its source.

> **Gemini prompt:** I'm about to connect Gemini to a broker through an MCP server. Give me a security checklist: API key scopes, withdrawal permissions, IP allow-listing, sub-accounts, paper vs live endpoints, hooks that block orders, logging, and what to test before enabling live trading. Then list the 5 most likely ways an AI agent could lose me money and the guardrail for each.

> [!WARNING]
> No guardrail is perfect. Never connect an account holding money you can't afford to lose to an autonomous agent.

> [!TIP]
> **Enjoying this?** I post a new free quant / Claude trading resource almost every day on 𝕏.  
> [![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) · maths in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

---

<div align="center">

**[🗺️ Learning map](../learning-map/README.md)** · **[🏠 Home](../README.md)** · **[📈 Strategies](../strategies/README.md)** · **[🤖 Gemini for trading](../claude/README.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-claude-trading?style=flat-square&label=Star&logo=github)](https://github.com/RitOnchain/awesome-claude-trading)

<sub>Made by <a href="https://x.com/RitOnchain">@RitOnchain</a> · learn the maths at <a href="https://hft.md">hft.md</a> · Claude Code trading tools at <a href="https://quants.md">quants.md</a> · educational only, not financial advice</sub>

<sub>🌐 English · [简体中文](../zh-CN/claude/guardrails.md) · [日本語](../ja/claude/guardrails.md)</sub>

</div>
