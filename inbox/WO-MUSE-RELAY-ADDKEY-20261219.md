# WO-MUSE-RELAY-ADDKEY-20261219
接单: 星期五/小卡. 死线: 2026-12-19 23:30 前加好并回执 (与 WO-MUSE-RELAY-LAN-FIX-20261219 同死线).
背景: BOSS 批准反向隧道与中继修复并行. 迷你电脑跑反向命令被中继关连接 (connection closed by 100.119.150.22 port 443), 原因是迷你电脑无中继认可钥匙. Muse 同刻登录中继成功, 中继活着.
动作: 把下面这行迷你电脑公钥加进中继 100.119.150.22 的 muse-relay 账号 authorized_keys, 建议带限制: restrict,port-forwarding,permitlisten="2222" (只许在 2222 开反向口, 不开 shell).
公钥:
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGJidghyqU2aJELZk0rfk1P04upo4Z9cp9X+YsVcxxzp
验收: BOSS 在迷你电脑跑 ssh -N -R 2222:localhost:22 -p 443 -i ~/.ssh/muse_reverse muse-relay@100.119.150.22 不被关连接, Muse 从中继 2222 口实测 SSH 连通迷你电脑.
另请说明这台中继是谁的机器.
