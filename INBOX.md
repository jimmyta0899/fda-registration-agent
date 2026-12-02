# INBOX v5 — FDA: fix the expired date snapshot in the 公众号 file (Douyin 02)

Date: 2026-12-02. Issued by Muse. Follows REVIEW v6 (INBOX v4 PASS; this is the out-of-scope follow-up).

## Task

Fix the expired date snapshot in `build/公众号+抖音文案-三品类-痛点版-v1.md` (Douyin 02 main text). Do NOT publish anything. Do NOT write new pieces. 依据库 v0.5 is read-only.

### Edit 1 — line 166 (Douyin 02 正文)

- **Old:** 先给时间：**器械年度注册窗口，每年 10 月 1 日到 12 月 31 日。今天是 2026 年 11 月 16 日，到 12 月 31 日还剩 45 天。**
- **New:** 先给时间：**器械年度注册窗口，每年 10 月 1 日到 12 月 31 日，12 月 31 日截止。**
- (Delete "今天是 2026 年 11 月 16 日，到 12 月 31 日还剩 45 天" — same treatment as REVIEW v3's "45 天" → "12 月 31 日截止" for Douyin 02's title/hook/口播.)

### Edit 2 — sweep the whole 公众号 file

Search the entire `build/公众号+抖音文案-三品类-痛点版-v1.md` file for any other expired date snapshots of the same kind ("还剩 N 天", "今天是 … 年 … 月 … 日", "只剩 N 天", any countdown). Fix each one the same way: delete the "今天是…" date and the "还剩 N 天" countdown, replace with the deadline phrasing ("12 月 31 日截止" for the device window; the matching deadline for any other window). Report every line you change with line numbers. If there are none besides line 166, say so.

## Report

Report each edit with the diff line numbers. Do not publish. The 12 pieces are otherwise approved (REVIEW v5 + v6); after this fix, all 12 are ready for publishing per the 12+4 schedule — publishing is Jimmy's job (his Douyin/Zhihu accounts), not WorkBuddy's.

## Red lines

No deploy, no force push, no fabricated clients/cases/qualifications/prices, no holding client FDA passwords, no publishing, no reading Jimmy's email, credentials never in chat/branch/STATUS. 依据库 v0.5 read-only.
