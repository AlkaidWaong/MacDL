---
developerSubmitted: true
urlSlug: "macoscleaner"
title: "【开发者自荐】MacOSCleaner：清理 Mac 缓存、Xcode 与 Docker 数据"
date: "2026-11-30"
description: "MacOSCleaner 是一款适用于 Apple 芯片 Mac 的磁盘清理工具，提供缓存、Xcode 和 Docker 等清理类别，以及应用卸载和空间分析功能。"
quickTake: "MacOSCleaner 把磁盘清理、应用卸载和空间分析放进一个 Mac 界面。个人非商业用途无需付费，安装包未经过 Apple 公证。"
price: "个人非商业用途无需付费"
platform: "macOS 26 或更新版本，仅 Apple 芯片"
officialUrl: "https://alextkdev.github.io/MacOSCleaner/"
heroImage: "/media/macoscleaner/hero.jpg"
sources:
  - name: "MacOSCleaner 官网"
    url: "https://alextkdev.github.io/MacOSCleaner/"
    note: "功能、系统要求和截图"
  - name: "GitHub 仓库"
    url: "https://github.com/AlexTkDev/MacOSCleaner"
    note: "安装说明、源码和许可证"
categories:
  - "系统工具"
tags:
  - "Mac清理"
  - "磁盘清理"
  - "Xcode"
  - "Docker"
  - "独立开发者App"
aliases: []
draft: false
---

MacOSCleaner 是 Aleksandr Tk（AlexTkDev）开发的一款 Mac 磁盘清理工具。它提供缓存、日志、Xcode DerivedData 和 Docker 等清理类别，还能查看磁盘占用、查找重复文件和卸载应用。个人非商业用途无需付费。

本文根据开发者投稿、官网和项目仓库整理，**尚未独立安装或测试清理效果**。功能和文件处理方式以实际版本为准。

> **安装前请注意**：开发者说明安装包使用临时签名（ad-hoc），尚未经过 Apple 公证。macOS 可能阻止首次打开。请先确认下载来源，并根据系统提示决定是否继续。[项目安装说明](https://github.com/AlexTkDev/MacOSCleaner#-quick-download--install)。

## 能清理哪些内容

官网列出 42 个清理类别，涵盖应用及浏览器缓存、日志、Xcode DerivedData、模拟器、软件包管理器缓存和 Docker 数据。对于使用开发工具的用户，可以先扫描，查看各类别占用的空间和候选文件，再决定是否清理。[清理范围](https://alextkdev.github.io/MacOSCleaner/)。

开发者说明，部分需要用户检查的项目默认不选中。清理开发环境前，尤其要确认 Docker 数据、模拟器和构建缓存是否仍在使用。缓存删除后可能需要重新下载或生成。

## 空间分析与应用卸载

除了清理，MacOSCleaner 还提供磁盘空间分析、重复文件查找和应用卸载。空间分析可以逐层查看文件夹占用，重复文件工具提供预览，卸载功能会扫描应用的相关残留。官网称文件默认移入废纸篓，具体处理方式请以应用内提示为准。[功能介绍](https://alextkdev.github.io/MacOSCleaner/)。

卸载关联文件前，检查其中是否有仍需保留的配置或数据。清空废纸篓前也可以再核对一次。

## 系统要求、价格与许可

MacOSCleaner 需要 **macOS 26 或更新版本，以及 Apple 芯片 Mac**，不支持 Intel Mac。界面支持简体中文、繁体中文等 14 种语言。官网下载无需注册，更新检查可在设置中选择。[系统要求与功能](https://alextkdev.github.io/MacOSCleaner/)。

项目源码可在 GitHub 查看。许可证为 **GPLv3 加 Commons Clause、非商业使用及其他附加条件**，个人非商业用途无需付费。商业用途应先阅读完整许可条款并联系开发者确认。[许可证](https://github.com/AlexTkDev/MacOSCleaner/blob/main/LICENSE)。

## 下载与安装

截至 2026 年 11 月 30 日，GitHub 最新发布版本为 **3.0.1**。从官方 Releases 下载 DMG 后，将应用拖入「应用程序」文件夹。[下载最新版 DMG](https://github.com/AlexTkDev/MacOSCleaner/releases/latest/download/MacOSCleaner.dmg) · [查看发布记录](https://github.com/AlexTkDev/MacOSCleaner/releases/latest)。

如果 macOS 提示无法验证应用，项目说明建议先尝试打开一次，再前往「系统设置 → 隐私与安全性」查看「仍要打开」选项。项目也提供终端命令，用于移除该应用的隔离属性：

```bash
xattr -dr com.apple.quarantine /Applications/MacOSCleaner.app
```

此操作会移除下载文件的隔离标记。使用前请确认文件来自官方渠道，并自行判断是否信任开发者。[项目安装说明](https://github.com/AlexTkDev/MacOSCleaner#-quick-download--install)。

封面由开发者提供。[图片来源](https://alextkdev.github.io/MacOSCleaner/static/og-banner.jpg)。
