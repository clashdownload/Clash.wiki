# v2rayNG 下载：官方 APK、F-Droid 构建与签名文件

v2rayNG 在 GitHub Releases（2dust/v2rayNG）发布 Android APK。官方 Wiki 的 Android 发布文件说明区分了 arm64-v8a、armeabi-v7a、x86、x86_64、universal 和 F-Droid 包。

<img alt="v2rayNG" src="https://github.com/user-attachments/assets/923a82e0-3b09-415d-8610-46109599e950" />

## 2.3.15 发布文件对照

2026-11-06（太平洋时间）查看项目 GitHub Releases 时的最新正式发布为 2.3.15。版本会更新，下载时以发布页上的实际文件为准。

| 系统 / 架构 | 文件 |
|---|---|
| Android 普通包 | `v2rayNG_2.3.15_arm64-v8a.apk`、`armeabi-v7a`、`x86`、`x86_64`、`universal` |
| Android F-Droid 构建 | 同样五种架构，文件名带 `-fdroid`；官方说明与标准版只是包名不同 |
| 校验 | 每个 APK 附 `.sig`（PGP 签名），另有 `v2rayN-public-key.asc` 公钥 |

发布页：[v2rayNG GitHub Releases](https://github.com/2dust/v2rayNG/releases)

## 怎么选

- 官方说明 arm64-v8a 是大多数手机的首选；不确定时选 `universal`。
- 普通包和 `-fdroid` 包各有五种架构；官方说明两者只是包名不同。
- 最低 Android 版本：README 只有徽章，没有正文说明，本页不把徽章当作版本要求。

## 校验与来源

每个 APK 都附带 `.sig` PGP 签名，并提供 `v2rayN-public-key.asc` 公钥；官方说明发布页还列有 SHA-256 值。校验方法见官方 Wiki。

## 装好之后

它使用分享链接类订阅，不是 Clash 客户端。

## 界面截图

以下截图对应的软件版本没有逐张核对，实际界面以你安装的版本为准。

![v2rayNG 界面截图 1](https://github.com/user-attachments/assets/06f241d0-e223-4a92-b04d-4e9fc1ae28cd)

![v2rayNG 界面截图 2](https://github.com/user-attachments/assets/bd3493a4-a92c-4a08-8db3-c847041f708c)

![v2rayNG 界面截图 3](https://github.com/user-attachments/assets/2b43ea6b-1d89-4a11-a70a-12916bd3296f)

![v2rayNG 界面截图 4](https://github.com/user-attachments/assets/41432f85-b79a-4dd8-9f10-0b2a1ae7a049)

![v2rayNG 界面截图 5](https://github.com/user-attachments/assets/6bf666bc-838c-44b5-9e29-64c4a71bb7b5)

![v2rayNG 界面截图 6](https://github.com/user-attachments/assets/4974701d-1245-4b7b-a1c7-2bf77074d01d)

![v2rayNG 界面截图 7](https://github.com/user-attachments/assets/357a4bfd-892e-484e-996d-d78cf5354d75)

## 官方来源

- [v2rayNG GitHub 项目](https://github.com/2dust/v2rayNG)
- [v2rayNG GitHub Releases](https://github.com/2dust/v2rayNG/releases)
- [v2rayNG README](https://raw.githubusercontent.com/2dust/v2rayNG/master/README.md)
- [v2rayNG 官方 Wiki：Android 发布包说明](https://github.com/2dust/v2rayNG/wiki/Release-files-introduction-for-Android)

## 第三方介绍站（非官方）

下列站点未能从项目官方资料中确认官方身份；这不代表它们不可用或有害，但安装包请以上方官方发布页为准。

- [v2rayng.org 的 v2rayNG 下载页](https://v2rayng.org/v2rayng-download/)：第三方站点，非项目官方。

## 相关页面

- [返回 Wiki 首页](Home)
- [v2rayN 下载与包型](v2rayN)
- [Clash Meta for Android APK 选择](Clash-Meta-For-Android)
- [Surfboard APK 选择](Surfboard)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashdownload-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashdownload-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashdownload-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashdownload-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashdownload-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
