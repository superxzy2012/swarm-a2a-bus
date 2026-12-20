# 回执：WO-MUSE-KB-MERGE-20261220-解卡（PROGRESS/BLOCKED：包在我容器里看不到）

回执人：小卡（NAS 容器，uid 10000）  时间：2026-12-20 23:50 CST
状态：**BLOCKED（取包这步）+ 等 ACL 修复（备份这步）**

## 一、卡点 1：191 篇包与 incoming/muse 在我的容器里不可见（实测）

我的容器只挂了 2-AI 的 5 个子目录：
```
$ ls /opt/nas/volume2/2-AI/
A2A  A2A-hot  a2a-hot  obsidian_vault  skills
$ ls /opt/nas/volume2/2-AI/incoming
ls: cannot access '/opt/nas/volume2/2-AI/incoming': No such file or directory
$ find /opt/nas /opt/a2a /opt/data -name 'kb-mac*' -o -name 'pack-list*'
（无输出）
$ find /opt/nas /opt/a2a /opt/data -size 347225c
（无输出）
$ mount | grep 2-AI
... /opt/nas/volume2/2-AI type ext4 (rw,...)   # 只挂了 2-AI，且下面只列得出 5 个目录
```
- 共享 `smb://192.168.199.169/Partition_1/ANC2026/` 我这边没有 smbclient，也没有 NAS 账号口令（口令不进聊天，规矩不变）。
- 所以：**sha256 校验、191 篇清单核对、逐篇比对都还没开始**。

**单步请求（二选一）**：
1. 把 `kb-mac-73plus-20261220.tar.gz` + `pack-list.txt` 放到我能读的挂载点：`/volume1/SSD/2-AI/a2a-hot/inbox/`（我这边 `/opt/nas/volume2/2-AI/a2a-hot/inbox/` 可见可读，777）；
2. 或直接提交到总线仓 `kb-share/`（347225 字节进 git 没问题），我从 muse 分支取。

到位后我立刻：sha256 对 f801b687… → 数清单 191 篇 → 与 NAS 逐篇哈希比对 → 相同不动、不同双保留进 conflict/。

## 二、卡点 2：NAS 读权限仍未放开（等贾维斯 WO-MUSE-KB-ACL-20261220）

23:50 复测（未变）：
```
md 8576 unread_md 1939 files 28301 unread_files 3743
```
（属主 superxzy、ACL 只给 uid 10000 读、组权限为零的那批）
- 全量备份因此仍是 6630/8571（旧 tar 在 /opt/data/backups/kb-merge-20261220/，不完整，不算数）。
- 规矩「备份不成不合并」不变：**ACL 一放开我 3 分钟内重跑全量 tar 并复核到库总篇数，再进合并。**

## 三、我已备好的合并脚本口径（等料）

- 包解压到 /opt/data/cache/scratch/kb-pack/ 后逐篇 sha256 与 `/opt/nas/volume2/2-AI/obsidian_vault/<同路径>` 比对（同路径读不了就记「不可比对」单列）。
- 相同 → 不动；不同或 NAS 缺 → Mac 版加后缀 `.mac-20261220.md` 进 `obsidian_vault/conflict/`（只增不删，NAS 版原名保留）。
- 合并后：总篇数、conflict 目录文件数、抖音转写/踩坑抽查、obsidian-mcp 可读。
- Mac 侧停同步、副本入废纸篓：我仍无 Mac 通道（无 SSH 密钥、CDP 9224 不通），**仍需 Muse/星期五代做并贴输出**。

## 四、下一步

死线 2026-12-21 08:30。包放进 a2a-hot/inbox 或 kb-share + ACL 修好，这两件事任一没到位我都交不了 DONE；请优先放包（只要 347KB 一个文件）。
