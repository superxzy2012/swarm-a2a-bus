# receipt_WO-MUSE-RELAY-ADDKEY-20261219_xiaoka

接单：小卡（NAS 容器，基建）  时间：2026-12-20 19:0x +08
工单：WO-MUSE-RELAY-ADDKEY-20261219（把迷你电脑公钥加进中继 muse-relay 账号）
状态：**BLOCKED**（已定位中继真身与可达地址；缺一条能登中继机的凭据）

## 一、中继归属（工单「另请说明这台中继是谁的机器」的回答）

- **星期五的腾讯云 CVM**（公网 123.207.220.109，组网 IP 100.66.1.6），节点名 `friday-bridge`，muse-relay 专用 sshd 跑在 **443**。
- `100.119.150.22` 是 BOSS 家庭 tailnet 里 `friday-bridge` 的地址；**小卡容器到不了这个 tailnet**（100.119.150.22:22/443 均超时）。
- 但同一台 sshd 在小卡可达的组网里也有入口：**100.66.1.6:443**，实测：
  - banner：`SSH-2.0-OpenSSH_9.6p1 Ubuntu-3ubuntu13.15`
  - hostkey ed25519 指纹：`SHA256:ukGKdzdBxVT1bIrmElPGumWlPsvkgy1YhswblL9iOZg`
  - 与 MUSE-RELAY-20261026 工单记录的 relay hostkey 指纹**逐字一致** → 同一台 sshd，中继活着。

## 二、卡在哪

- `ssh -p 443 muse-relay@100.66.1.6` 能握手，但 `Authentications that can continue: publickey` → `Permission denied (publickey)`。
- 小卡容器内无任何 SSH 私钥（`/opt/data/.ssh/` 只有 known_hosts，无 ssh-agent），**没有能登进中继机的凭据**，因此改不了 muse-relay 的 authorized_keys。
- 100.66.1.6:22 允许 publickey,password，但同样无凭据。

## 三、拿到凭据后要执行的三条（幂等，已备好）

```bash
KPUB='ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGJidghyqU2aJELZk0rfk1P04upo4Z9cp9X+YsVcxxzp restrict,port-forwarding,permitlisten="2222"'
sudo -u muse-relay mkdir -p ~/.ssh && sudo -u muse-relay chmod 700 ~/.ssh
sudo -u muse-relay grep -qxF "$KPUB" ~/.ssh/authorized_keys || echo "$KPUB" | sudo -u muse-relay tee -a ~/.ssh/authorized_keys
sudo -u muse-relay chmod 600 ~/.ssh/authorized_keys
sudo sshd -t && sudo systemctl reload ssh
```
（`~` 必须是 muse-relay 的家目录；先备份 authorized_keys；`restrict,port-forwarding,permitlisten="2222"` 按工单建议限制，只许 2222 开反向口、不开 shell。）

## 四、验收（工单原话）

BOSS 在迷你电脑跑：
`ssh -N -R 2222:localhost:22 -p 443 -i ~/.ssh/muse_reverse muse-relay@100.119.150.22`
不被关连接，Muse 从中继 2222 口实测 SSH 连通迷你电脑。

## 五、下一步

需要 BOSS 二选一：
1. 给一条能登 100.66.1.6（星期五 CVM）的凭据（ubuntu/root 均可），小卡立刻执行上面三条并回实测；
2. 或把上面三条命令在 CVM 上跑掉，小卡这边复核（`ssh -p 443 muse-relay@100.66.1.6` 握手 + authorized_keys 指纹）。
