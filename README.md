# 通途成品仓库

局域网文件共享与加密聊天套件 **通途（Tongtu）** 的公开成品仓库：Windows Win32 原生程序、Android 客户端与 PXE 装机外挂。仓库与成品统一托管在 GitHub，Gitee 仓库已废弃。

- Windows：FTP / HTTP / WebDAV / S3 / TFTP / DLNA 六服务、LocalSend v2.2、SMB 脚本、局域网端到端加密聊天与插件
- Android：本机五项服务、协议客户端、文件同步、加密聊天与插件
- PXE：局域网 UEFI x64 网络装机外挂

## 最新版本

当前版本 **1.0.4**，发行页：[GitHub Release](https://github.com/zqan/tongtu-release/releases/tag/tongtu-1.0.4)。Gitee 仓库已废弃，不再提供下载与版本对比。

| 端 | 主下载（ghproxy 代理直链） | GitHub 原始直链 |
|---|---|---|
| Windows x64 | [tongtu-1.0.4-windows-x64.exe](https://ghproxy.io/https://github.com/zqan/tongtu-release/releases/download/tongtu-1.0.4/tongtu-1.0.4-windows-x64.exe) | [GitHub 直链](https://github.com/zqan/tongtu-release/releases/download/tongtu-1.0.4/tongtu-1.0.4-windows-x64.exe) |
| Android | [tongtu-1.0.4.apk](https://ghproxy.io/https://github.com/zqan/tongtu-release/releases/download/tongtu-1.0.4/tongtu-1.0.4.apk) | [GitHub 直链](https://github.com/zqan/tongtu-release/releases/download/tongtu-1.0.4/tongtu-1.0.4.apk) |
| PXE | [tongtu-1.0.4-pxe.exe](https://ghproxy.io/https://github.com/zqan/tongtu-release/releases/download/tongtu-1.0.4/tongtu-1.0.4-pxe.exe) | [GitHub 直链](https://github.com/zqan/tongtu-release/releases/download/tongtu-1.0.4/tongtu-1.0.4-pxe.exe) |

## 自动更新清单

1.0.4 起版本对比文件在 GitHub 公开升级站 `zqan/xiaogongju` 的 `main` 分支，按工具使用专属文件名：

- Windows：[update-tongtu-win.json（ghproxy 代理）](https://ghproxy.io/https://raw.githubusercontent.com/zqan/xiaogongju/main/update-tongtu-win.json) · [GitHub 原始直链](https://raw.githubusercontent.com/zqan/xiaogongju/main/update-tongtu-win.json)
- Android：[update-tongtu-android.json（ghproxy 代理）](https://ghproxy.io/https://raw.githubusercontent.com/zqan/xiaogongju/main/update-tongtu-android.json) · [GitHub 原始直链](https://raw.githubusercontent.com/zqan/xiaogongju/main/update-tongtu-android.json)
- 客户端先走 `ghproxy.io` 代理的 GitHub raw，失败回退 GitHub raw 直连；清单中的下载地址（`url` / `apk`）统一为 ghproxy.io 代理的 GitHub 成品直链。

本仓根目录 `update-win.json` / `update-android.json` 仅保留兼容 1.0.3 及更早的已安装客户端，每次发版与升级站清单同步更新；新客户端不再读取本仓清单。

Windows 客户端启动后自动检查更新，也可点右上角「检查更新」；Android 客户端在「设备」页底部检查更新，启动后也会静默检查一次。下载完成后均校验大小与 SHA256。

## 校验

发行页同时提供 `.sha256` 文件；Windows 端与 Android 端 `sha256` 与升级站清单和本仓兼容清单一致。
