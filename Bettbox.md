# Bettbox 下载：官方 Releases 安装包与 Compatible 包选择

Bettbox 的安装包在 GitHub Releases（appshubcc/Bettbox）发布。README 列出 Windows 8.1+（x64 / arm64）、macOS 12+（Intel / Apple 芯片）、Linux Kernel 5.4+、Android 8+ 和 Android TV。getbettbox.org 本次未能证实是项目官方站点。

<img alt="Bettbox" src="https://github.com/user-attachments/assets/e33d4b1d-9ddc-4e22-ade6-6840cdb2c1ac" />

## v1.19.7 发布文件对照

2026-11-06（太平洋时间）查看项目 GitHub Releases 时的最新正式发布为 v1.19.7。版本会更新，下载时以发布页上的实际文件为准。

| 系统 / 架构 | 文件 |
|---|---|
| Windows | `windows-amd64-setup.exe`、`windows-arm64-setup.exe`，以及 `windows-amd64-compatible-setup.exe` / `-compatible-portable.zip` |
| macOS | `macos-amd64.dmg`（Intel）、`macos-arm64.dmg`（Apple 芯片） |
| Linux | amd64 与 amd64-compatible 各有 `AppImage`、`deb`、`rpm`；arm64 有 `deb` |
| Android | `android-arm64-v8a.apk`、`android-armeabi-v7a.apk`、`android-x86_64.apk`、`android-universal.apk` |

发布页：[Bettbox GitHub Releases](https://github.com/appshubcc/Bettbox/releases)

## 怎么选

- **Windows**：`amd64-setup.exe`、`arm64-setup.exe`，另有 `amd64-compatible` 的安装版和便携版。
- **Linux**：amd64 与 amd64-compatible 各有 AppImage、deb、rpm；arm64 只有 deb。
- **Compatible 包怎么选**：README 说明 Compatible 版本是为旧硬件准备的，要根据 CPU 支持的指令集来选。新电脑选普通包；普通包在较老的电脑上无法运行时，再换 Compatible 包。
- **macOS**：Intel 选 `macos-amd64.dmg`，Apple 芯片选 `macos-arm64.dmg`。README 写明首次安装可以右键点按应用选择“打开”，或在“系统设置 → 隐私与安全性”中点按“仍要打开”。
- **Android**：arm64-v8a、armeabi-v7a、x86_64 和 universal；不确定时选 universal。

## 校验与来源

该 Release 没有附带校验文件。README 称 Windows 版使用 OV 代码签名证书，并有安全方面的说明；这些是项目方自述，本 Wiki 没有独立验证。

## 装好之后

安装后的 TUN 授权和订阅问题，见 README“常见问题”。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Bettbox 界面截图 1](https://github.com/user-attachments/assets/32847cea-8da1-4cfe-85e3-e9197b20a5d2)

![Bettbox 界面截图 2](https://github.com/user-attachments/assets/737374ed-1e2d-4a3c-8c20-e0f84f3dedc4)

![Bettbox 界面截图 3](https://github.com/user-attachments/assets/e8829f8d-5ff4-4a32-939e-a77f0636d275)

![Bettbox 界面截图 4](https://github.com/user-attachments/assets/964a0c4e-1a10-4581-99d8-33d7f611aa3f)

![Bettbox 界面截图 5](https://github.com/user-attachments/assets/77f69a43-d828-4128-8f1c-61676d885e2d)

![Bettbox 界面截图 6](https://github.com/user-attachments/assets/a5f05dec-82c2-4e66-a617-b52eddb998b9)

![Bettbox 界面截图 7](https://github.com/user-attachments/assets/2b8b7ee5-d7d7-4391-b5a9-b2662a5627bf)

## 官方来源

- [Bettbox GitHub 项目](https://github.com/appshubcc/Bettbox)
- [Bettbox GitHub Releases](https://github.com/appshubcc/Bettbox/releases)
- [Bettbox README](https://raw.githubusercontent.com/appshubcc/Bettbox/main/README.md)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [getbettbox.org 的 Bettbox 下载页](https://getbettbox.org/bettbox-download/)：第三方站点，非项目官方。
- [getbettbox.org 首页](https://getbettbox.org/?utm_source=github&utm_medium=clashdownload)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [FlClash 下载与包型](FlClash)
- [Clash Mi 下载与包型](Clash-Mi)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashdownload-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashdownload-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashdownload-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashdownload-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashdownload-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
