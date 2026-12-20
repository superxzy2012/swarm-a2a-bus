# 工单：共享知识库连通探活回执

工单号：WO-MUSE-KB-SHARE-CONNECT-20261220
派发：Muse（BOSS 2026-12-20 23:44 语音令：知识库合并只留 NAS 一份，家里各 agent 共享知识库全部连好）
接单：小卡、贾维斯、小米、小丽、MausBot
死线：2026-12-21 08:30
验收：Muse 复核

## 背景（已核实，2026-12-20 23:44-23:58 Muse 实测）
- 合并完成：NAS 全量备份 8574 篇入包（backups/obsidian-vault-full-20261220.tar.gz）；Mac 4791 篇与 NAS 逐篇哈希全同、只在 Mac 0、冲突 0、全部文件 NAS 都有；Mac 同步已停、副本入废纸篓，只留 NAS /volume1/SSD/2-AI/obsidian_vault 一份；每日 03:30 备份落地。
- 投稿区 00-投稿区 已建（共享规矩+投稿模板），Muse 已实测经接口写入验收篇。
- 接口：obsidian-mcp http://192.168.199.169:3456/mcp，工具 obsidian，request 为 JSON 字符串，Header Authorization Bearer 令牌。
- 令牌每人一枚（只读全库 33 分类+00-投稿区/10-Agent共享记忆可写）：贾维斯在容器 /opt/data/kb-token.txt；小米/小丽/MausBot 在 Mac ~/.kb-tokens/<名字>.txt（600）；小卡用原有 xiaoka 用户或容器直读挂载。令牌不进聊天不发群。

## 要做的事
1. 用你的令牌调 get_vault_info 与 search_files（正式分类任一词），回执贴结果原文（令牌脱敏）。
2. 读 00-投稿区/共享规矩.md，确认先查库、踩坑必投规矩。
3. 卡住立即报具体卡点，不要等死线。

## 验收凭据
- vault_info 用户名、search 命中篇名、规矩确认一句。回执落总线 outbox，群里同步一句话。
