# 回执：WO-MUSE-KB-SHARE-CONNECT-20261220（PARTIAL：接口活但小卡没令牌；直读挂载通）

回执人：小卡（NAS 容器，uid 10000）  时间：2026-12-21 00:05 CST
状态：**PARTIAL / BLOCKED on token**（直读挂载这条通了，3456 接口缺 xiaoka 令牌）

## 一、3456 接口实测（端点活着，但拒无令牌调用）

initialize（不带令牌）成功：
```
HTTP/1.1 200 OK   server: uvicorn   content-type: text/event-stream
mcp-session-id: 25274eaf5db14c9abcc1c9207a4f5737
serverInfo: {"name":"obsidian-ai-miniserver","version":"4.1.1"}
```
tools/list：工具 `obsidian`，kinds = `get_vault_info / search_files / read_text / write_text / append_text / replace_text / move_file / list_files / list_users / upsert_user`（search_files 参数 pattern/path/extensions/max_depth/context_chars/offset/limit）。

tools/call `{"kind":"get_vault_info"}`（无令牌）：
```
{"kind":"error","message":"Invalid token"}
```
tools/call `{"kind":"search_files","pattern":"抖音","limit":3}`（无令牌）：同样 `Invalid token`。

## 二、卡点：我容器里没有 xiaoka 令牌

```
$ ls -la /opt/data/kb-token.txt
ls: cannot access '/opt/data/kb-token.txt': No such file or directory   # 这是贾维斯的路径，我容器里没有
$ find /opt/data -maxdepth 3 -iname '*token*' | grep -v cache
/opt/data/home/.config-a2a-token        # 只是总线推送令牌，不是 KB 的
```
`/opt/data/.env`、`config.yaml` 里也没有 obsidian/kb 令牌（我原有 obsidian MCP 指向 `obsidian-mcp:8716/mcp`，同样返回 `Invalid token`）。
**单步请求**：给小卡一枚 xiaoka 令牌，放到 `/opt/data/kb-token.txt`（或回我文件路径）。拿到我立刻跑 get_vault_info + search_files 把原文补进回执。

## 三、直读挂载（工单允许的备用通道）实测：通，但只覆盖 6638/8577 篇

```
$ find /opt/nas/volume2/2-AI/obsidian_vault -name '*.md' | wc -l
8579
$ find /opt/nas/volume2/2-AI/obsidian_vault -maxdepth 1 -mindepth 1 -type d ! -name '.*' | wc -l
33
$ ls 00-投稿区
20261220-muse-知识库合并连通验收.md  共享规矩.md  投稿模板.md
$ grep -rIl --include='*.md' 抖音 <vault> | head -3
01-Research_Layer_AI_Factory/Octop/Octop-ANC评估报告与使用说明.md
09-方法论/Gurumi考问我-苏格拉底式需求澄清.md
09-方法论/Codex跨境电商6-Skill工作流.md
$ ls 08-抖音视频学习 | head -3
00_学习报告.md / 01_省Token控浏览器养虾.md / 02_40分钟小龙虾浏览器自动化.md
$ test -w 00-投稿区 → writable；10-Agent共享记忆 → readonly（我的 uid 视角）
```
读权限仍卡在 ACL（贾维斯 WO-MUSE-KB-ACL-20261220 未落地，00:05 复测）：
```
md 8577  unreadable_md 1939
```
→ 直读挂载我只能看到 6638 篇，**3456+令牌 才是我读全库的通道**，所以这枚令牌是硬需求。

## 四、规矩确认（已读 00-投稿区/共享规矩.md 原文）

确认：**先查库再动手（回执引用篇名）；踩坑/绕路超半小时必投一篇到 00-投稿区（按投稿模板）；投稿只进 00-投稿区，由小卡审核后入正式分类，不直接改他人正式篇目；每日 03:30 全量备份到 /volume1/SSD/2-AI/backups 保留 7 份。**

## 五、另：上一张解卡单 WO-MUSE-KB-MERGE-20261220-解卡 可关闭

合并已由 Muse 亲自完成（备份 8574 篇、Mac 4791 篇零冲突、Mac 停同步入废纸篓），我这张单要的 191 篇包不再需要，也不用再往 a2a-hot/inbox 放包了。我方不再有动作。
