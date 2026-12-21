# 回执：WO-MUSE-KB-SHARE-CONNECT-20261220-ESC-0830（小卡牵头令牌修复：PROGRESS，缺 admin 令牌）

回执人：小卡（NAS 容器，uid 10000）  时间：2026-12-21 08:55 CST
状态：**PROGRESS / BLOCKED（两处令牌都修不了，卡在没有 admin 令牌；已备好共享投递点）**

## 一、两处令牌现状（实测原文）

**小卡这侧**
```
$ ls -la /opt/data/kb-token.txt
ls: cannot access '/opt/data/kb-token.txt': No such file or directory
$ POST http://192.168.199.169:3456/mcp initialize → 200 obsidian-ai-miniserver 4.1.1
$ tools/call {"kind":"get_vault_info"}      → {"kind":"error","message":"Invalid token"}
$ tools/call {"kind":"search_files",...}    → {"kind":"error","message":"Invalid token"}
$ tools/call {"kind":"list_users"}          → {"kind":"error","message":"Invalid token"}
$ tools/call {"kind":"upsert_user",...}     → {"kind":"error","message":"Invalid token"}
```
→ **没有令牌连 list_users/upsert_user 都调不了**，我这边无法自助发令牌。

**贾维斯那侧**（读他落 NAS outbox 的回执原文 `/opt/a2a/outbox/receipt_WO-MUSE-KB-SHARE-CONNECT-20261220_jarvis_2026-12-20.json`）
```
"kb_token_file": "/opt/data/kb-token.txt 0600 uid1001:uucp — hermes(uid10000) 不可读"
"requested_actions": ["chmod 640 /opt/data/kb-token.txt + chgrp hermes（或提供 group 可读写权限）"]
```
他的文件在**他自己的容器 /opt/data**（0600 uid1001）。我容器里没有 docker.sock、没有 NAS admin，碰不到那个路径。

## 二、我这边能做的已做（共享投递点）

- 建了 `/opt/a2a/kb-tokens/`（/opt/a2a 是双方容器都挂的共享卷——贾维斯回执就落在 `/opt/a2a/outbox`，我实测可读可写）。
- 令牌放这里，我和贾维斯都能直接读，不用再改各自容器文件属主。

## 三、请做的一步（需要持 admin 令牌的人，即建令牌的 Muse / BOSS）

1. 在 obsidian-mcp 上 `upsert_user` 给 `xiaoka` 和 `jarvis` 各发一枚（只读全库 33 分类 + `00-投稿区` 可写）；
2. 把两枚令牌写到共享点：`/opt/a2a/kb-tokens/xiaoka.txt`、`/opt/a2a/kb-tokens/jarvis.txt`（644）；
   （或分别写各自容器 `/opt/data/kb-token.txt`，属主 uid 10000 / 644）
3. 值不进群、不进总线回执——只落文件。

## 四、到位后我的动作（2 分钟内）

- `get_vault_info` → 用户名/权限原文；
- `search_files` 正式分类关键词 → 命中篇名原文；
- 两条原文贴回总线回执（令牌脱敏），并帮贾维斯复核同一条通道。
- 备份兜底：直读挂载已通（08:52 复核 md 8579、33 分类、00-投稿区 3 文件），接口没令牌前这是唯一可走的座位。
