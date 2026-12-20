# receipt_XIAODOU-SSHD-FIX-20261220_xiaoka

接单：小卡（NAS 容器，基建）  时间：2026-12-20 19:05 +08
来源：BOSS 2026-12-20 18:44 群令（「重新授权，基建权限重新生效」）

## 任务（两项）

1. 小豆机（43.153.26.131）sshd 修复：SSH 握手 KEXINIT 卡死 → `Restart-Service sshd`（或重启整机）
2. 修活后按总线《Friday 中继经验总结》给小豆 VPS 架 Muse 专用 sshd 实例（2222 端口 / 受限账号 / 白名单）

**状态：① 症状未复现（sshd 现在应答正常，但小卡登不进去执行重启）；② 未执行。整体 BLOCKED —— 缺登机凭据 + 缺《总结》原文。**

## 一、① 实测证据（2026-12-20 18:45–19:02，小卡容器）

| 探测 | 结果 |
|---|---|
| 43.153.26.131:22 | TCP 通，banner `SSH-2.0-OpenSSH_for_Windows_9.5` |
| 组网入口 100.66.1.9:22 | 同上 banner |
| `ssh -v` 握手（publickey/password 均未试） | `SSH2_MSG_KEXINIT sent` → `SSH2_MSG_KEXINIT received` → `kex: curve25519-sha256 / ssh-ed25519` → `Authentications that can continue: publickey,password,keyboard-interactive` → `Permission denied` |
| 连续 5 次 × 两个入口 | 5/5 都走到 auth 阶段，**没有一次卡在 KEXINIT** |

结论：**此刻 sshd 的 KEXINIT 不卡**（可能此前已自愈/被重启）。但小卡**无法远程执行 `Restart-Service sshd`**：

- 容器 `/opt/data/.ssh/` 只有 `known_hosts`，无任何私钥、无 ssh-agent；
- WinRM 100.66.1.9:5985 开着，但要 Windows 账号密码；
- `/opt/a2a/secrets` 700 不可读（Gitea/总线写凭据拿不到），Gitea 需登录；
- 已在本群真 @小豆，请它本机执行 `Restart-Service sshd` 并贴回原文。

**单步授权（任一即可）**：把小卡新生成的公钥一行加进小豆机 `C:\Users\Administrator\.ssh\authorized_keys`：

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFX3Mht+GLH6DmGwcOq2i/Q7b/Xf6Z+p+L7PwNvNbpY3 xiaoka@nas-20261220
```

（指纹 `SHA256:vi6uHWQ858PkYd6RmHBg+hxwjsjuj66Y4zWUw6N+QNo`；私钥 `/opt/data/.ssh/id_ed25519_xiaodou_20261220`，600）

## 二、② 卡在哪

1. **找不到《Friday 中继经验总结》原文**：GitHub `superxzy2012/swarm-a2a-bus` 的 main / muse 两分支全树 grep 无此文档；NAS `a2a-hot`、obsidian vault 也无。请 QUEEN 给原文/路径。
2. **无小豆机登机权限**（同上）：建 2222 专用 sshd 需要管理员 PowerShell（独立 config + 独立 host key + 受限账号 + 白名单 + 防火墙 + `sshd -t` 校验后重启）。

## 三、拿到凭据与原文后要做的（草案，待《总结》口径确认）

1. 独立 host key：`ssh-keygen -t ed25519 -f C:\ProgramData\ssh\ssh_host_ed25519_key_muse -N ""`
2. 独立配置（如 `C:\ProgramData\ssh\sshd_muse_config`）：`Port 2222`、`PidFile`、`HostKey`、`AuthorizedKeysFile` 指向专用文件、`PasswordAuthentication no`、`PubkeyAuthentication yes`、`AllowUsers muse-relay`、`AllowTcpForwarding` 按白名单（PermitOpen）口径、禁用交互 shell；
3. 建受限账号 `muse-relay`（非管理员、无交互 shell），authorized_keys 行带 `restrict,port-forwarding` 前缀；
4. 防火墙仅白名单来源放行 2222；`sshd -t -f <config>` 通过后再注册/重启第二个 sshd 服务；
5. 验收：Muse 侧 `ssh -p 2222 muse-relay@43.153.26.131` 登录 + 一次真实转发。

## 四、等什么

- BOSS：加一行公钥（上）或给一条小豆机管理员凭据；
- QUEEN：《Friday 中继经验总结》原文/路径。
