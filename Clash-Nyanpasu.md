# Clash Nyanpasu 下载：官方 Releases 安装包与 WebView 版本选择

Clash Nyanpasu 在 GitHub Releases（libnyanpasu/clash-nyanpasu）发布 Windows、macOS、Linux 安装包。官方安装文档写明系统要求为 Windows 10+、macOS 12.6+、Linux glibc ≥2.39，并说明 1.6.x 及更早版本已归档、不再受支持。clashnyanpasu.org 不是已核实的官方站点。

<img alt="Clash Nyanpasu" src="https://github.com/user-attachments/assets/23d5473d-9576-45a4-ab59-6a6d693eed25" />

## v2.0.1 发布文件对照

2026-11-06（太平洋时间）查看项目 GitHub Releases 时的最新正式发布为 v2.0.1。版本会更新，下载时以发布页上的实际文件为准。

| 系统 / 架构 | 文件 |
|---|---|
| Windows | `x64-setup.exe`、`arm64-setup.exe`；`fixed-webview-x64-setup.exe` / `fixed-webview-arm64-setup.exe`；另有 `portable.zip` |
| macOS | `Clash.Nyanpasu_2.0.1_x64.dmg`（Intel）、`Clash.Nyanpasu_2.0.1_aarch64.dmg`（Apple 芯片） |
| Linux | `amd64.AppImage`、`amd64.deb`、`arm64.deb`、`x86_64.rpm`、`aarch64.rpm`；deb / rpm 附 `.sha256` |

发布页：[Clash Nyanpasu GitHub Releases](https://github.com/libnyanpasu/clash-nyanpasu/releases)

## 怎么选

官方安装文档说明了架构命名：`x64`、`amd64`、`x86_64` 指 64 位 Intel / AMD 版本；`ARM64`、`aarch64` 指 64 位 Arm 版本，包括 Apple 芯片（[安装文档](https://nyanpasu.org/tutorial/install)）。

- **Windows 安装版**：`x64-setup.exe` 或 `arm64-setup.exe` 使用 WebView2 引导程序；文件名带 `fixed-webview` 的安装包自带 WebView2 运行时。
- **Windows 便携版**：x86_64 / aarch64 的 `portable.zip`。文档说明普通便携版不含 WebView2，配置和数据保存在应用旁边，并且无法在应用内更新。
- **macOS**：Intel 选 `x64.dmg`，Apple 芯片选 `aarch64.dmg`。
- **Linux**：`amd64.AppImage`、`amd64.deb`、`arm64.deb`、`x86_64.rpm`、`aarch64.rpm`；系统的 glibc 需不低于 2.39，不确定时查看发行版的版本说明。
- Release 中还有 `updater.exe`、`nsis.zip`、`.sig`、`symbols.7z` 等文件，官方资料本次未逐一说明它们的用途，手动安装只需选上面列出的包。

## 校验与来源

Linux 的 deb / rpm 附带同名 `.sha256` 文件，可以和下载文件的 SHA-256 值对照。

## 装好之后

当前 2.0 版本的流程与 1.x 不同，安装后按官方安装文档操作。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Clash Nyanpasu 界面截图 1](https://github.com/user-attachments/assets/8aac5e23-36de-4a8b-b53c-d01b2ab17004)

![Clash Nyanpasu 界面截图 2](https://github.com/user-attachments/assets/672f907e-bbf1-4088-957f-0e4db02b9f64)

![Clash Nyanpasu 界面截图 3](https://github.com/user-attachments/assets/5ec0cfaa-89a1-48bd-87f7-8ba14a9ed597)

![Clash Nyanpasu 界面截图 4](https://github.com/user-attachments/assets/c94b6f66-bbab-44d8-a62a-16f6b2cfdcaa)

![Clash Nyanpasu 界面截图 5](https://github.com/user-attachments/assets/d9f06bad-2212-41de-9b6f-6b3cdde28472)

## 官方来源

- [Clash Nyanpasu GitHub 项目](https://github.com/libnyanpasu/clash-nyanpasu)
- [Clash Nyanpasu GitHub Releases](https://github.com/libnyanpasu/clash-nyanpasu/releases)
- [Clash Nyanpasu 官方文档](https://nyanpasu.org)
- [Clash Nyanpasu 官方安装文档](https://nyanpasu.org/tutorial/install)
- [Clash Nyanpasu 官方配置与订阅文档](https://nyanpasu.org/tutorial/profiles-and-subscriptions/)
- [Clash Nyanpasu 官方排障文档](https://nyanpasu.org/tutorial/troubleshooting/)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [clashnyanpasu.org 的 Clash Nyanpasu 下载页](https://clashnyanpasu.org/clash-nyanpasu-download/)：第三方站点，非项目官方。
- [clashnyanpasu.org 首页](https://clashnyanpasu.org/?utm_source=github&utm_medium=clashdownload)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Verge Rev 下载与包型](Clash-Verge-Rev)
- [Sparkle 下载与包型](Sparkle)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashdownload-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashdownload-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashdownload-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashdownload-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashdownload-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
