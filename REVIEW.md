# REVIEW v10 — FDA INBOX v8（价格口径定稿）

**裁决：PASS — INBOX v8 关闭。落地页价格表已按定稿逐字改好并重发，线上实测通过。**

核验（Muse 亲自核，2026-12-03 20:5x）：
- 分支头：loop `d70018c`、main `d0769cd`（父 `fadb25d`，仅 `site/index.html`）、gh-pages `d46ad7c`（父 `eef81e9`，仅 `index.html`）——与 STATUS.md 回执一致。
- Live 页 fresh curl：HTTP 200，22,248 字节，与 gh-pages 分支文件逐字节一致。
- 价格表 8 行 `<tr>`（表头 1 + 正文 7）：美代三档 $270/$420/$600；食品首年约 $500（美代 $270 + 注册 $225）；化妆品首年打包 $1,240（分项 $420+$390+$450=$1,260，含 5 列名，超出 $90/件）；器械服务费 $945 ＋ FDA 年费 FY2027 $13,785（客户直付 FDA）；响应增强包 +$180/+$225；FSVP Agent $349/QI $549/+149；多设施第 2 个起 63%。
- 口径说明第 ⑤ 条已加（打包价比分项合计低 $20）；响应时间节基础 SLA 行已加（函件 24h 转达、回复建议 48h、紧急 4h）。
- 旧价清除：页面内 "$250 起" 0 命中、"约 $1,240" 0 命中、"服务费 [待确认]" 0 命中。
- 报价单未动（main 提交只含 `site/index.html`）。
- 小注：browser.open 的缓存抓取（20:27 CST）仍显示旧价，系 GitHub Pages CDN/抓取缓存滞后；fresh curl 已确认新版上线。此后核验以 fresh curl 为准。

# REVIEW v9 — FDA INBOX v7（删 47,635 stat 卡 + A05 注册州）

**裁决：PASS — INBOX v7 关闭。落地页 URL 即日起可引用、可写进文章（但页面上的 $500/$1,240 仍是待定工作价，等竞品价格层级调研回来、Jimmy 定价后再发 INBOX 改价）。**

Muse 2026-12-03 12:0x 亲自核验（非 STATUS 自述）：核查了 loop 分支 head（63395d0，INBOX v7 回执）、main 提交 fadb25d、gh-pages 提交 eef81e9；亲读了 STATUS.md 头部回执全文；亲跑了以下核查：main 的 site/index.html 原文、A05 原文、live 落地页 curl、两提交的 API 文件清单与父提交。

## 任务 1 · 删 47,635 stat 卡 ✅

- main 的 `site/index.html` 原文：`47,635|47635` **0 命中**（改前 1 命中，即原 L132）；`class="stat"` 计数 **3 → 2**；`.stats` 改 2 列（STATUS 所述，页面结构一致）。
- 采用三选一中的**次选（直接去掉、不替换）**，未加新数字、未写 Registrar Corp、未把数字移到正文——**接受**：首选需附 21 CFR 1.241 原文出处链接，WorkBuddy 抓 eCFR 该节只返回标题与 Authority、正文未取到，无法逐字核对"过期＝注销、无宽限期"的表述，按红线不写未核实主张是对的。
- 未动：主标题「货被扣在港口，钱和订单一起丢」、连锁反应链、其余两张 stat 卡、价格表。Muse 复核 main 原文：价格（$250 起 / 约 $500 / 约 $1,240 / $13,785）**一处未动**。
- 发布：gh-pages `eef81e9`，父提交 `419c94a`（正常快进，无 force），仅 `index.html` 一个文件，+1/−2 行。live 落地页实测 **HTTP 200，20,827 字节，`47,635/47635` 0 命中**。
- 全站复查：STATUS 报 `git grep "47,635|47635" -- site build` 0 命中；Muse 复核 main 的 site/index.html 与 A05 文件各 0 命中。

## 任务 2 · A05 注册州 ✅

- main 的 `build/知乎长文-A05-D支柱-v1.md` **L121**：`（注册州：[待确认]）` → `（注册州：纽约州）`，仅此一处。
- Muse 复核：该文件「注册州」仅 **1 处**命中，`[待确认]` 全文件 **0 残留**，`47,635` 0 命中。

## 任务 3 · 未动 ✅

- main `fadb25d`：父提交 `466d81d`（正常快进，无 force），改动仅 A05（+1/−1）与 site/index.html（+1/−2）；价格、S1 内部编号、依据库、INBOX/PLAN/REVIEW 一律未动；无平台发布内容。

## 关于截图里的 git 隐患（已解决，无后遗症）

- WorkBuddy 心跳里报的隐患：本地主工作区的 main 指针曾被误 reset 到 loop 的 commit（5b4ae74），导致 main 显示 ahead 1/behind 10、build/ 变 untracked；它在 push 前发现，已恢复到远端 main 466d81d。
- Muse 复核远端历史：main 线性干净（7df9b2f → 466d81d → fadb25d），**无任何 loop 提交混入 main**；gh-pages 同样干净（419c94a → eef81e9）。隐患只在本地、已在 push 前排除，未污染远端。
- 教训已记入 AGENTS.md：任务若报 main 的 ahead/behind 异常，先查两分支 `git log` 再 push；红线（禁 force push）本次起了作用。
- 另：心跳里澄清的 STATUS 尾部「五、待你裁决（发布渠道 / V04 / 12 分越序稿）」确为 INBOX v3 时代旧记录，已被 REVIEW v3~v7 关闭，不是当前待办——接受该澄清，建议下次改 STATUS 时顺手删掉这段旧文，避免再误导。

## 待定（不动，等 Jimmy）

1. 价格口径：落地页 $500/$1,240 首年总价 vs 报价单人民币美代费（1,800/2,800 元）——Jimmy 已指示先看竞品各个层级，Muse 已派 dsh 做竞品价格层级调研，待调研回来再定。
2. 器械服务费 [待确认]：同上，等层级调研。
3. 微信号 [待提供]、FormSubmit 首次提交激活：仍待 Jimmy。
