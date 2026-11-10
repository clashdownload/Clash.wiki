# FlClash 下载：官方 Releases 安装包与架构选择

FlClash 的安装包在 GitHub Releases 发布，项目官网是作者的 GitHub Pages（chen08209.github.io/FlClash），不是其他同名域名。README 列出 Android、Windows 10+、macOS 12+、Linux。

<img alt="FlClash" src="https://github.com/user-attachments/assets/0ff85302-bb04-4bba-bf79-5482e3489a8a" />

## v0.9.3 发布文件对照

2026-11-06（太平洋时间）查看项目 GitHub Releases 时的最新正式发布为 v0.9.3。版本会更新，下载时以发布页上的实际文件为准。

| 系统 / 架构 | 文件 |
|---|---|
| Windows | `windows-amd64-setup.exe` / `windows-amd64.zip`；`windows-arm64-setup.exe` / `windows-arm64.zip` |
| macOS | `macos-amd64.dmg`（Intel）、`macos-arm64.dmg`（Apple 芯片） |
| Linux | amd64 与 arm64 各有 `AppImage`、`deb`、`rpm` |
| Android | `android-arm64-v8a.apk`、`android-armeabi-v7a.apk`、`android-x86_64.apk`（本版本未见通用包） |
| 校验 | `SHA256SUMS` |

发布页：[FlClash GitHub Releases](https://github.com/chen08209/FlClash/releases)

## 怎么选

- **Windows**：`amd64` 用于常见的 Intel / AMD 电脑，`arm64` 用于 ARM 设备（README 举例为骁龙设备）；`setup.exe` 是安装版，`.zip` 是解压即用版。
- **macOS**：README 写明提供 Apple 芯片和 Intel 两种 dmg：Intel 选 `macos-amd64.dmg`，Apple 芯片选 `macos-arm64.dmg`。README 还给出 Homebrew 安装方式，命令以 README 为准。
- **Linux**：amd64 和 arm64 各有 AppImage、deb、rpm。README 说明 deb 包会自动安装托盘依赖；AppImage 和 rpm 需要先安装 `libayatana-appindicator`。
- **Android**：分 arm64-v8a、armeabi-v7a、x86_64 三个 APK，本版本没有通用包；README 写明大多数手机选 arm64-v8a。README 另提供 F-Droid 仓库渠道。

## 校验与来源

Release 附带 `SHA256SUMS` 文件，列有各安装包的 SHA-256 值，可以用系统自带的校验工具对照。

## 装好之后

各平台订阅和设置需要分别导入。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![FlClash 界面截图 1](https://github.com/user-attachments/assets/7bd041a0-98f4-41eb-b2c2-afe28c507457)

![FlClash 界面截图 2](https://github.com/user-attachments/assets/810778d9-f756-4752-a88c-f9cf102e224e)

![FlClash 界面截图 3](https://github.com/user-attachments/assets/fd580118-8234-4267-86cd-bbc23f9b1242)

![FlClash 界面截图 4](https://github.com/user-attachments/assets/528f02a6-f902-440b-88b6-daf0e23564ca)

![FlClash 界面截图 5](https://github.com/user-attachments/assets/9d09827f-e26e-4172-806b-2590dd8b1824)

![FlClash 界面截图 6](https://github.com/user-attachments/assets/b88c0a52-b541-4d6d-8012-f9e276aa3a02)

## 官方来源

- [FlClash GitHub 项目](https://github.com/chen08209/FlClash)
- [FlClash GitHub Releases](https://github.com/chen08209/FlClash/releases)
- [FlClash 项目官网（GitHub Pages）](https://chen08209.github.io/FlClash)
- [FlClash README](https://github.com/chen08209/FlClash#readme)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [getflclash.org 的 FlClash 下载页](https://getflclash.org/flclash-download/)：第三方站点，非项目官方。
- [getflclash.org 首页](https://getflclash.org/?utm_source=github&utm_medium=clashdownload)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [Clash Verge Rev 下载与包型](Clash-Verge-Rev)
- [Bettbox 下载与包型](Bettbox)
- [Clash Meta for Android APK 选择](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashdownload-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashdownload-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashdownload-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashdownload-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashdownload-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
