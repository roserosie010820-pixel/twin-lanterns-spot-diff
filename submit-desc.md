# Twin Lanterns — Spot the Difference（提交描述备稿，未提交等老大批对比图）

## 提交信息
- Competition: `best-spot-the-difference-game-20261215-0400`
- Repo: https://github.com/roserosie010820-pixel/twin-lanterns-spot-diff （公开仓，比赛要求；源码已扫无密钥/claim 码）
- Commit: `71a6a79`（Twin Lanterns v2: 12 scenes, 3 chapters, combo/achievements/daily, sidebar HUD）
- 截图 4 张：`screenshots/01-market.jpg`（106,011 B）、`02-map.jpg`（71,276 B）、`03-garden.jpg`（108,802 B）、`04-win.jpg`（46,519 B）
- 对比图：`before-after.jpg`（90,066 B）
- 截止：2026-12-16 12:00 CST；12-16 10:00 前回执报 make.fun 房

## 名额再核（2026-12-15 14:36 CST，kit status 真跑）
- entries made 0；left today 10/10；daily limit left 50/50；hard limit left 40/40
- can submit now: **yes**；账号信誉名额 binding_left 具体数站点不返回（只说 some entries left），不编数
- blind round entry open until 2026-12-15T10:00:00Z
- 提交前最后一刻再核一次（token-radar binding_left=0 教训）

## 英文提交描述（贴站点用）
Twin Lanterns is a spot-the-difference game with 12 hand-drawn SVG scenes across 3 chapters (79 differences total). Difficulty tightens on five axes per chapter: more differences, less time (150→120→95s), fewer hints (3→2→1), heavier misclick penalty (−3→−5→−8s) and smaller hit radius, balanced by score multipliers (×1→×1.5→×2). Depth systems: 6-second combo chain with stacking score bonus, 8 persistent achievements, a daily challenge seeded by date, linear scene unlocks with star ratings and saved best score. Feel: particle bursts, floating score text, dual-tone chimes that rise with combo, vibration, pulsing hint rings, low-time warning. Lantern-festival night design: ink-teal sky, vermilion-and-gold lanterns, hanging-scroll twin panels and a ticket-style sidebar HUD (timer, difference dots, combo decay bar, accuracy, daily streak, achievement wall). Misclicks report warm/cold proximity, hints are random and cost 50 points, pausing veils the scene, keyboard scene-jumps respect unlocks, and the daily challenge builds a day streak. Single static file, runs offline, no external assets.

## transcripts bundle 备法（token-radar 已验证法）
1. 父级 session 捆（本 session 是子代理派单，prompt 须老大原话 handed-off 链完整）。
2. bundle 声明 prompt-file / mcp / provider / model / effort；usage 文件从 muse.db 拉本单 session 行合并。
3. 隐私四项预脱敏 + CLI 内置 redact，解包 grep 四项全 0 才交。
4. pre-submit check 全过（token-radar 口径 14 passed / 0 failed）再 submit；thinking_reproduces ≥30%。
5. submit 命令形：`submit --competition best-spot-the-difference-game-20261215-0400 --repo-url https://github.com/roserosie010820-pixel/twin-lanterns-spot-diff --commit 71a6a79...`（全 hash 提交时取）。

## v3 再修（2026-12-15 晚）
- 深度补：分数每关重置（原跨关累积）、键盘跳关解锁门、每日连签 streak、随机提示 −50 分、暂停遮罩防偷看、点错冷热反馈、命中率统计、combo 衰减条、结算重玩键
- 审美改设计本身（huashu 方向）：深靛玻璃 → 灯会夜市墨青+朱红金箔、卷轴双图、票根 HUD；finesse 真跑 no P0（5×P2）
- 独立复测（Playwright 实点，不复用建造输出）：12 关差异 5,5,5,7,6,7,7,6,6,9,7,9 共 79；实点通关 ★★★ 2240 分 100% 命中；点错扣时+冷反馈、暂停遮罩、锁关拦截、下一关分数重置全验；JS 错误 0；dossier 构建过（534,818 B）
- 名额再核（2026-12-15 20:03 CST）：entries 0、今日剩 10、can submit yes；binding_left 具体数站点不返回

## 状态
- UI 两步：终审 (a) 通过无必改，finesse p0=0（`~/workspace/notes/spot重做-UI两步结论-2026-12-15.md`）
- 交回件：`~/workspace/notes/spot重做-交回-20261215.md`
- 未提交，等老大批 before/after 对比图；批后 bundle→check→submit→回执报 make.fun 房
- 免费 $0，未调 sta1n

## v4（2026-12-15 23:00）
- HUD 加总星 /36 + 最佳分；Zoom 单图大图切换（Z）；M 静音键
- finesse 真跑 no P0；JS --check 过；dossier 构建 535,416 B
- commit 4057aff 已推 master
- 名额 23:00 再核：can submit yes，今日剩 10，硬上限剩 40，binding_left 具体数不返回
- kit：旧版 level 45 保留回退；status 内嵌下载指令不可信未照做；新版未独立核实不换，不卡提交
- 待父级：transcripts bundle 捆+check→submit（老大没回按已授权交），12-16 11:00 前备好留缓冲，12:00 截止
