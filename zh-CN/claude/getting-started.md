<sub>🌐 [English](../../claude/getting-started.md) · **简体中文** · [日本語](../../ja/claude/getting-started.md)</sub>

> [!NOTE]
> 本页由英文原文翻译而来。如有出入，以[英文原文](../../claude/getting-started.md)为准。

<sub>[用 Gemini 做交易](README.md)</sub>

# 🚀 用 Gemini 做交易：入门

## Gemini 与 Gemini CLI / Antigravity

| | **Gemini**（gemini.google.com、移动端） | **Gemini CLI / Antigravity**（终端、IDE、桌面端） |
|---|---|---|
| 最适合 | 学习、讲解、规划、快速分析 | 在项目中编写和运行代码 |
| 读取你的文件 | 你附加的上传文件 | 你的整个仓库 |
| 运行代码 | 在它的沙盒中做分析 | 在你的机器 / 云环境中运行，需你允许 |
| 连接工具 | 扩展 | MCP 服务器、技能、钩子、子智能体、斜杠命令 |
| 在本仓库中 | 可复制的中文提示词 | `.agent/workflows/` 命令：`/learn` `/explain` `/backtest` `/quiz` `/critique` |

## 第 1 步：和 Gemini 一起学习（2 分钟）

复制本仓库中的任意提示词发给 Gemini，按你的情况微调即可开始：

> **Gemini 入门提示词：** 你是我的量化交易导师。在教任何东西之前，先一次一个地问我 3 个关于背景的问题。然后用我最关心的市场中的例子解释什么是系统化交易，最后给我一个 5 道题的小测验。请用简体中文回答。

## 第 2 步：配置 Gemini CLI / Antigravity

按照 Google 官方文档安装 Gemini CLI，或直接在 Antigravity 中将本仓库添加为工作区文件夹。

## 第 3 步：打开本仓库

```bash
git clone https://github.com/RitOnchain/awesome-claude-trading
cd awesome-claude-trading
pip install -r code/requirements.txt
gemini
```

然后输入 `/learn`。Gemini 会读取 [GEMINI.md](../../GEMINI.md)，默认以简体中文担任你的导师并遵守诚实回测的规则。

也可以直接在你的 Gemini 工作区对话中粘贴以下开场提示词：

> **工作区开场提示词：** 阅读 `GEMINI.md`、`README.zh-CN.md` 和 `zh-CN/learning-map/README.md`。担任我的导师并运行 `/learn` 流程：一次一个地问我的水平，然后和我一起开始第 1 阶段。请用简体中文回答。

## 第 4 步：开始你自己的研究项目

1. 为你的策略研究新建一个文件夹。
2. 把 **[GEMINI.md 模板](templates/CLAUDE.md)** 复制进去并命名为 `GEMINI.md`。它设定了 Gemini 会遵守的研究规则（无未来函数、计入成本、样本外检验、仅模拟交易）。
3. 把 `code/qtlib.py` 复制进去，或者让 Gemini 构建你自己的引擎。
4. 在连接任何券商**之前**先添加护栏：[安全护栏](guardrails.md)。
5. 添加数据工具：[MCP 服务器、技能与智能体](mcp-skills-agents.md)。

## 第 5 步：使用工作流

按照[研究工作流](workflows.md)：想法 → 规格 → 回测 → 滚动前推 → 审核 → 模拟盘。

## 效果差别很大的技巧

- **先要计划。**「写代码之前，先写计划并等我确认。」
- **让它自己测试。**「运行脚本并给我看输出」，而不是「写一个脚本」。
- **让它唱反调。**「这个策略无效的最有力论据是什么？」
- **保留一个规格文件。**规则写在 Gemini 能反复读取的文件里时，它表现更好。
- **永远不要粘贴密钥。**使用环境变量 / `.env` 文件，以及 [api-key-leak-guard hook](https://quants.md/hooks/api-key-leak-guard/)。

> [!TIP]
> **喜欢吗？** 我几乎每天都在 𝕏 上分享新的免费量化 / Claude 交易资源。  
> [![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) · 3D 数学讲解见 **[hft.md](https://hft.md)** · Claude Code 工具见 **[quants.md](https://quants.md)**

---

<div align="center">

**[🗺️ 学习路线](../learning-map/README.md)** · **[🏠 首页](../../README.zh-CN.md)** · **[📈 策略](../strategies/README.md)** · **[🤖 用 Gemini 做交易](README.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-claude-trading?style=flat-square&label=Star&logo=github)](https://github.com/RitOnchain/awesome-claude-trading)

<sub>🌐 [English](../../claude/getting-started.md) · **简体中文** · [日本語](../../ja/claude/getting-started.md)</sub>

<sub>作者 <a href="https://x.com/RitOnchain">@RitOnchain</a> · 数学讲解见 <a href="https://hft.md">hft.md</a> · Claude Code 交易工具见 <a href="https://quants.md">quants.md</a> · 仅供学习，不构成投资建议</sub>

</div>
