# 🔍 Session 2 · 上 GitHub 找最新的 skill

> 出处：改写自 [vercel-labs/skills](https://github.com/vercel-labs/skills)（⭐44k）里的官方 `find-skills` skill。它在 [skills.sh](https://skills.sh/) 上是安装量第一的 skill，核心思路就一句：**不要光看搜索结果就推荐，先验证质量**。

---

## 先搞懂：skill 是什么？豆包能用吗？

**Skill** 是一个文件夹，里面最重要的是一个 `SKILL.md`，写着"遇到某类任务时 AI 应该怎么做"，相当于一份写得很长、很专业的 prompt。

- 用 Claude Code / Cursor 这类工具的人可以一键安装：`npx skills add 作者/仓库`
- **只用豆包也能用**：打开 skill 的 `SKILL.md`，把全文复制给豆包，跟它说"按这份说明帮我做 xxx"就行 ✅

---

## Prompt（复制这一整段）

```
你是我的 AI 工具情报员。请联网搜索，帮我找适合下面这个需求的 AI skill / prompt 开源项目。

我的需求：【比如：写论文 / 做 PPT / 学 Python / 准备面试 / 做小红书封面】
我用的工具：【豆包 / Claude / Cursor / ChatGPT】

请按这个流程做：
1. 先看排行榜：先查 skills.sh 排行榜，以及 GitHub 上的 awesome-claude-skills、awesome-agent-skills 这类合集，看有没有现成的热门 skill
2. 再搜索：用 2–3 组不同的关键词在 GitHub 上搜，优先看最近 3 个月内有更新的
3. 验证质量（这步不能跳过）：
   - GitHub stars 少于 100 的要谨慎，并标注出来
   - 来自官方（anthropics、vercel-labs、microsoft、openai 等）的优先
   - 太久没更新的（超过 6 个月）标注"可能过时"
   - 只列你实际搜到、能确认存在的仓库，不确定的不要写，不要编链接
4. 用表格给我结果：
   名称 | 链接 | 一句话说它能做什么 | ⭐ stars | 最近更新 | 适合谁 | 上手难度(1–5)
5. 最后只推荐 1 个最适合我的，告诉我：
   - 为什么选它
   - 如果我用的是豆包：要复制哪个文件、怎么用
   - 如果我用的是 Claude Code / Cursor：安装命令是什么
```

---

## 我自己常逛的 skill 合集（直接收藏）

| 项目 | ⭐ Stars | 说明 |
|---|---|---|
| [anthropics/skills](https://github.com/anthropics/skills) | 210k | Anthropic 官方 skill 仓库：做文档、PPT、Excel、前端设计 |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81.9k | 最大的 Claude skill 合集 |
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | 44.3k | `npx skills` 安装工具，配套网站 [skills.sh](https://skills.sh/) 有安装量排行榜 |
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | 28.9k | 100+ 产品经理 skill，想做 PM 的同学必看 |
| [libukai/awesome-agent-skills](https://github.com/libukai/awesome-agent-skills) | 5.3k | **中文**的 Agent Skills 入门指南和精选合集 |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 180k | 全球最大的 prompt 合集（原 Awesome ChatGPT Prompts） |
| [langgptai/wonderful-prompts](https://github.com/langgptai/wonderful-prompts) | 6.4k | **中文** prompt 精选 |

*Stars 数据截至 2026-12-19*

## ⚠️ 安全小提醒

Skill 里可能带脚本。来源不明、star 很少的 skill，**先让 AI 帮你读一遍里面的文件、说说它会做什么，再决定装不装**。
