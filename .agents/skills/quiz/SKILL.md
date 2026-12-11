---
name: quiz
description: >-
  围绕概率统计、风控、回测、策略或量化面试题进行 8 题面试式刷题测验（一次一题、由易到难并总结薄弱项）。当用户输入 /quiz 或要求做量化知识测验时触发。
---

# /quiz — 量化面试刷题测验

请全程使用**简体中文**围绕用户在 `/quiz` 后指定的主题出题（例如 `/quiz 概率`、`/quiz 期权希腊字母`、`/quiz 凯利公式`）。如果未指定主题，则综合覆盖概率、统计、风控与交易策略。

- 以本仓库 `zh-CN/foundations/`、`zh-CN/risk/`、`zh-CN/backtesting/` 或 `zh-CN/interview-prep/` 中的中文页面作为出题依据。
- 共出 8 道题，由易到难，**每次只出一道题**并等待用户作答。
- 如果用户答错或卡壳，先给一个提示引导思考，再给出完整解答与背后的金融/数学直觉。
- 全程计分。结束时汇总得分、列出用户的薄弱知识点，并给出对应的 `zh-CN/` 仓库页面和 `hft.md` 复习链接（https://hft.md/learn/、https://hft.md/formulas/、https://hft.md/questions/）。
