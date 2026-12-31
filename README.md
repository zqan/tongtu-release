# 通途成品仓库

局域网文件共享与加密聊天套件 **通途（Tongtu）** 的公开成品仓库：Windows Win32 原生程序、Android 客户端与 PXE 装机外挂。GitHub 为主仓库，Gitee 为备用仓库。

- Windows：FTP / HTTP / WebDAV / S3 / TFTP / DLNA 六服务、LocalSend v2.2、SMB 脚本、局域网端到端加密聊天与插件
- Android：本机五项服务、协议客户端、文件同步、加密聊天与插件
- PXE：局域网 UEFI x64 网络装机外挂

## 最新版本

当前版本 **1.0.3**，发行页：[GitHub Release](https://github.com/zqan/tongtu-release/releases/tag/tongtu-1.0.3)（主） / [Gitee Release](https://gitee.com/zqan/tongtu-release/releases/tag/tongtu-1.0.3)（备用）

| 端 | 主下载（ghproxy 代理直链） | GitHub 原始直链 | Gitee 备用 |
|---|---|---|---|
| Windows x64 | [tongtu-1.0.3-windows-x64.exe](https://ghproxy.io/https://github.com/zqan/tongtu-release/releases/download/tongtu-1.0.3/tongtu-1.0.3-windows-x64.exe) | [GitHub 直链](https://github.com/zqan/tongtu-release/releases/download/tongtu-1.0.3/tongtu-1.0.3-windows-x64.exe) | [Gitee](https://gitee.com/zqan/tongtu-release/releases/download/tongtu-1.0.3/tongtu-1.0.3-windows-x64.exe) |
| Android | [tongtu-1.0.3.apk](https://ghproxy.io/https://github.com/zqan/tongtu-release/releases/download/tongtu-1.0.3/tongtu-1.0.3.apk) | [GitHub 直链](https://github.com/zqan/tongtu-release/releases/download/tongtu-1.0.3/tongtu-1.0.3.apk) | [Gitee](https://gitee.com/zqan/tongtu-release/releases/download/tongtu-1.0.3/tongtu-1.0.3.apk) |
| PXE | [tongtu-1.0.3-pxe.exe](https://ghproxy.io/https://github.com/zqan/tongtu-release/releases/download/tongtu-1.0.3/tongtu-1.0.3-pxe.exe) | [GitHub 直链](https://github.com/zqan/tongtu-release/releases/download/tongtu-1.0.3/tongtu-1.0.3-pxe.exe) | [Gitee](https://gitee.com/zqan/tongtu-release/releases/download/tongtu-1.0.3/tongtu-1.0.3-pxe.exe) |

## 自动更新清单

客户端读取的版本对比文件在仓库根目录：

- Windows：[update-win.json](https://gitee.com/zqan/tongtu-release/raw/master/update-win.json)（Gitee raw，主读取地址）
- Android：[update-android.json](https://gitee.com/zqan/tongtu-release/raw/master/update-android.json)（Gitee raw，主读取地址）
- 清单中的下载 `url` 为 ghproxy.io 代理的 GitHub 成品直链，并保留 `github_url` 原始直链与 `gitee_url` 备用直链。

Windows 客户端启动后自动检查更新，也可点右上角「检查更新」；Android 客户端在「设备」页底部检查更新，启动后也会静默检查一次。下载完成后均校验大小与 SHA256。

## 校验

发行页同时提供 `.sha256` 文件；Windows 端 `ftpd.exe` 的 SHA256 与 `update-win.json` 中的 `sha256` 一致，Android 端 APK 同理。
