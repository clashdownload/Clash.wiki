# Clash Verge Rev 下载：官方 Releases 安装包与架构选择

Clash Verge Rev 的安装包由项目在 GitHub Releases 发布，覆盖 Windows、macOS 和 Linux，没有 Android 或 iOS 版本。README 写明 macOS 需 11 或更高版本。README 的架构列表（含 Windows x86）与近期 Release 实际提供的文件不一致，选包以你要安装的那个版本的发布页为准。

<img alt="Clash Verge Rev" src="https://github.com/user-attachments/assets/adb5774a-5a0a-4b40-942a-d5a4704b8db8" />

## v2.5.10 发布文件对照

2026-11-06（太平洋时间）查看项目 GitHub Releases 时的最新正式发布为 v2.5.10。版本会更新，下载时以发布页上的实际文件为准。

| 系统 / 架构 | 文件 |
|---|---|
| Windows x64 | `Clash.Verge_2.5.10_x64-setup.exe`；内置 WebView2 的 `Clash.Verge_2.5.10_x64_fixed_webview2-setup.exe` |
| Windows ARM64 | `Clash.Verge_2.5.10_arm64-setup.exe`；`Clash.Verge_2.5.10_arm64_fixed_webview2-setup.exe` |
| macOS Intel | `Clash.Verge_2.5.10_x64.dmg` |
| macOS Apple 芯片 | `Clash.Verge_2.5.10_aarch64.dmg` |
| Linux DEB | `amd64.deb`（x86_64）、`arm64.deb`、`armhf.deb`（32 位 ARM） |
| Linux RPM | `x86_64.rpm`、`aarch64.rpm`、`armhfp.rpm` |

发布页：[Clash Verge Rev GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases)

## 怎么选

- **Windows**：大多数电脑选 `x64-setup.exe`；搭载 ARM 处理器的 Windows 设备选 `arm64-setup.exe`。可以在“设置 > 系统 > 关于”的“设备规格”里查看系统类型（[Microsoft 支持](https://support.microsoft.com/zh-cn/windows/628bec99-476a-2c13-5296-9dd081cdd808)）。官方 Windows FAQ 指出，“此应用无法在你的电脑上运行”几乎都是下错了架构，例如在 x64 电脑上装了 arm64 包。
- **WebView2**：界面依赖系统的 WebView2。官方 FAQ 说明，系统里的 WebView2 被卸载或禁用时托盘可能无响应，建议恢复它，或改用文件名带 `fixed_webview2` 的安装包。
- **macOS**：Intel 机型选 `x64.dmg`，Apple 芯片机型选 `aarch64.dmg`。在苹果菜单 >“关于本机”中，Apple 芯片机型显示“芯片”，Intel 机型显示“处理器”（[Apple 支持](https://support.apple.com/zh-cn/116943)）。
- **Linux**：Debian / Ubuntu 系选 `.deb`，Fedora / openSUSE 系选 `.rpm`；再按 `uname -m`（[手册](https://man7.org/linux/man-pages/man1/uname.1.html)）显示的硬件名选择 `x86_64`/`amd64`、`aarch64`/`arm64` 或 32 位 ARM（`armhf`/`armhfp`）。
- **Stable 与 AutoBuild**：README 区分正式版和滚动构建版，日常使用选正式版。

## 校验与来源

下载页地址应属于 `github.com/clash-verge-rev/clash-verge-rev`。Release 中还有 `.app.tar.gz`、`.sig` 和 `latest.json` 等文件，官方资料本次未说明它们的用途，手动安装只需选上面的安装包。

## 装好之后

装好之后的订阅导入、系统代理与 TUN 的区别，见官方快速入门和订阅文档。如果关闭客户端后无法上网，官方 FAQ 给出的处理位置是 Windows“设置 > 网络和 Internet > 代理 > 手动设置代理”，关闭“使用代理服务器”。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![Clash Verge Rev 界面截图 1](https://github.com/user-attachments/assets/2209ede2-b391-4e84-b899-105079e9de50)

![Clash Verge Rev 界面截图 2](https://github.com/user-attachments/assets/ccce7a63-f9a5-4854-b0d9-50602db5f52c)

![Clash Verge Rev 界面截图 3](https://github.com/user-attachments/assets/c33d142b-2308-4f12-a7e5-4826170125b3)

![Clash Verge Rev 界面截图 4](https://github.com/user-attachments/assets/784e6f67-39aa-4724-8c16-d626194e751a)

![Clash Verge Rev 界面截图 5](https://github.com/user-attachments/assets/e84c6b08-6594-448a-8902-9d35e37ae44f)

## 官方来源

- [Clash Verge Rev GitHub 项目与 README](https://github.com/clash-verge-rev/clash-verge-rev)
- [Clash Verge Rev GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases)
- [Clash Verge Rev 官方文档：快速入门](https://www.clashverge.dev/guide/quickstart.html)
- [Clash Verge Rev 官方文档：订阅](https://www.clashverge.dev/guide/profile.html)
- [Clash Verge Rev 官方 Windows 常见问题](https://clash-verge-rev.github.io/faq/windows.html)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [clashvergerev.org 的 Clash Verge Rev 下载页](https://clashvergerev.org/clash-verge-rev-download/)：第三方站点，非项目官方。
- [clashvergerev.org 首页](https://clashvergerev.org/?utm_source=github&utm_medium=clashdownload)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [原版 Clash Verge 历史版本与迁移](Clash-Verge)
- [Clash Nyanpasu 下载与包型](Clash-Nyanpasu)
- [Sparkle 下载与包型](Sparkle)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashdownload-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashdownload-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashdownload-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashdownload-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashdownload-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
