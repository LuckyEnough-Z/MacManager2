# MacManager2

macOS 端华为多屏协同和华为分享的兼容实现。本仓库只提供公开文档和安装包，源码不公开。

## 下载

**[MacManager v1.0.3 正式版](https://github.com/suutaku/MacManager2/releases/tag/v1.0.3)** · 2026 年 12 月 19 日

| Mac 类型 | 安装镜像 | 应用压缩包 | SHA-256 校验文件 |
| --- | --- | --- | --- |
| Apple Silicon | [arm64 DMG](https://github.com/suutaku/MacManager2/releases/download/v1.0.3/MacManager-1.0.3-arm64.dmg) | [arm64 ZIP](https://github.com/suutaku/MacManager2/releases/download/v1.0.3/MacManager-1.0.3-arm64.zip) | [校验文件](https://github.com/suutaku/MacManager2/releases/download/v1.0.3/SHA256SUMS-1.0.3.txt) |
| Intel | [x86_64 DMG](https://github.com/suutaku/MacManager2/releases/download/v1.0.3/MacManager-1.0.3-x86_64.dmg) | [x86_64 ZIP](https://github.com/suutaku/MacManager2/releases/download/v1.0.3/MacManager-1.0.3-x86_64.zip) | [校验文件](https://github.com/suutaku/MacManager2/releases/download/v1.0.3/SHA256SUMS-1.0.3-x86_64.txt) |

[历史版本](https://github.com/suutaku/MacManager2/releases)

- **制作 NFC 标签（L3）**　在「设置 → 设备连接」点击「制作一碰投屏标签」，直接显示有效期两分钟的设备码。连接手机并开启剪贴板共享时，打开页面会自动同步一次写卡口令，替换手机剪贴板内容。共享服务确认写入并发出通知后，页面显示「写卡口令已同步」。没有同步提示也可以扫码。
- **投屏窗口拖放（L3）**　可将 Mac 上的文件拖入手机备忘录等支持文件拖放的应用。
- **投屏响应与播放**　调整点击和滚动时的画面调度，优化连续播放视频时的音画节奏，减少卡顿。

### 用 Android 手机写入标签

下载 [MM写卡助手 0.1.1 APK](https://github.com/suutaku/MacManager2/releases/download/v1.0.3/MMWriter-0.1.1.apk) 和 [SHA-256 校验文件](https://github.com/suutaku/MacManager2/releases/download/v1.0.3/MMWriter-0.1.1.sha256)。需要支持 NFC 且能安装 APK 的 Android 8.0 或更高版本手机。也可以借另一部 Android 手机制作标签。装过调试版的用户需要先卸载调试版。

打开助手，扫描 Mac 上的设备码或粘贴写卡口令。核对蓝牙地址尾号，点「确认写入」，等出现「现在请贴卡」再贴近可写的 NDEF 标签。**原内容将被覆盖**，请先用空白标签测试。保持贴近直到校验通过，移开后再结束写卡。请勿转发设备码或口令。

## 从旧版升级

请在应用内检查更新。1.0.0 至 1.0.2 用户会看到 1.0.3，旧测试版用户会看到 20261219。安装后均为 1.0.3。若仍提示已是最新，请从上方下载并替换旧应用。

从旧测试版首次升级时，应用会自动清理经校验的旧注册文件和对应的旧钥匙串条目。如需保留原件，请在升级前备份。详见[升级说明](https://github.com/suutaku/MacManager2/releases/tag/v1.0.3)。

安装包使用 John's Team 自签名证书，未经 Apple 公证，不含 Finder 扩展。Apple Silicon 版的文件收发辅助程序要求 macOS 26 或更高版本。Intel 版尚未在 Intel Mac 真机上测试，部分协同功能需要 Apple Silicon 和相应的系统安全配置。

## 登录和授权

- 登录华为账号后即可使用华为分享和文件中转站，试用不限时。
- 多屏协同需要 Level 2 或 Level 3 授权。请在设置的账号页面复制申请码，向签发人申请与当前账号和 Mac 匹配的授权文件，再点击「导入授权文件」。设备仍需完成注册和信任配对。
- 请勿公开分享申请码、授权文件、登录凭据或完整日志。

## 文档

[互操作实现笔记（公开版）](docs/PROTOCOL-NOTES.md) 记录了设备发现、投屏、键鼠、剪贴板与文件传输的实现和已知限制。

## 无法连接设备时

先确认已登录并取得对应授权，再检查本地网络和蓝牙权限。若日志 `~/Library/Application Support/MacManager/softbus-stdio.log` 中出现 `security-policy-mismatch`，请检查 SIP、已认证根卷与 FileVault 是否已启用。

## 说明

- 本软件仅供**学习、技术交流与研究**使用，**严禁用于任何商业用途**。
- 本项目是非官方、非授权的第三方协议兼容实现，与华为技术有限公司及其关联公司没有任何关系。
- 使用本软件产生的一切后果由使用者自行承担。
- 安装包**不包含**华为的应用注册 / 签名材料。
