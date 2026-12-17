# MacManager2

macOS 端华为多屏协同 / 华为分享的兼容实现。安装包只通过 Releases 分发，本仓库不包含源码。

## 下载

请到 [Releases](https://github.com/suutaku/MacManager2/releases) 下载测试包。

- **最新（2026-12-17e）：`v1.0-beta-20261217e`** —— **arm64 + x86_64 双包（DMG 与 zip 形式的 .app 均可下载）**，**自签名证书 `John's Team`**（无 Apple 开发者证书、不含 Finder 扩展）；
  **投屏 CPU**：修复投屏时视频、音频两个 `cast-media-worker` 进程各自空转约一个 CPU 核心的问题；空闲 3 秒单 worker CPU 时间 2.98 秒 → 0.06 秒，25 MB/s 突发载荷时单核占用 156% → 15–19%；
  **投屏窗口**：竖屏窗口最小高度从约半屏降到约 1/4 屏；小窗用 vImage Lanczos 高质量预滤波缩放抗锯齿，并把显示层 `contentsScale` 对齐 backing scale，避免文字/细线发虚或锯齿；
  **文件拖入**：保留 20261217d 的手机 → Mac 拖文件修复，兼容 UDMF 拖拽摘要 v2 的 `filenameExtensions` 字段；
  **剪贴板**：保留 20261217c 的手机 → Mac 文字/富文本粘贴修复（11 字节扩展短通知、`text/html` 容器纯文本提取、mode2/HTML 富文本通知），以及剪贴板/文件传输共享元数据读取失败自动重建连接；
  **此前功能**：保留 20261216h 的全屏关闭崩溃修复、右侧悬浮竖向操作栏、置顶按钮、旧蓝牙配对清理确认流程，以及 20261216g / 20261216f 的投屏功耗优化、TUN 环境检测、投屏窗口始终置顶等既有功能。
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
