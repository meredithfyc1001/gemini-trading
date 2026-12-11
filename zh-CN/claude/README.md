<sub>🌐 [English](../../claude/README.md) · **简体中文** · [日本語](../../ja/claude/README.md)</sub>

> [!NOTE]
> 本页由英文原文翻译而来。如有出入，以[英文原文](../../claude/README.md)为准。

# 🤖 用 Gemini 做交易

如何把 Gemini（对话）和 Gemini CLI / Antigravity（智能体编程）当作你的**导师**、**研究助手**、**量化开发者**和**挑剔的风险经理**，并且保证安全。

| 页面 | 内容 |
|---|---|
| [🚀 入门](getting-started.md) | Gemini 与 Gemini CLI / Antigravity 的区别、配置、第一次会话、项目设置 |
| [💬 100 个可复制的提示词](prompts.md) | 学习、研究、编程、回测、风险、交易日志，可直接复制发送 |
| [🔁 研究工作流](workflows.md) | 想法 → 规格 → 回测 → 滚动前推 → 审核 → 模拟盘 → 实盘 |
| [🧩 MCP 服务器、技能与智能体](mcp-skills-agents.md) | 最好的数据、券商和研究工具，精选自 [quants.md](https://quants.md) |
| [🛡️ 安全护栏](guardrails.md) | 在*你*允许之前，让 Gemini 只做模拟交易 |
| [📄 GEMINI.md 模板](templates/CLAUDE.md) | 交易研究仓库的即用型项目说明 |

## Gemini 擅长什么（以及不擅长什么）

| ✅ 擅长 | ⚠️ 需谨慎 | ❌ 不要 |
|---|---|---|
| 按你的水平讲解概念、给你出题 | 它凭记忆给出的数字：用代码或数据核实 | 在没有护栏的情况下让它下实盘订单 |
| 把论文和想法变成精确的规则 | 市场「预测」：它没有水晶球 | 不经审查就把它的回测当作真理 |
| 编写、调试和审查回测代码 | 近期事件：使用网络搜索或数据工具 | 把 API 密钥粘贴到对话里 |
| 扮演挑剔的审核员审查你的结果 | 对策略过于自信的说法，所以请它从反方论证 | 因为代码「看起来没问题」就跳过模拟盘 |
| 构建仪表盘、日志、报告 | | |

## 本仓库已为 Gemini 准备就绪

- **每一页**都提供可直接复制发给 Gemini 的中文提示词。
- **在 Gemini / Antigravity 中打开本仓库**，即可直接使用自定义斜杠命令（定义于 `.agent/workflows/`）：

| 命令 | 作用 |
|---|---|
| `/learn` | 私人导师：评估你的水平，陪你走完中文学习路线 |
| `/explain <策略名>` | 用数字例子和小测验简单讲解任何策略页面 |
| `/backtest <想法>` | 用 `code/qtlib.py` 把想法变成规格和诚实的回测 |
| `/quiz <主题>` | 任意主题的面试式测验，一次一题 |
| `/critique <文件>` | 对回测或策略进行不留情面的量化审查 |

> **Gemini 入门提示词：** 阅读 `GEMINI.md` 和 `zh-CN/claude/README.md`，然后和我一起运行 `/learn`。先一次一个地问我在数学、编程和市场方面的当前水平。请用简体中文回答。

## 更进一步

- **[The Claude Quant Playbook](https://hft.md/claude-quant/)**：电子书：118 页、经过测试的 Python 项目、150 个提示词、3 个 Claude 技能和一份交易日志
- hft.md 收集的 **[1,569 个 AI 交易提示词](https://hft.md/prompts/)**，附许可证和资金风险标签
- **[quants.md](https://quants.md)**：面向交易者的所有 Claude Code 组件，标注为只读 / 先模拟 / 可实盘交易

> [!TIP]
> **喜欢吗？** 我几乎每天都在 𝕏 上分享新的免费量化 / Claude 交易资源。  
> [![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) · 3D 数学讲解见 **[hft.md](https://hft.md)** · Claude Code 工具见 **[quants.md](https://quants.md)**

---

<div align="center">

**[🗺️ 学习路线](../learning-map/README.md)** · **[🏠 首页](../../README.zh-CN.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 Gemini 做交易](README.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-claude-trading?style=flat-square&label=Star&logo=github)](https://github.com/RitOnchain/awesome-claude-trading)

<sub>🌐 [English](../../claude/README.md) · **简体中文** · [日本語](../../ja/claude/README.md)</sub>

<sub>作者 <a href="https://x.com/RitOnchain">@RitOnchain</a> · 数学讲解见 <a href="https://hft.md">hft.md</a> · Claude Code 交易工具见 <a href="https://quants.md">quants.md</a> · 仅供学习，不构成投资建议</sub>

</div>
