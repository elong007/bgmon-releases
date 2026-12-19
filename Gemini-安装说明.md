# Gemini · Antigravity 额度

从 1.0.18 起，卡片显示 **Google AI Pro 在 Antigravity 中的 Gemini 共享额度**。原有的 Chrome 或 Edge 网页连接器可以停用。升级不会启动 Chrome，也不会自动更改浏览器扩展权限。

1. 在需要显示额度的电脑上登录 Antigravity，确认使用 Google AI Pro 账号。
2. 让该电脑的 [Antigravity Context Meter](https://github.com/elviscjn-cjn/antigravity-context-viewer) 同步一次模型额度。它是独立的第三方工具，BgMon 不会自动安装。没有它也能使用系统监控、截图、其他额度卡和自动更新。
3. 打开监控面板。主数字与进度条显示本周剩余，悬停在下方滚动文字上可查看 5 小时和本周各自的剩余百分比及重置时间。

| 卡片状态 | 如何处理 |
| --- | --- |
| 未连接 | 检查这台电脑上的 Context Meter 是否已生成额度记录。 |
| 待登录或待确认 | 在 Antigravity 确认当前账号及 Google AI Pro 套餐。 |
| 缓存或待同步 | 先在 Context Meter 更新额度，再点卡片旁的 ↻。这个按钮只重新读取本机记录。 |

面板切回前台时立即读取，保持焦点时每分钟重读。超过重置时间后，该周期等待下一份记录。每台电脑使用自己的账号和本机数据，请勿在电脑之间复制账号文件或密钥。

[安装与升级](安装说明.md) · [自动更新](自动更新说明.md)
