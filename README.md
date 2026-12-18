# MacManager2

macOS 端华为多屏协同和华为分享的兼容实现。本仓库只提供公开文档和安装包，源码不公开。

## 下载

**[MacManager v1.0.0 正式版](https://github.com/suutaku/MacManager2/releases/tag/v1.0.0)** · 2026 年 12 月 18 日

| Mac 类型 | 安装镜像 | 应用压缩包 | SHA-256 校验文件 |
| --- | --- | --- | --- |
| Apple Silicon | [arm64 DMG](https://github.com/suutaku/MacManager2/releases/download/v1.0.0/MacManager-1.0.0-arm64.dmg) | [arm64 ZIP](https://github.com/suutaku/MacManager2/releases/download/v1.0.0/MacManager-1.0.0-arm64.zip) | [校验文件](https://github.com/suutaku/MacManager2/releases/download/v1.0.0/SHA256SUMS-1.0.0.txt) |
| Intel | [x86_64 DMG](https://github.com/suutaku/MacManager2/releases/download/v1.0.0/MacManager-1.0.0-x86_64.dmg) | [x86_64 ZIP](https://github.com/suutaku/MacManager2/releases/download/v1.0.0/MacManager-1.0.0-x86_64.zip) | [校验文件](https://github.com/suutaku/MacManager2/releases/download/v1.0.0/SHA256SUMS-1.0.0-x86_64.txt) |

[历史版本](https://github.com/suutaku/MacManager2/releases)

本版改善了视频播放时切换窗口和点击投屏画面的流畅度，合并了钥匙串条目，减少重装时重复授权的次数。

**测试版用户请手动升级。** 退出旧版，打开 DMG 或解压 ZIP，将 MacManager.app 拖入「应用程序」并替换旧版。启动后会自动清理已验证的旧版注册文件和对应的旧钥匙串条目。如需保留原件，请在启动前另行备份。详见[升级说明](https://github.com/suutaku/MacManager2/releases/tag/v1.0.0)。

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
