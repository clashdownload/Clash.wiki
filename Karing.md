# Karing 下载：官方渠道与安装包选择

Karing 的官网是 karing.app，官方 FAQ 写明官方下载渠道只有 App Store 和 GitHub Releases（KaringX/karing），没有上架 Google Play。getkaring.org 不是项目指向的官网。官方列出 Windows 10+（64 位）、Android 8+、Linux 64 位、iOS 15+、macOS 12+、tvOS 17+。

<img alt="Karing" src="https://github.com/user-attachments/assets/b9b0fea7-fd54-413d-b520-bebb5031781d" />

## v1.2.25.2802 发布文件对照

2026-11-06（太平洋时间）查看项目 GitHub Releases 时的最新正式发布为 v1.2.25.2802。版本会更新，下载时以发布页上的实际文件为准。

| 系统 / 架构 | 文件 |
|---|---|
| Windows x64 | `windows_x64.exe`、`windows_x64.zip` |
| macOS | `macos_universal.dmg`、`macos_universal.pkg`（通用包） |
| Linux amd64 | `AppImage`、`deb`、`rpm` |
| Android | `android_arm64-v8a.apk`、`android_armeabi-v7a.apk`、`android_arm.apk` |
| iOS / tvOS | GitHub Releases 中没有对应文件，渠道以官网为准 |

发布页：[Karing GitHub Releases](https://github.com/KaringX/karing/releases)

## 怎么选

Karing 与 Clash Mi 出自同一团队，安装包命名方式相同，但两者内核不同：Karing 基于 sing-box 分支，Clash Mi 基于 Mihomo。先确认下的是哪一个。

| 你的设备 | 选哪个文件 | 安装前要确认的 |
|---|---|---|
| Windows | `windows_x64.exe`（安装版）或 `.zip`（解压版） | 官方要求 Windows 10+ 64 位，没有 ARM64 包 |
| Mac（Intel 或 Apple 芯片） | `macos_universal.dmg` 或 `.pkg` | macOS 12+ |
| Linux | `linux_amd64` 的 AppImage / deb / rpm | 官方写明当前 DEB 需 glibc ≥2.38 |
| Android 手机 | `android_arm64-v8a.apk`（多数手机），老设备用 `armeabi-v7a` 或 `arm` | Android 8+ |
| iPhone / Apple TV | Releases 中没有文件 | 通过 App Store 获取，iOS 15+、tvOS 17+ |

## 校验与来源

该 Release 没有附带校验文件，核对的重点是来源：KaringX/karing 或 karing.app。

## 装好之后

导入订阅和连接步骤见官方入门；官方说明 Karing 可导入 Clash 订阅，但并非兼容全部 Mihomo 扩展。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Karing 界面截图 1](https://github.com/user-attachments/assets/de3d3351-3320-4f78-86dd-b018820e2cd1)

![Karing 界面截图 2](https://github.com/user-attachments/assets/bc1884bb-315c-4488-a321-7c0126463c32)

![Karing 界面截图 3](https://github.com/user-attachments/assets/fbf2104b-1ca2-443c-a98b-ffdb47f39c8e)

![Karing 界面截图 4](https://github.com/user-attachments/assets/9860f093-338b-45bd-91cb-6caf2cddd43b)

![Karing 界面截图 5](https://github.com/user-attachments/assets/52cb916e-204a-4139-96c1-4a254f96126d)

## 官方来源

- [Karing GitHub 项目](https://github.com/KaringX/karing)
- [Karing GitHub Releases](https://github.com/KaringX/karing/releases)
- [Karing 官网](https://karing.app)
- [Karing 官方入门](https://karing.app/en/quickstart/)
- [Karing 官方 FAQ](https://karing.app/en/faq/)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [getkaring.org 的 Karing 下载页](https://getkaring.org/karing-download/)：第三方站点，非项目官方。
- [getkaring.org 首页](https://getkaring.org/?utm_source=github&utm_medium=clashdownload)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Mi 下载与包型](Clash-Mi)
- [v2rayN 下载与包型](v2rayN)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashdownload-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashdownload-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashdownload-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashdownload-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashdownload-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
