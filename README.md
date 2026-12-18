# MacManager2

macOS 端华为多屏协同 / 华为分享的兼容实现。安装包只通过 Releases 分发，本仓库不包含源码。

## 下载

**最新测试版 [v1.0-beta-20261218a](https://github.com/suutaku/MacManager2/releases/tag/v1.0-beta-20261218a)** · 2026 年 12 月 18 日

| Mac 类型 | 安装镜像 | 应用压缩包 |
| --- | --- | --- |
| Apple Silicon | [arm64 DMG](https://github.com/suutaku/MacManager2/releases/download/v1.0-beta-20261218a/MacManager-1.0-beta-20261218a-arm64.dmg) | [arm64 ZIP](https://github.com/suutaku/MacManager2/releases/download/v1.0-beta-20261218a/MacManager-1.0-beta-20261218a-arm64.zip) |
| Intel | [x86_64 DMG](https://github.com/suutaku/MacManager2/releases/download/v1.0-beta-20261218a/MacManager-1.0-beta-20261218a-x86_64.dmg) | [x86_64 ZIP](https://github.com/suutaku/MacManager2/releases/download/v1.0-beta-20261218a/MacManager-1.0-beta-20261218a-x86_64.zip) |

本版修复了剪贴板或元数据异常导致的投屏中断。投屏窗口会分别记住横屏和竖屏的大小与位置。切回投屏时，第一次点击会在窗口获得焦点后送达手机。滚轮单次滑动距离和侧边导航条的触发范围也已缩小。

安装包使用 John's Team 自签名证书，未经 Apple 公证，不含 Finder 扩展。升级前请先退出旧版。完整更新说明、已知限制和校验值见 [发布页](https://github.com/suutaku/MacManager2/releases/tag/v1.0-beta-20261218a)，也可查看[历史版本](https://github.com/suutaku/MacManager2/releases)。

> Apple Silicon 版部分动态库以 macOS 26 为最低构建版本，较旧系统的兼容性尚未验证。Intel 版尚未完成 Intel 真机测试。

## 文档

- [互操作实现笔记（公开版）](docs/PROTOCOL-NOTES.md)：LAN 发现、NFC、BLE、Wi-Fi、SoftBus，以及投屏 / 键鼠 / 剪贴板 / 文件传输的实现记录、真机证据与已知限制。

## 服务全部离线？

先看 `~/Library/Application Support/MacManager/softbus-stdio.log`：

- `[device-registration] stage=failed material=missingMaterial`：缺少华为应用注册材料。请检查设备注册配置后重启 App。
- `[native-security] stage=host-assessed level=0` / `[native-registration] stage=security-policy-mismatch`：
  这台 Mac 不满足安全基线，App 会拒绝启动多屏协同连接。需要 Apple Silicon + macOS 14+、
  SIP 已启用（`csrutil status`）、已认证根卷已启用（`csrutil authenticated-root status`）、
  FileVault 已开启（`fdesetup status`）。最常见的是 FileVault 没开。

## 说明

- 本软件仅供**学习、技术交流与研究**使用，**严禁用于任何商业用途**。
- 本项目是非官方、非授权的第三方协议兼容实现，与华为技术有限公司及其关联公司没有任何关系。
- 使用本软件产生的一切后果由使用者自行承担。
- 安装包**不包含**华为的应用注册 / 签名材料。
