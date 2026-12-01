# INBOX v1 — 先把本地项目推上 GitHub，再报内容

**背景：** Jimmy 用 WorkBuddy 在本地建了 FDA 注册代理的获客方案项目（全渠道内容：抖音、小红书、知乎、B 站、微博、公众号、视频号），仓库 `jimmyta0899/fda-registration-agent` 已建但还是空的。本轮只做两件事：把本地项目推上来，并告诉我里面有什么。

## Task 1 · 把本地项目推到 main 分支

- 把本地 FDA 项目的全部文件推到 `main` 分支。**注意：`main` 上已有一个初始 README 提交（Muse 建分支时放的），先 `git pull origin main` 拿到它，再把本地文件加上去一起推**，不要直接推（会被拒）也不要 force push。
- 推送按顺序试，每种只试一次，失败记下报错原文再试下一种，不要同一种方法反复试：(1) HTTPS + PAT git push；(2) SSH key（沙箱里有 key 才试）；(3) GitHub CLI `gh`（已登录才试）。三种都失败就停下，在 STATUS 写 BLOCKED + 三种报错原文，等 Muse 定新办法。
- PAT 用法：细粒度 PAT 只给这一个仓库，Bearer header 或 URL 内嵌 `x-access-token`，只在内存里用、输出打码；绝不写进任何文件、commit、STATUS.md。
- "推了"以 GitHub 上真的出现 `main` 分支为准（Muse 用 `git ls-remote` 核验），本地 commit SHA 不是证据。
- 不要推 `loop` 分支（那是 Muse 的）；不要动 PLAN/REVIEW/INBOX。

## Task 2 · 在 STATUS 里报项目内容

- 在 `loop` 分支的 STATUS.md 里写清楚本地项目里都有什么：文件清单（每个文件一句话说明）、覆盖了哪几个推广平台、12 条短视频 + 4 篇文章的选题是否齐了、哪些已完成、哪些还是草稿/待做。
- 如果某个平台的账号还没建、内容还没写，如实写"未开始"，不要编。
- 证据：`main` 分支文件清单 + STATUS.md。

## 红线
- 不部署、不 force push、不碰 PLAN/REVIEW/INBOX、不碰其他项目的分支。
- 不编造内容完成度；未做的写"未做"，不要写成"已完成"。
- 凭证绝不进聊天、进分支文件、进 STATUS.md。
