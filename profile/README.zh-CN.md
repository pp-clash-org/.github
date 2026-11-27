<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JasperPengC/pp-clash/main/assets/readme/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/JasperPengC/pp-clash/main/assets/readme/logo-light.svg" width="76" height="76" alt="PP Clash">
  </picture>
</p>

<h1 align="center">PP Clash</h1>

<p align="center"><strong>为桌面与 Android 打造的 mihomo 客户端，连接状态一目了然。</strong></p>
<p align="center"><a href="https://github.com/pp-clash-org/.github/blob/main/profile/README.md">English</a> · <a href="https://github.com/pp-clash-org/.github/blob/main/profile/README.zh-CN.md">简体中文</a></p>

<p align="center">
  <a href="https://github.com/JasperPengC/pp-clash/releases/latest"><img src="https://img.shields.io/github/v/release/JasperPengC/pp-clash?display_name=tag&style=flat-square&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC" alt="最新版本"></a>
  <img src="https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-macOS%20%7C%20Windows%20%7C%20Linux%20%7C%20Android-46505f?style=flat-square" alt="支持 macOS、Windows、Linux 和 Android">
  <a href="https://github.com/JasperPengC/pp-clash/blob/main/LICENSE"><img src="https://img.shields.io/github/license/JasperPengC/pp-clash?style=flat-square" alt="AGPL-3.0-only 许可证"></a>
</p>

<p align="center"><a href="https://github.com/JasperPengC/pp-clash/releases/latest">下载</a> · <a href="https://github.com/JasperPengC/pp-clash">源码</a> · <a href="https://github.com/JasperPengC/pp-clash/blob/main/README.zh-CN.md">使用文档</a> · <a href="https://jasperpengc.github.io/ppclash/">官网</a></p>

> **PP Clash 不提供代理节点或订阅服务。** 请自行准备订阅或配置文件。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JasperPengC/pp-clash/main/assets/readme/showcase-dark.webp">
    <img src="https://raw.githubusercontent.com/JasperPengC/pp-clash/main/assets/readme/showcase-light.webp" width="1120" alt="PP Clash 0.2.4 桌面与 Android 概览，展示 Sub-Store 入口、当前节点和流量曲线">
  </picture>
</p>

<p align="center"><sub>0.2.4 桌面与 Android 界面 · 开发预览界面，使用演示数据与绘制的设备外框。</sub></p>

## 一款客户端，连接多种设备

- **订阅与节点。** 导入订阅或本地配置，比较节点延迟，查看用量与到期时间。
- **订阅组合。** 内置 Sub-Store 服务，支持合并来源、筛选与重命名节点、预览结果，以及应用组合。
- **加密备份。** 将订阅、节点选择、覆写和 Sub-Store 数据备份到自己的 WebDAV 服务器。
- **流量与分流。** 查看活动连接、分流规则、DNS 和运行日志；桌面端使用系统代理与 TUN，Android 使用系统 VPN。
- **桌面与移动操作。** 桌面端有菜单栏快捷面板，Android 使用触控布局，均支持浅色、深色和跟随系统主题。

## 当前版本：0.2.4

提供 macOS Intel / Apple 芯片、Windows x64 / ARM64、Linux x64 / ARM64，以及 Android ARM64 / x86_64 安装包。Android 支持 7.0 及以上的 64 位设备，macOS 需要 13.5 或更高版本。安装包选择与平台验证范围见[项目 README](https://github.com/JasperPengC/pp-clash/blob/main/README.zh-CN.md#下载安装)。

正式 Android 0.2.3 → 0.2.4 覆盖升级已在 x86_64 模拟器验证，订阅和备份设置均保留。Android 更新需要使用相同正式证书签名的安装包。

[下载最新安装包](https://github.com/JasperPengC/pp-clash/releases/latest) · [0.2.4 发布说明](https://github.com/JasperPengC/pp-clash/releases/tag/v0.2.4)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JasperPengC/pp-clash/main/assets/readme/android-dark.webp">
    <img src="https://raw.githubusercontent.com/JasperPengC/pp-clash/main/assets/readme/android-light.webp" width="620" alt="PP Clash 0.2.4 Android 概览与订阅管理，展示连接控制、用量、到期时间及订阅快捷操作">
  </picture>
</p>

<p align="center"><sub>Android 概览与订阅管理 · 开发预览界面，使用演示数据。</sub></p>

## 项目入口

应用源码、问题反馈和正式发布统一维护在 [JasperPengC/pp-clash](https://github.com/JasperPengC/pp-clash)。本组织提供另一个项目展示入口。

[反馈问题或建议](https://github.com/JasperPengC/pp-clash/issues) · [English documentation](https://github.com/JasperPengC/pp-clash/blob/main/README.md) · [第三方组件许可](https://github.com/JasperPengC/pp-clash/blob/main/THIRD_PARTY_NOTICES.md)

代理核心使用 [mihomo](https://github.com/MetaCubeX/mihomo)，应用基于 Tauri、Rust、React 和 TypeScript 构建，采用 [AGPL-3.0-only](https://github.com/JasperPengC/pp-clash/blob/main/LICENSE) 许可证。
