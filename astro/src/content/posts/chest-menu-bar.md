---
urlSlug: "chest-menu-bar"
title: "Chest for Mac：免费菜单栏管理工具，与 Ice、Barbee 怎么选"
date: "2026-11-30"
description: "Chest 是一款免费开源的 macOS 菜单栏管理工具，支持隐藏图标和抽屉收纳。了解系统要求、权限、使用限制，以及与 Ice、Barbee 和 Tuck 的区别。"
quickTake: "Chest 使用 macOS 的菜单栏开关隐藏图标，也能把常用程度较低的图标放进抽屉。它免费开源，需要 macOS 27 或更新版本。"
price: "免费开源（MIT）"
platform: "macOS 27 或更新版本"
officialUrl: "https://chest.boringbar.app/"
heroImage: "/media/chest/hero.png"
sources:
  - name: "Chest 官网"
    url: "https://chest.boringbar.app/"
    note: "功能、系统要求、权限及下载"
  - name: "Chest GitHub 仓库"
    url: "https://github.com/boringbar/chest"
    note: "源码、许可证和版本"
  - name: "Ice GitHub 仓库"
    url: "https://github.com/jordanbaird/Ice"
    note: "Ice 功能及系统要求"
categories:
  - "系统工具"
tags:
  - "菜单栏管理"
  - "mac菜单栏管理工具"
  - "免费软件"
aliases: []
draft: false
---

Chest 是 boringBar 团队推出的免费开源 Mac 菜单栏管理工具。它可以隐藏暂时用不到的图标，也能把部分图标放进菜单栏下方的抽屉，需要时再点开。Chest 要求 **macOS 27 Golden Gate 或更新版本**。[Chest 官网](https://chest.boringbar.app/)。

本文根据官网和项目资料整理，**尚未独立安装或进行横向实测**。以下功能、权限和限制以开发者说明为准。

## 隐藏图标，或放进抽屉

Chest 在菜单栏放置一个圆点。按住 Command，将图标拖到圆点左侧，就可以隐藏该图标。点击圆点时，隐藏的图标会回到菜单栏原来的位置；应用本身继续运行。

对于偶尔要点开、又不想一直放在菜单栏里的图标，可以按住 Command 把它拖到圆点下方出现的抽屉。点击圆点后，抽屉会展开，点击抽屉内的图标即可打开对应菜单。官网说明抽屉会按每行十个图标换行。[操作演示](https://chest.boringbar.app/)。

Chest 使用 macOS「菜单栏」设置中的「允许在菜单栏中显示」开关管理图标。开发者表示，Ice 使用的宽分隔符隐藏方式受到 macOS 27 的变化影响。Chest 不会读取 Ice 原有设置，从 Ice 切换时需要重新整理图标。[Chest 常见问题](https://chest.boringbar.app/#faq)。

## Chest、Ice、Barbee 和 Tuck 怎么选

| 工具 | 适合关注的需求 | 选择前确认 |
| --- | --- | --- |
| Chest | macOS 27 上免费隐藏图标，并用抽屉集中打开。 | 需要 macOS 27，按应用隐藏，同一应用的多个图标会一起隐藏。 |
| [Ice](/article/ice-for-mac) | 免费开源管理菜单栏，关注隐藏、搜索和外观设置。 | 先核对当前版本与系统的兼容性。 |
| [Barbee](/article/barbee) | 关注图标隐藏和菜单栏外观自定义。 | 在 App Store 核对当前版本、价格及 macOS 兼容性。 |
| [Tuck](/article/desktop-goods) | 希望通过分隔线或快捷键展开和隐藏图标。 | 属于 Desktop Goods 单独付费工具，官网标注支持 macOS 14–27。 |

如果已经升级到 macOS 27，Chest 的抽屉和系统开关值得先试。还在使用 macOS 14–26 时，需要选择支持当前系统的工具。想用菜单栏搜索或调整外观，可以继续查看 Ice 和 Barbee 的功能说明。[Ice 项目](https://github.com/jordanbaird/Ice) · [Tuck 官网](https://desktopgoods.app/apps/tuck)。

## 权限与使用限制

首次设置时，Chest 需要**辅助功能权限**，用于查找菜单栏图标并从抽屉打开菜单。它还会请求用户分别选择两个受保护文件，用于读取和修改菜单栏显示设置及图标顺序。官网称不需要完整磁盘访问权限。[权限说明](https://chest.boringbar.app/#faq)。

Wi-Fi、声音、蓝牙等多数系统图标可以放进抽屉。官网说明 Time Machine、VPN 和电池图标暂不支持，时钟和控制中心始终保留在菜单栏。同一应用如果显示多个图标，Chest 会一起隐藏，不能单独选择其中一个。

正常退出 Chest 时，隐藏的图标会回到菜单栏。如果应用强制退出或崩溃，图标可能保持隐藏，可以重新打开 Chest，或在「系统设置 → 菜单栏」中重新打开。

## 下载与安装

Chest 使用 MIT 许可证，免费下载。截至 2026 年 11 月 30 日，官网提供 **0.2.6** 版本。可以从官网下载安装，也可以用 Homebrew：

```bash
brew tap boringbar/chest
brew install --cask chest
```

安装后按提示授予所需权限，再用 Command 拖动图标。开发者称应用会检查更新，并在安装更新前询问。[官方下载](https://chest.boringbar.app/) · [GitHub 仓库](https://github.com/boringbar/chest)。

封面为 Chest 官方界面截图。[图片来源](https://chest.boringbar.app/images/hero.png)。
