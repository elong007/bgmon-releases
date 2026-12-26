# 后台监控与截图助手

**最新正式版 1.0.20** · Windows 10 1809 及以上或 Windows 11，均需 x64 系统

[下载 Windows 安装包](https://github.com/elong007/bgmon-releases/releases/latest/download/BgMon-Setup-1.0.20-x64.exe) · [版本说明及 SHA-256](https://github.com/elong007/bgmon-releases/releases/latest) · [安装指南](安装说明.md)

双击安装，无需管理员权限、Python、Git 或 GitHub 账号。缺少 WebView2 时会联网补装。安装包未做代码签名。个人配置保存在 `%APPDATA%\BgMon`，升级时保留。

## 已安装的电脑如何升级

- **1.0.5 及以上安装版**默认自动更新。保持联网和托盘运行，启动约 20 秒后检查一次，此后默认每 6 小时检查。
- 要**立即检查**，请右键心电图图标，确认“自动更新”已勾选，再选择“检查软件更新”。下载完成后收起监控面板并关闭截图编辑器。安装完成会自动重启到托盘，打开面板即可核对版本号。
- **1.0.4 或更早版本**请退出旧版，直接用最新安装包覆盖安装到原目录一次。源码版迁移请看[安装指南](安装说明.md)。

## 使用与配置

左键托盘图标可查看 GPU、CPU、内存、网络、磁盘、DeepSeek 余额、Codex 和 Gemini 额度。按 `Ctrl + Alt + S` 框选截图区域后，默认选中「矩形」，拖动即可画红框。点击工具栏的「箭头」可切换工具。

选择「画笔」旁的**橡皮擦**，单击删除最上面的一条标注，拖动可局部擦除。用 `Ctrl + Z` 撤销整笔，`Ctrl + Y` 重做。擦掉「遮挡」会露出下方内容，发送前请检查遮挡范围。

Gemini 卡片显示 Google AI Pro 在 Antigravity 的本周和 5 小时剩余额度。该功能依赖每台电脑上的第三方工具 Antigravity Context Meter。旧版浏览器连接器可以停用。其他监控功能和自动更新不依赖这个工具。

[Gemini 设置与排查](Gemini-安装说明.md) · [自动更新和故障恢复](自动更新说明.md)
