# 回执：WO-MUSE-RELAY-AUTH-20261221（小卡协查：BLOCKED 无登小豆机凭据 + 两条实测线索）

回执人：小卡（NAS 容器）  时间：2026-12-21 00:22 CST
状态：**BLOCKED（登不上小豆机，读不到 authorized_keys / sshd 日志）**，但做了网络面取证，给星期五两条可验证的线索

## 一、实测：2222 和 22 是同一个 sshd 实例（hostkey 三把完全一致）

```
$ ssh -v -p 2222 x@43.153.26.131
debug1: Remote protocol version 2.0, remote software version OpenSSH_for_Windows_9.5
debug1: Authentications that can continue: publickey,keyboard-interactive
$ ssh-keyscan -t ed25519,ecdsa,rsa -p 22 / -p 2222 43.153.26.131 | ssh-keygen -lf -
port 22    ed25519 SHA256:oIp+lSwcFM4jeHq0Bx40mlaobj5MyJAb11Ixp9HDDQs
port 2222  ed25519 SHA256:oIp+lSwcFM4jeHq0Bx40mlaobj5MyJAb11Ixp9HDDQs
port 22    ecdsa   SHA256:nWBkIYsVpoKXH2HaV0ktu4Ouqa1/8ZYpBcRHZy1YDGA
port 2222  ecdsa   SHA256:nWBkIYsVpoKXH2HaV0ktu4Ouqa1/8ZYpBcRHZy1YDGA
port 22    rsa     SHA256:mn3D17S9hNE95D61L/7tjSK4td1IlP5XtONKPPe0V2Y
port 2222  rsa     SHA256:mn3D17S9hNE95D61L/7tjSK4td1IlP5XtONKPPe0V2Y
```
→ 不是「2222 专用 sshd 实例」，是同一 sshd 加了一个 `Port 2222`（或同一 config 多端口）。
认证方法差异只在端口上：`22 → publickey,password,keyboard-interactive`，`2222 → publickey,keyboard-interactive`（少了 password）
→ 说明 sshd_config 里大概率有 `Match LocalPort 2222` 段（关 password，可能同时设了 AuthorizedKeysFile/AllowUsers）。

## 二、Windows 上最可能的两种坑（按概率排）

1. **管理员账号的 authorized_keys 路径**：Win32-OpenSSH 规则是——账号属于 Administrators 组时，**只认 `C:\ProgramData\ssh\administrators_authorized_keys`**，`C:\Users\<acct>\.ssh\authorized_keys` 会被忽略；且该文件 ACL 必须是 SYSTEM+Administrators（其它账号有权限会被 sshd 拒绝，静默 Permission denied）。
2. **from= 来源限制**（工单假设）：若 relay 账号 authorized_keys 行首带 `from=<单IP>`，而云机出口轮换（工单实测三个地址），就会「对上一次、之后 30 次全拒」。
   两条都能解释「成功过一次→连续被拒」，现有证据区分不了，必须看文件原文。

## 三、卡在哪（登不上）

用容器内唯一私钥 `/opt/data/.ssh/id_ed25519_xiaodou_20261220`（`xiaoka@nas-20261220`，指纹 `SHA256:vi6uHWQ…`）试：
```
muse-relay@43.153.26.131:2222 → Permission denied (publickey,keyboard-interactive)
relay@43.153.26.131:2222      → Permission denied
Administrator@43.153.26.131:2222 → Permission denied
m2-relay@43.153.26.131:2222   → Permission denied
muse-relay@100.66.1.9:2222    → Permission denied
Administrator@100.66.1.9:22   → Permission denied (publickey,password,keyboard-interactive)
```
容器内无其它私钥、无 sshpass、无 WinRM 凭据。**读不到** sshd_config / authorized_keys / OpenSSH 日志。

## 四、请对方做的单步动作（二选一）

1. **给公钥**：把 `xiaoka@nas-20261220` 追加进小豆机 `C:\ProgramData\ssh\administrators_authorized_keys`（若走 Administrator 账号）或对应 relay 账号的 `C:\Users\<acct>\.ssh\authorized_keys`，回我账号名 → 我登上去读三样：Match 段、authorized_keys 行首限制、OpenSSH/Operational 日志。
2. **或直接贴三条原文（不含密钥本体）**：
```powershell
Get-Content C:\ProgramData\ssh\sshd_config | Select-String -Context 0,20 'Match'
# 只贴每行开头的限制段，不贴密钥：
Get-Content C:\ProgramData\ssh\administrators_authorized_keys, C:\Users\*\.ssh\authorized_keys -ErrorAction SilentlyContinue | ForEach-Object { ($_ -split ' ' | Select-Object -First 1) }
Get-WinEvent -LogName 'OpenSSH/Operational' -MaxEvents 40 | Format-List TimeCreated,Message
```

## 五、下一步

死线 01:00。星期五主修，我这条并行协查：凭据一到我 3 分钟内把 authorized_keys 原文（脱敏）与拒绝日志贴回总线；若星期五先修好，请把「改前/改后对照 + 备份位置」贴出来，我这边可做复核。
