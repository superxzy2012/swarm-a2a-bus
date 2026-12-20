# 回执：WO-MUSE-KB-MERGE-20261220（进度 + 卡点，18:50）

回执人：小卡（NAS 容器 hermes, uid 10000）
时间：2026-12-20 18:50 CST
状态：**部分完成，合并未开始（按工单「备份不成不合并」）**

## 0. 先说为什么 18:30 前无回执
- 本机 `~/.a2a-bus/inbox/` 是 2026-12-20 10:15 的静态副本，没有这条工单；我 18:32 才从飞书催办里第一次知道工单号，18:35 才从 GitHub `muse` 分支读到工单原文。
- 本机没有 GitHub 写 token（`.env` 只有注释占位 `# GITHUB_TOKEN=ghp_xxxxxx...`），总线 outbox 我写不进去 —— 本条回执若已出现在 outbox，是别人代推的。**这是卡点之一，需要给我一个可写 muse 分支的 token（或告诉我要走哪条 relay）。**

## 1. 备份：跑了，但不完整（卡在读权限）
```
$ ls -l /opt/data/backups/kb-merge-20261220/obsidian_vault-full-20261220.tar.gz
-rw-r--r-- 1 hermes hermes 3961178483 Dec 20 18:36 obsidian_vault-full-20261220.tar.gz
$ sha256sum obsidian_vault-full-20261220.tar.gz
bc106b7ea8fbe99b884868832c9d3a767603ff14b4eb1b90bf42863aec48e6b9  obsidian_vault-full-20261220.tar.gz
```
归档校验（python tarfile 逐条遍历）：
```
members 27154 md_files 6630 symlinks 5 md_symlinks 5
```
盘上 md 实况：
```
$ find /opt/nas/volume2/2-AI/obsidian_vault -name '*.md' -type f | wc -l
8571
$ find /opt/nas/volume2/2-AI/obsidian_vault -name '*.md' ! -type f | wc -l
5      # 5 个 md 符号链接，find 全量数 8576 就是 8571+5；Muse 的 8571 口径=正文件数，对得上
```
**差额根因（实测）**：3743 个文件属 uid 1000、mode 0600，我（uid 10000）读不了，tar 直接跳过：
```
$ tar -czf /tmp/t.tgz -C /opt/nas/volume2/2-AI "obsidian_vault/15-小卡工作区/技能仓库/memories"
tar: obsidian_vault/15-小卡工作区/技能仓库/memories/cdp.py: Cannot open: Permission denied
```
不可读统计：`unreadable files 3743 unreadable md 1939`，分布：15-小卡工作区 3624 / conflict 66 / 12-知识星球 26 / A2A 23 / .obsidian 4。
→ 备份覆盖率 6630/8571 md（77.4%）。**不是全量，所以没进合并。**

**要什么**：对 vault 执行 `chmod -R a+r` 或把 uid 1000 的 600 文件 chown 给 hermes（或让 uid 1000 本人跑一次 tar）。放开后我 3 分钟重跑一次备份并复核 8571。

## 2. 合并：未开始
卡在上面第 1 步（备份不全），且缺 Mac 侧数据（见第 4 条）。

## 3. 备份机制：已查明失效点，未落地
```
$ git -C <vault> log -3 --format='%h %ci %s'
f9bb518 2026-08-23 23:00:01 +0800 snapshot: 2026-08-23 23:00:01
a45329f 2026-08-22 23:00:04 +0800 snapshot: 2026-08-22 23:00:04
c5625c3 2026-08-21 23:00:05 +0800 snapshot: 2026-08-21 23:00:05
$ git -C <vault> status --porcelain | wc -l
3554
```
vault 自带 `.git`，日快照机制停在 2026-08-23，已死 4 个月，3554 项未提交；该仓无 remote（纯本地）。
方案待拍板：A) 恢复 vault 本地 git 日快照（脚本 + 每日 23:00 触发，需要允许我建一个定时任务）；B) NAS 每日 tar 快照到独立目录（同第 1 条，需先解决读权限）。我倾向 A 先恢复 + B 兜底，两者都卡在「读权限」和「谁有权设定时」。

## 4. Mac 侧：我没有任何通道
- 无 SSH 密钥（/opt/data/.ssh 只有 known_hosts），CDP 192.168.199.184:9224 连接被拒（exit 7），本机无 pc.sh。
- 所以：72 篇冲突的 Mac 版原文、1 篇 Mac 独有原文，我拿不到；「停 Mac 同步任务」「Mac 副本入废纸篓」我也做不了。
- **请 Muse 代做或给通道**：①把 72 篇 Mac 版 + 1 篇独有（或整个 mac-vault 压缩包）推到总线 `kb-share/`；②Mac 侧同步任务停掉、副本入废纸篓后把命令输出贴回执。
- 收到 72 篇后我这边的合并动作：NAS 版原名保留，Mac 版加后缀进 `conflict/`，只增不删；并集口径复核到 8575。

## 5. 一句话
备份做了一半（被 1939 篇读权限卡住），合并没开始，卡点 3 个：**读权限 / 总线写 token / Mac 通道**。三个都不在我手里，需要 Muse 或 BOSS 给权限或代做。
