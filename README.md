# Test Autorun — autorun 加载测试

> 状态: **半成品 / 已禁用**（仅用于验证 autorun 加载机制）

极简测试插件。**HUD 钩子当前已禁用**，只保留控制台输出。

## 安装
将 `_test_autorun` 文件夹放入 `garrysmod/addons/`。

## 使用
- 启动后控制台应输出 `=== AUTORUN TEST LOADED (disabled) ===` 与 `=== HUD HOOK DISABLED ===`
- 启用测试 HUD：取消 `lua/autorun/test_print.lua` 中 `HUDPaint` 钩子的注释

## 用途
- 验证 addon 的 autorun 目录是否正确加载
- 验证客户端/服务端代码分发
