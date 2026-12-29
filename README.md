# Lutgo Mobile · iOS & Android 双端内测分发

**简体中文** | [English](README_EN.md)

**相机直连传图 & 硬件级 16-bit 线性 RAW 实时显影 App**（纯本地离线运行，零上传、无账号、无广告）。

- 🌐 **双端下载落地页**：https://hearts-ace.github.io/lutgo-mobile/
- 🍎 **iOS TestFlight 公开内测（`0.1.0 (2)`）**：https://testflight.apple.com/join/dzdsN6Gp
- ▶️ **Android Google Play 封闭式内测**：[① 加入测试群组](https://groups.google.com/g/lutgo-mobile-testers) → [② 成为测试人员](https://play.google.com/apps/testing/com.lutgo.lutgo) → [③ Google Play 下载](https://play.google.com/store/apps/details?id=com.lutgo.lutgo)
- 🤖 **Android 内测版下载（蓝奏云高速）**：https://wwayb.lanzouw.com/s/lutgo （密码：`1111`）
- 📦 **Android 备用下载（GitHub Releases）**：[最新版 Release 与 APK 下载](https://github.com/Hearts-Ace/lutgo-mobile/releases/latest)
- 📖 **常见问题与连接指南**：[support.html](https://hearts-ace.github.io/lutgo-mobile/support.html)
- 🔒 **隐私政策**：[privacy.html](https://hearts-ace.github.io/lutgo-mobile/privacy.html)

---

## 🍎 iOS 内测安装（TestFlight）

> 系统要求：iPhone / iPad · iOS 17.0 及以上

1. 在 App Store 安装苹果官方 **[TestFlight](https://apps.apple.com/app/testflight/id899247664)**。
2. 用 iPhone Safari 打开内测链接：**[https://testflight.apple.com/join/dzdsN6Gp](https://testflight.apple.com/join/dzdsN6Gp)**。
3. 点击「接受 / 安装」即可体验最新版 Lutgo Mobile（当前内测版：`0.1.0 (2)`）。

---

## 🤖 Android 内测安装

> 系统要求：Android 8.0 及以上（适配主流国产与海外手机/平板，无需 Google Play 服务亦可直装）

### 方式一：Google Play 封闭式内测（海外 / 有 Google Play 环境推荐）

1. **① 加入测试群组**：打开 **[https://groups.google.com/g/lutgo-mobile-testers](https://groups.google.com/g/lutgo-mobile-testers)** 并点击「加入群组」。
2. **② 成为测试人员**：打开 **[https://play.google.com/apps/testing/com.lutgo.lutgo](https://play.google.com/apps/testing/com.lutgo.lutgo)**，点击「成为测试人员（Become a tester）」。
3. **③ Google Play 下载**：前往 **[https://play.google.com/store/apps/details?id=com.lutgo.lutgo](https://play.google.com/store/apps/details?id=com.lutgo.lutgo)** 安装并自动获取后续更新。

> 提示：请确保浏览器与手机 Google Play 商店登录**同一个 Gmail 账号**；如设备此前装过本地签名 APK，切换至 Google Play 版本前请先卸载旧版（已导出到相册的成片不受影响）；保持安装 14 天即可助力 Lutgo Mobile 正式上架 Google Play！

### 方式二：APK 直装（国内高速 / 无 Google Play 环境推荐）

1. **首选（国内高速）**：在系统浏览器打开蓝奏云链接 **[https://wwayb.lanzouw.com/s/lutgo](https://wwayb.lanzouw.com/s/lutgo)**，输入密码 **`1111`** 下载（微信内请点右上角「在浏览器中打开」）。
2. **备用（GitHub Release）**：前往 **[GitHub Releases 最新版页面](https://github.com/Hearts-Ace/lutgo-mobile/releases/latest)** 直接下载最新 APK 并查看更新说明与 SHA-256 校验值。
3. 点击下载后的 APK 安装包完成安装；系统提示时允许「安装未知应用」即可。
4. 支持索尼与富士双品牌相机联机（USB-C OTG、扫码连热点、蓝牙唤醒、索尼 SSH 访问认证、无线 FTP 边拍边传）及本地 10-bit `.HIF` / `.ARW` / `.RAF` / `.DNG` 实时显影。

---

## 💬 加入微信测试群（LutGo 测试群）

欢迎扫码进群反馈相机机型、连接体验、滤镜效果与 Bug，新版本更新与二维码续期也会第一时间同步：

<p align="center">
  <img src="assets/wechat-group-qr.jpg" alt="LutGo 测试群微信二维码" width="320" />
</p>

> 提示：微信群二维码 7 天内有效（当前有效至 1 月 1 日），如已过期请在本仓库刷新获取最新二维码，或发邮件至 `zhaoyp997@gmail.com`。

---

## ✨ 核心特性

- **索尼 & 富士双品牌相机联机**：支持索尼 Alpha 相机 USB-C 直连选片 / PC Remote、扫码一键连 Wi-Fi、蓝牙唤醒（支持 A7M5 / A7R V / A7 IV 4.0+ 等机型 SSH 访问认证）及无线 FTP 边拍边传；新增**富士相机联机兼容**（蓝牙唤醒、Wi-Fi / USB-C 联机及 `.RAF` 原片解析）；支持可选的前台边拍边传 GPS 地理标记（默认关闭，可在设置中开关）。
- **16-bit 线性 RAW 管线 & 机内外观 1:1 还原**：完整还原相机 RAW 显影管线，内置多光源联合校准与跨机身色彩对齐，自动读取并 1:1 还原「索尼创意外观 / 机内自定义 LUT」（支持 **0%–100% 滤镜强度**平滑过渡）与「富士胶片模拟」，支持实时预览与切换。
- **光学辉光、胶片颗粒与完整显影工作流**：内置物理光学辉光（黑柔、光晕、电影拉丝鬼影、多轴夫琅禾费星芒）与银盐胶片颗粒；支持四通道交互式色调曲线（亮度/红/绿/蓝）、8 色 HSL、交互式裁切与 8 种比例、图库星标/状态筛选与批量参数同步/导出/重置。
- **原生 10-bit 4:2:2 `.HIF` 解码 & 高画质多格式直出**：支持 `.ARW` / `.RAF` / `.DNG` 与 10-bit 4:2:2 `.HIF` 原生解码，升级高画质真 `4:4:4` JPEG 与双轨离线 HEIF / PNG 导出（保留完整 EXIF），支持 **简体中文 / 繁體中文 / English / 日本語** 实时切换。
- **纯本地离线处理**：所有 RAW 解码、调色与导出均在设备端本地完成，不上传任何照片与隐私数据。
