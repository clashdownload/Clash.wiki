# Clash 客户端下载指南：官方发布页与安装包架构对照

这个 Wiki 不是任何客户端的官方网站，也不提供安装包，只整理各客户端官方发布页的位置，以及发布文件分别对应哪种系统和架构。下表依据 2026-11-06（太平洋时间）查看到的各项目 GitHub Releases 最新正式发布；版本会更新，下载前请以发布页上的实际文件为准。

## 先确认你的系统和架构

- **Windows**：右键点按“开始”，选择“设置”>“系统”>“关于”，在“设备规格”中查看处理器和系统类型（[Microsoft 支持](https://support.microsoft.com/zh-cn/windows/628bec99-476a-2c13-5296-9dd081cdd808)）。64 位 Intel / AMD 处理器对应文件名里的 `x64` / `amd64` / `64`，ARM 处理器对应 `arm64`。
- **macOS**：苹果菜单 >“关于本机”。Apple 芯片的 Mac 显示“芯片”，Intel 的 Mac 显示“处理器”（[Apple 支持](https://support.apple.com/zh-cn/116943)）。Apple 芯片一般选 `arm64` / `aarch64`，Intel 选 `x64` / `amd64`；但个别项目没有说明文件名与芯片的对应关系（例如 V2rayU），见各自页面。文件名带 `universal` 的是通用包，例如 Clash Mi 的 README 写明 macOS 版支持 Intel 和 Apple 芯片。
- **Linux**：终端运行 `uname -m`，显示硬件名（[uname 手册](https://man7.org/linux/man-pages/man1/uname.1.html)）：`x86_64` 对应 amd64 / x86_64，`aarch64` 对应 arm64 / aarch64。Debian / Ubuntu 系用 `.deb`，Fedora / Red Hat 系用 `.rpm`。
- 命名参考：Clash Nyanpasu 的官方安装文档说明，`x64`、`amd64`、`x86_64` 指 64 位 Intel / AMD 版本，`ARM64`、`aarch64` 指 64 位 Arm 版本（[安装文档](https://nyanpasu.org/tutorial/install)）。
- **Android**：FlClash README 和 v2rayNG 官方 Wiki 都写明大多数手机用 `arm64-v8a`；不确定时，如果该版本提供 `universal` 就选它。

## 各客户端发布文件对照

| 客户端 | 官方发布页 | Windows | macOS | Linux | Android |
|---|---|---|---|---|---|
| [Clash Verge Rev](Clash-Verge-Rev) | clash-verge-rev/clash-verge-rev | x64、ARM64（含 fixed_webview2） | Intel、Apple 芯片 | deb / rpm：x86_64、ARM64、32 位 ARM | — |
| [Clash Nyanpasu](Clash-Nyanpasu) | libnyanpasu/clash-nyanpasu | x64、ARM64（含 fixed-webview、便携版） | Intel、Apple 芯片 | AppImage / deb / rpm | — |
| [Sparkle](Sparkle) | xishang0128/sparkle | x64、ARM64 | Intel、Apple 芯片（pkg，macOS 13+） | deb / rpm / pkg.tar.zst，含 loong64 | — |
| [FlClash](FlClash) | chen08209/FlClash | amd64、arm64 | Intel、Apple 芯片 | amd64、arm64 | arm64-v8a、armeabi-v7a、x86_64 |
| [Bettbox](Bettbox) | appshubcc/Bettbox | amd64、arm64、amd64-compatible | Intel、Apple 芯片 | amd64、amd64-compatible、arm64 | 含 universal |
| [Clash Mi](Clash-Mi) | KaringX/clashmi（官网 clashmi.app） | x64 | universal | amd64 | arm64-v8a、armeabi-v7a、arm |
| [Karing](Karing) | KaringX/karing（官网 karing.app） | x64 | universal | amd64 | arm64-v8a、armeabi-v7a、arm |
| [v2rayN](v2rayN) | 2dust/v2rayN | 64、86、arm64（各有 WPF 与 Avalonia 界面包） | Intel、Apple 芯片 | 64、arm64、loong64、riscv64 | — |
| [ClashX Meta](ClashX-Meta) | MetaCubeX/ClashX.Meta | — | 单个 zip，未标注架构 | — | — |
| [V2rayU](V2rayU) | yanue/V2rayU | — | `64`、`arm64` 两个 dmg，未说明各对应哪种芯片 | — | — |
| [Clash Meta for Android](Clash-Meta-For-Android) | MetaCubeX/ClashMetaForAndroid | — | — | — | 四种架构 + universal |
| [v2rayNG](v2rayNG) | 2dust/v2rayNG | — | — | — | 五种架构（含 universal），另有 F-Droid 构建 |
| [Surfboard](Surfboard) | getsurfboard/surfboard | — | — | — | 五种架构（含 universal） |

iOS：Clash Mi 和 Karing 支持 iOS，但 GitHub Releases 中没有 iOS 文件。Clash Mi 官网下载页列出 App Store 和 TestFlight；Karing 官方 FAQ 写明官方渠道是 App Store 和 GitHub Releases。

## 校验文件和签名

- FlClash 提供 `SHA256SUMS`；Clash Nyanpasu 的 Linux deb / rpm 附带 `.sha256`。
- v2rayN 和 v2rayNG 的每个文件都附带 `.sig` 签名，并提供 `v2rayN-public-key.asc` 公钥；v2rayN README 的“GPG 签名校验”部分给出了公钥指纹和校验方法。
- 其他项目没有单独的校验文件时，核对的重点是下载地址是否就是项目自己的发布页。

安全软件告警时，先确认文件来源与发布页一致，再决定是否使用。本 Wiki 不建议直接关闭安全软件或把文件加入白名单。

## 旧客户端的下载情况

| 客户端 | 情况 | 建议的替代 |
|---|---|---|
| [Clash Verge](Clash-Verge) | 原仓库已归档为只读，最后一个 Release v1.3.8 仍可下载 | Clash Verge Rev |
| [Clash for Windows](Clash-for-Windows) | 原仓库与 Releases 本次无法打开，没有可核对的官方文件 | Clash Verge Rev |
| [Clash for Android](Clash-for-Android) | 原项目与 Releases 本次无法打开 | Clash Meta for Android |
| [ClashX](ClashX) | 原仓库与 Releases 本次无法打开 | ClashX Meta |

## 关于同名的第三方网站

很多客户端都有与产品同名的 `.org` 等网站。除非项目 README 或官方文档明确指向它（例如 Clash Mi 的 clashmi.app、Karing 的 karing.app、Surfboard 的 getsurfboard.com、FlClash 的 GitHub Pages），本 Wiki 都把它们标为第三方站点。各客户端页面列出了这类链接，并逐一标注。

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashdownload-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashdownload-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashdownload-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashdownload-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashdownload-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
