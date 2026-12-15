# MacManager2

macOS 端华为多屏协同 / 华为分享的兼容实现。安装包只通过 Releases 分发，本仓库不包含源码。

## 下载

请到 [Releases](https://github.com/suutaku/MacManager2/releases) 下载测试包。

- **最新（2026-12-15）：`v1.0-beta-20261215`** —— **arm64 + x86_64 双包**，开发者签名，含 Finder 扩展；
  **手动切换界面语言（跟随系统 / English / 简体中文）**、登录时启动、修复投屏窗口缩放抖动、
  修复手机→Mac 拖拽无响应；保留 Mac→手机多文件拖拽一次确认、更新日志与更新频率等。
- **上一版：`v1.0-beta-20261214b`** —— 多语言支持、更新日志与更新频率、Mac→手机多文件拖拽一次确认。
- **更早：`v1.0-beta-20261211b`** —— 未入网（全新安装）也能被手机发现，并修复首次配对报 `coordinator-not-started`。
- **更早：`v1.0-beta`** —— 最初的 arm64 与 x86_64 ad-hoc 安装包。

> ⚠️ **Intel（x86_64）版尚未在 Intel 真机测试**，仅完成构建、签名与 Rosetta 冒烟检查，
> 可能无法正常运行。有 Apple Silicon 设备请优先使用 arm64 版。

## 文档

- [互操作实现笔记（公开版）](docs/PROTOCOL-NOTES.md)：LAN 发现、NFC、BLE、Wi-Fi、SoftBus，以及投屏 / 键鼠 / 剪贴板 / 文件传输的实现记录、真机证据与已知限制。

## 服务全部离线？

先看 `~/Library/Application Support/MacManager/softbus-stdio.log`：

- `[device-registration] stage=failed material=missingMaterial`：没放华为应用注册材料，按 release 说明放置后重启 App。
- `[native-security] stage=host-assessed level=0` / `[native-registration] stage=security-policy-mismatch`：
  这台 Mac 不满足安全基线，App 会拒绝启动多屏协同连接。需要 Apple Silicon + macOS 14+、
  SIP 已启用（`csrutil status`）、已认证根卷已启用（`csrutil authenticated-root status`）、
  FileVault 已开启（`fdesetup status`）。最常见的是 FileVault 没开。

## 说明

- 本软件仅供**学习、技术交流与研究**使用，**严禁用于任何商业用途**。
- 本项目是非官方、非授权的第三方协议兼容实现，与华为技术有限公司及其关联公司没有任何关系。
- 使用本软件产生的一切后果由使用者自行承担。
- 安装包**不包含**华为的应用注册 / 签名材料；如你合法持有，放置方式见 release 说明与包内 `README.txt`。
