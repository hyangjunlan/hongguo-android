# 短剧播放器 Android 竖屏手机版

非官方第三方 Android 客户端：参考 yangbin1322/hongguo-player，基于开源项目 N3urda/hongguoTV（GPL-3.0）的播放/解密后端，界面重写为竖屏手机版。

## 下载

到本仓库 **Releases** 下载最新版 hongguotv-kotlin-<版本>-android6.apk（通用包，Android 6.0+）。也可在 App 内「我的 → 检查更新」检查新版。

## 自动更新

App 启动后会自动检查本仓库的 GitHub Release（eleases/latest/download/update.json），发现新版会弹出提示，下载并校验签名后交给系统安装；本机收藏与观看历史保留。

## 发布规则

- Release Tag：kotlin-v<版本>，必须发布（非草稿/预发布）
- 附件：update.json + hongguotv-kotlin-<版本>-android6.apk
- update.json 中 pk.name、pk.size、pk.sha256 必须与实际 APK 一致，ersionCode 必须递增
- 必须用同一签名密钥构建，否则无法覆盖安装

## 声明

仅供个人技术研究与学习交流，非官方客户端，与红果短剧及其运营主体无关；内容版权归权利人所有。