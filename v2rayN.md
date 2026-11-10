# v2rayN 下载：官方 Releases 包型、架构与签名文件

v2rayN 在 GitHub Releases（2dust/v2rayN）发布 Windows、Linux、macOS 安装包。官方 Wiki《发布文件介绍》写明发布包内含 Xray、sing-box、mihomo 部分核心，zip 为免安装包；系统要求为 Windows 10+、macOS 13.6+，Linux 列出 Debian 12+、Ubuntu 22.04+、Fedora 36+、Red Hat 9+。v2rayn.org 不是已核实的官方站点。

<img alt="v2rayN" src="https://github.com/user-attachments/assets/d15b1752-daac-4e0b-a035-48bf4965e896" />

## 7.25.6 发布文件对照

2026-11-06（太平洋时间）查看项目 GitHub Releases 时的最新正式发布为 7.25.6。版本会更新，下载时以发布页上的实际文件为准。

| 系统 / 架构 | 文件 |
|---|---|
| Windows | `windows-64`、`windows-86`、`windows-arm64` 三种架构；`.zip` 为 WPF 界面，`-desktop.zip` 为 Avalonia UI 界面（官方《发布文件介绍》） |
| macOS | `macos-64`、`macos-arm64`，各有 `.dmg` 与 `.zip` |
| Linux | `linux-64` / `arm64` / `loong64` / `riscv64` 的 `.deb`，`linux-64` / `arm64` 的 `.zip`，`linux-rhel-*` 的 `.rpm` |
| 校验 | 每个文件附 `.sig` GPG 签名，另有 `v2rayN-public-key.asc` 公钥；README 给出了公钥指纹 |

发布页：[v2rayN GitHub Releases](https://github.com/2dust/v2rayN/releases)

## 怎么选

- **Windows**：`windows-64`（x64）、`windows-86`（32 位）、`windows-arm64`。官方说明 `windows-64.zip` 使用 WPF 界面，`-desktop.zip` 使用 Avalonia UI 界面；两种都可以。
- **macOS**：`macos-64`（Intel）、`macos-arm64`（Apple 芯片），各有 `.dmg` 和 `.zip`。
- **Linux**：deb 有 64 / arm64 / loong64 / riscv64；Red Hat 系 rpm 用 `linux-rhel-*`（64 / arm64 / loong64 / riscv64）；另有 64 / arm64 的 zip。
- README 的平台表列出：Windows x64 / x86 / arm64，Linux x64 / arm64 / riscv64 / loong64，macOS x64 / arm64。

## 校验与来源

每个文件都附带 `.sig` GPG 签名，发布页提供 `v2rayN-public-key.asc` 公钥，README 的“GPG 签名校验”部分给出公钥指纹和校验方法，按 README 操作即可。

## 装好之后

macOS：官方《发布文件介绍》说明 dmg 未签名，打开时可能提示“已损坏”，并给出了处理方法。按官方 Wiki 处理前，先确认文件来自官方 Releases 且签名校验通过；Apple 的说明是，“已损坏”也可能表示软件被修改。订阅和系统代理的设置见官方 Wiki。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![v2rayN 界面截图 1](https://github.com/user-attachments/assets/8b447497-0377-48c1-b2ed-1dac5aaefb87)

![v2rayN 界面截图 2](https://github.com/user-attachments/assets/8bb3481c-6385-4d6e-80e3-e03dd5c12552)

![v2rayN 界面截图 3](https://github.com/user-attachments/assets/10aadf3f-d0b7-4957-aec8-cee994aff093)

![v2rayN 界面截图 4](https://github.com/user-attachments/assets/d49f9fa8-60a5-477c-a247-c2060daded6f)

![v2rayN 界面截图 5](https://github.com/user-attachments/assets/0b93d465-b509-4bee-a4e3-625c449bfac7)

![v2rayN 界面截图 6](https://github.com/user-attachments/assets/709c2fc1-74f9-48a1-a509-b9e3b9ea3bcb)

![v2rayN 界面截图 7](https://github.com/user-attachments/assets/714fb0f2-dcbd-4656-a747-4ad8b28fad6e)

![v2rayN 界面截图 8](https://github.com/user-attachments/assets/9889be93-a22c-4303-b46b-9770b8352826)

## 官方来源

- [v2rayN GitHub 项目](https://github.com/2dust/v2rayN)
- [v2rayN GitHub Releases](https://github.com/2dust/v2rayN/releases)
- [v2rayN 官方 Wiki：发布包说明](https://github.com/2dust/v2rayN/wiki/Release-files-introduction)
- [v2rayN 官方 Wiki：订阅说明](https://github.com/2dust/v2rayN/wiki/Description-of-subscription)
- [v2rayN 官方 Wiki：系统代理与路由](https://github.com/2dust/v2rayN/wiki/Description-of-system-proxy-routing)
- [v2rayN 官方 Wiki：FAQ](https://github.com/2dust/v2rayN/wiki/Faq)
- [v2rayN 官方 Wiki：支持的核心列表](https://github.com/2dust/v2rayN/wiki/List-of-supported-cores)
- [v2rayN README（含“GPG 签名校验”与公钥指纹）](https://github.com/2dust/v2rayN#readme)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [v2rayn.org 的 v2rayN 下载页](https://v2rayn.org/v2rayn-download/)：第三方站点，非项目官方。
- [v2rayn.org 首页](https://v2rayn.org/?utm_source=github&utm_medium=clashdownload)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [v2rayNG APK 选择](v2rayNG)
- [Karing 下载与包型](Karing)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashdownload-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashdownload-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashdownload-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashdownload-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashdownload-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
