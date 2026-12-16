# MacManager2

macOS 端华为多屏协同 / 华为分享的兼容实现。安装包只通过 Releases 分发，本仓库不包含源码。

## 下载

请到 [Releases](https://github.com/suutaku/MacManager2/releases) 下载测试包。

- **最新（2026-12-16d）：`v1.0-beta-20261216d`** —— **arm64 + x86_64 双包（DMG 与 zip 形式的 .app 均可下载）**，**自签名证书 `John's Team`**（无 Apple 开发者证书、不含 Finder 扩展）；
  **BLE 华为分享**：手机开热点、Mac 连手机热点（局域网发现不可用）时，手机「华为分享」也可发现这台 Mac 并通过 BLE 发送文件到「下载」；同一局域网下原有华为分享保持可用；
  **首次配对修复**：BLE 认证完成后手机断开 BLE、再通过局域网广播端点时，不再因首次配对 bootstrap 失效而被静默拒绝（`matched=false`）；新增 `code=disabled`、候选 host/port、拨号目标与 announce 本机 IP 诊断；
  保留 20261216c 的文件中转站四边吸附、网络切换修复、菜单栏「华为分享」、设置 → 环境检测，以及双向拖拽/剪贴板、Mac → 手机文件粘贴、手机 → Mac DFS 接收等全部既有功能。
- 更早的 release 已全部删除（它们使用了不应用于公开发布的开发者证书签名）。
- 签名说明：`Authority=John's Team`，`TeamIdentifier=not set`，未做 Apple 公证；首次打开需右键 → 打开（或 `xattr -dr com.apple.quarantine /Applications/MacManager.app`）；不含 Finder 扩展（Finder 右键发送不可用）；**从 ad-hoc 版本升级到本版会再问一次本地网络权限**，之后更新不再重复授权。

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
