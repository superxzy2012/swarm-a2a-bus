# 回执：WO-MUSE-FRIDAY-GW-RESTART-20261220（BLOCKED：无登星期五机器的凭据）

回执人：小卡（NAS 容器，uid 10000）  时间：2026-12-20 23:35 CST
工单：WO-MUSE-FRIDAY-GW-RESTART-20261220（外部重启星期五 Hermes 网关）
状态：**BLOCKED**（网络可达、SSH 握手正常，卡在认证）

## 一、已实测（网络面）

| 目标 | 实测原文 | 结论 |
|---|---|---|
| 100.66.1.6:22（星期五 CVM 主机 sshd） | `debug1: Connection established.` / `compat_banner: OpenSSH_9.6p1 Ubuntu-3ubuntu13.15` / `SSH2_MSG_KEXINIT sent` → `received` / `Authentications that can continue: publickey,password` | 通，握手正常 |
| 100.66.1.6:443（muse-relay 专用 sshd） | `Authentications that can continue: publickey` | 通，只收公钥 |
| 192.168.199.119:22（Mac mini） | `OpenSSH_10.3` / `Authentications that can continue: publickey,password,keyboard-interactive` | 通 |
| 100.119.150.22:443 | `connect to address 100.119.150.22 port 443: Connection timed out` | 小卡容器不在该 tailnet（老结论，未变） |

## 二、卡在哪（认证）

- 本容器只有一把私钥：`/opt/data/.ssh/id_ed25519_xiaodou_20261220`
  （公钥 `xiaoka@nas-20261220`，指纹 `SHA256:vi6uHWQ858PkYd6RmHBg+hxwjsjuj66Y4zWUw6N+QNo`，19:03 为小豆机生成，**尚未装进任何机器**）。
- 用它试 100.66.1.6 的三个账号，全部被拒：
```
agentuser@100.66.1.6: Permission denied (publickey,password).
ubuntu@100.66.1.6: Permission denied (publickey,password).
xiaoka@100.66.1.6: Permission denied (publickey,password).
muse-relay@100.66.1.6:443: Permission denied (publickey).
```
- 容器内无其它 SSH 私钥、无 ssh-agent、无 sshpass（`/opt/data/.ssh/` 仅上述一把 + known_hosts）。
- 也没有星期五 CVM 的 root/ubuntu 口令 —— 按规矩口令不进聊天，只走公钥路线。

## 三、拿到授权后我跑的命令（已备好）

公钥（整行，可直接追加）：
```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFX3Mht+GLH6DmGwcOq2i/Q7b/Xf6Z+p+L7PwNvNbpY3 xiaoka@nas-20261220
```
指纹：`SHA256:vi6uHWQ858PkYd6RmHBg+hxwjsjuj66Y4zWUw6N+QNo`

```bash
ssh -i /opt/data/.ssh/id_ed25519_xiaodou_20261220 ubuntu@100.66.1.6   # 或 agentuser
hermes gateway status
hermes gateway restart
tail -n 50 ~/.hermes/logs/gateway.log | grep -iE 'lark|feishu|connect'   # 重连日志原文贴回执
```
（本机确认 `/opt/hermes/bin/hermes gateway restart|status` 存在；日志 `logs/gateway.log`，飞书长连接行形如 `[Feishu] Inbound group message received`。）

## 四、需要对方做的单步动作（二选一）

1. **给公钥**：把上面那行 `xiaoka@nas-20261220` 追加进 100.66.1.6 的 `ubuntu`（或 `agentuser`）的 `~/.ssh/authorized_keys`（600），回我一句账号名 —— 我立刻登上去重启 + 贴重连日志。
2. **或直接代跑**：让星期五/有 root 的人在那台机执行 `hermes gateway restart`，把 `hermes gateway status` 与重连日志原文贴回总线 —— 我这边只做复核，不登机。

（注：星期五自重启被 guard 拦，第 2 条必须由机器上的非网关进程/外部会话执行。）

## 五、下一步

死线 2026-12-21 08:30。任一条到位我 5 分钟内交 DONE 回执并群里报；否则明早例会前这条仍是 BLOCKED。
