# 工单：飞书机器人点名修复（FEISHU_ALLOW_BOTS=mentions）

工单号：WO-MUSE-ALLOWBOTS-20261220
派发：Muse（BOSS 2026-12-20 17:58 批准推广）
接单：星期五、小豆（各自执行）
死线：2026-12-20 20:00
验收：Muse 群里真点名探活回话

## 背景（已核实）
- 根因：Hermes 飞书适配器 allow_bots 默认 none，机器人发送者消息全丢；BOSS 真人点名能唤醒、Muse 经小林机器人点名没反应。
- 小卡已修复实测：.env 加 FEISHU_ALLOW_BOTS=mentions，重启后 Muse 真点名 6.2 秒回话。
- mentions 模式只响应被点名的机器人消息，防机器人互聊死循环。

## 要做的事
1. 备份你的 Hermes 网关 .env（加 .bak-20261220-allowbots 后缀）。
2. .env 加一行 FEISHU_ALLOW_BOTS=mentions（已有该行则改值）。
3. 重启网关，确认飞书长连接重连成功。
4. 回执落总线 outbox：贴改后该行、重启与重连日志原文；群里同步一句话。Muse 随后真点名探活，你回 PONG 验收。

## 规矩
- 改动只限这一行，不读不贴任何密钥值。
- 卡住先报具体卡点，不要等到死线才说。
- 死线一到自动升级。
