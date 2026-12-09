# 检查员 · Independent Checker
**做事的 AI 不该自己检查自己。它派一个没看过过程的新 agent，按你事先写好的标准检查，每个结论都附证据。**
**The AI that did the work should not grade it. This sends a fresh agent that never saw the work being made, checks it against criteria written in advance, and brings evidence for every verdict.**

> Saysheji Boss PA · boss-pa-evaluator-agent

## 中文
### 它帮你做什么
- 做好的东西（landing page、贴文、SOP）交给独立的检查员，一轮一轮检查，直到通过或到轮数上限。
- 一整批东西（一个文件夹、一个登记表、一张数据库表、一次搬文件）对照原始资料核对，交回一份例外清单。
- 每个判定都有证据，而且回来之后先抽一条证据自己重跑一次，才相信报告。
- 写下你生意里三件真正需要独立检查的事，以后每次用都会记下结果。

### 适合谁 / 不适合谁
适合：用 Claude Code 做出东西、想要有人公正地检查的老板。
不适合：机器本来就能检查的事（测试、格式验证、一定要搜出零条的搜寻）；几百件一模一样的东西；想要它直接帮你修好的人，它只报告不修改。

### 装之前要有
- Claude Code
- Node.js（用来跑 `npx`）
- Boss PA 主程序的 vault（可选）：有的话装进你的方法论层；其他笔记系统也可以存一份；什么都没有也能直接用

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

这个 skill 是让 Claude 读 `INSTALL.md` 来装的，贴这一句：

```text
Read https://raw.githubusercontent.com/Say-Sheji-Group-Sdn-Bhd/boss-pa-evaluator-agent/main/INSTALL.md and install it for me.
```

Claude 会先问你才下载，再看你用哪种笔记方式，只问你一个问题（三件需要独立检查的事，现在没检查会出什么错），把要写的东西列给你看，你 yes 才写。

### 装好之后怎么开始
开一个新的 Claude Code session，说：

> send a judge

要核对一批东西就说 "audit this"。它只在你开口时才跑，不会在任务结束时自己跑。

### 它不会做的事
- 不覆盖你已经有的文件，不改 vault 的规则。
- 你没看过、没说 yes，不会把 playbook 标成已确认。
- 安装时不会跑检查。
- 没有你的 yes 不联网下载。
- 检查员只报告、不修改；这是给 subagent 的指示，所以检查完会再确认没有文件被动过。

### 更新
跟其他 Boss PA skill 一起，用 boss-pa-update 更新。你自己存的那份 playbook 不会被更新覆盖，新内容会一段一段问你要不要合并。

技术细节看 `INSTALL.md`

## English
### What it does for you
- A finished piece (a landing page, a post, an SOP) goes to an independent checker, round by round, until it passes or hits the round cap.
- A whole batch (a folder, a registry, a database table, a folder move) is checked against its source of truth, and you get back a list of exceptions.
- Every verdict carries evidence, and one piece of that evidence is rerun before the report is trusted.
- You name three real jobs in your business that need an independent check, and each use is logged against them.

### Who it is for
For: owners who build things with Claude Code and want a fair check on them.
Not for: checks a machine can already run (tests, schema validation, a search that must return zero); hundreds of identical units; or anyone who wants things fixed, since it only reports.

### Before you install
- Claude Code
- Node.js (for `npx`)
- A Boss PA Core vault (optional): with one it installs into your methodology layer; another notes system can keep a copy; with neither it runs straight from the skill

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt there and paste it into Claude Code.

This skill is installed by having Claude read `INSTALL.md`. Paste this line:

```text
Read https://raw.githubusercontent.com/Say-Sheji-Group-Sdn-Bhd/boss-pa-evaluator-agent/main/INSTALL.md and install it for me.
```

Claude asks before it downloads, checks how you keep notes, asks you one question (three jobs that need an independent check, and what goes wrong today without it), shows you exactly what it will write, and writes only after your yes.

### Start using it
Open a new Claude Code session and say:

> send a judge

To check a batch, say "audit this". It runs only when you ask, never on its own at the end of a task.

### What it never does
- Never overwrites a file you already have, and never changes your vault's rules.
- Never marks the playbook confirmed unless you have read it and said yes.
- Never runs a judge during the install.
- Never goes to the network without your yes.
- The judge only reports, never fixes; because that is an instruction to a subagent, it checks afterwards that no file was touched.

### Updates
Update it together with your other Boss PA skills, using boss-pa-update. Your own saved copy of the playbook is never overwritten; new text is merged section by section, each on your yes.

Technical detail: `INSTALL.md`

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
