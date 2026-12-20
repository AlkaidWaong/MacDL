---
urlSlug: "bartender-alternatives-mac"
title: "Bartender 平替怎么选？Mac 自带设置、Thaw、Ice 和 Barbee"
seoTitle: "Bartender 平替推荐｜macOS 26／27 菜单栏工具怎么选"
date: "2026-12-16"
description: "Bartender 平替怎么选？比较 macOS 自带菜单栏设置、Thaw、Ice 和 Barbee。参考 macOS 27.2.1 公开实测，核对图标折叠、展开后点击、重开保留布局和权限。"
heroImage: "/media/bartender-alternatives-mac/hero.jpg"
quickTake: "只想让几个图标从菜单栏消失，先改系统设置。需要平时折叠、要用时还能点开，在 macOS 27 可以先试 Thaw。依赖 Bartender 的触发器或双屏布局，换之前把常用规则逐条验证。"
categories: ["系统工具"]
tags: ["平替软件", "菜单栏管理", "Bartender"]
draft: false
---

如果你只是想把蓝牙、天气或几款很少点的 App 图标移出菜单栏，先打开「系统设置 → 菜单栏」。如果你隔一会儿还要点开其中一个图标，才需要找能**折叠后再展开**的工具。macOS 27 上，免费路线可以先试 Thaw。原版 Ice 有公开的兼容性问题，Barbee 则适合想要中文界面和外观设置、愿意用试用期确认兼容性的人。 [Apple 菜单栏设置](https://support.apple.com/zh-cn/guide/mac-help/mchlad96d366/27/mac/27) · [Thaw 版本表](https://www.getthaw.app/docs/thaw/versions) · [Ice 问题记录](https://github.com/jordanbaird/Ice/issues/996) · [Barbee 商店页](https://apps.apple.com/cn/app/id1548711022?mt=12)

## 先看同一台 Mac 上做过的测试

下面的动作结果来自 Quartz 在 **2026 年 12 月 8–9 日**公布的横评。设备运行 **macOS 27.2.1（26B131）**，接一台 4K 外屏，没有刘海。每次只运行一款管理工具，使用同一组三个第三方图标和 Wi-Fi。最后一步是退出再打开 App。这个测试可以回答布局能否在 App 重开后保留。Mac 重启、睡眠唤醒、双屏切换都超出这份记录。Quartz 同时开发竞品 Tuck，以下结果保留其测试条件和版本。 [Quartz 测试原文与方法](https://usetuck.com/best-mac-menu-bar-manager-macos-27/)

| 方案 | 折叠第三方图标 | 折叠 Wi-Fi | 展开后能打开原菜单 | App 重开后保留 |
| --- | --- | --- | --- | --- |
| macOS 自带菜单栏设置 | 可关闭指定 App 的图标 | 可从菜单栏移除 | 从系统设置重新勾选 | 此横评未测试 |
| Thaw 3.0.0-rc.2 | 成功 | 成功 | 成功 | 成功 |
| Bartender 7.3.0 | 成功 | 成功 | 成功 | 成功 |
| Ice 0.11.13-dev.2 | 未能折叠 | 未能折叠 | 无折叠结果 | 无折叠结果 |
| Barbee 5.0 | 未纳入横评 | 未纳入横评 | 未纳入横评 | 未纳入横评 |

Ice 当时只授予了辅助功能，未给屏幕录制。Bartender 在该次测试中接受了两项权限和菜单栏布局文件访问。厂商文档另说明，Bartender 可在关闭屏幕录制时改用 App 图标，至于上表的每项结果能否原样复现，横评没有另测。 [Quartz 实测结果](https://usetuck.com/best-mac-menu-bar-manager-macos-27/#results) · [Bartender 官方说明](https://www.macbartender.com/)

## 只想关掉几个图标，先用 macOS 自带设置

打开「系统设置 → 菜单栏」。Wi-Fi、蓝牙一类系统图标可以在「菜单栏控制」里单独调整；第三方图标则到「允许在菜单栏显示」里关掉。像声音、显示器这一类项目，还可按系统提供的选项设为「启用时显示」。先关一两个平常不点的图标，再看看菜单栏空间够不够。 [Apple 菜单栏设置](https://support.apple.com/zh-cn/guide/mac-help/mchlad96d366/27/mac/27)

这里最容易弄混的是**关掉入口**和**暂时把入口收起来**。比如你平时从控制中心开蓝牙，移出菜单栏几乎不影响用法。要是你每天都要点剪贴板工具的状态菜单，把图标关掉以后就得换入口。需要保留原菜单时，往下试折叠工具。 [Apple 自定义菜单栏说明](https://support.apple.com/en-ie/guide/mac-help/mchl4af84660/27/mac/27)

## 平常收起来、用时能点，macOS 27 先试 Thaw

Thaw 的版本要跟系统走。**macOS 27 用 Thaw 3，macOS 26 用 Thaw 2。** 上表的公开测试用的是 3.0.0-rc.2，12 月 15 日发布的 3.0.1 是更新的正式版。表中的成功记录对应候选版，正式版可按后面的检查步骤复核。 [Thaw 官方版本表](https://www.getthaw.app/docs/thaw/versions) · [Thaw 更新记录](https://www.getthaw.app/changelog)

![Quartz 测试 Thaw 时隐藏前的菜单栏，放大右侧的 Wi-Fi 图标](/media/bartender-alternatives-mac/thaw-before.webp)

*图一：公开实测的隐藏前截图。右侧可见 Wi-Fi 图标。本文裁切了右侧区域以便阅读。* [截图来源](https://usetuck.com/best-mac-menu-bar-manager-macos-27/#thaw)

![同一公开测试中 Thaw 隐藏 Wi-Fi 后的菜单栏](/media/bartender-alternatives-mac/thaw-after.webp)

*图二：Wi-Fi 已移入隐藏区。测试方退出 Thaw 后发现 Wi-Fi 回来了，但位置有变化。换工具前可以记一下常用图标的顺序。* [截图与退出后的记录](https://usetuck.com/best-mac-menu-bar-manager-macos-27/#thaw)

Thaw 需要辅助功能来移动菜单栏项目。Thaw 3 还会请求访问系统保存布局的特定文件。屏幕录制可选，关闭时，Thaw Bar 和搜索会用 App 图标代替实时预览。只需要藏起来再点开的话，先按这个程度验证自己是否能辨认图标。 [Thaw 权限说明](https://www.getthaw.app/docs/thaw/permissions)

## 已经在用 Ice，先确认系统版本

Ice 的布局面板把图标分成常驻、隐藏和始终隐藏三组。这套操作适合已经熟悉 Ice、当前系统上使用正常的人。如果准备升到 macOS 27，先查官方发布页。原版的 0.11.13-dev.2 在发布页标为 Tahoe 测试版，项目也有 macOS 27 下无法折叠的报告。 [Ice 发布页](https://github.com/jordanbaird/Ice/releases) · [macOS 27 问题记录](https://github.com/jordanbaird/Ice/issues/996)

![Ice 官网的布局编辑器，把菜单栏图标分成常驻、隐藏和始终隐藏三组](/media/bartender-alternatives-mac/ice-layout.webp)

*截图说明：三条蓝色区域分别是常驻、隐藏和始终隐藏。此图来自官网，用于说明布局，不代表 macOS 27 下的兼容性。* [Ice 官网截图](https://icemenubar.app/)

![Quartz 在 macOS 27.2.1 上点击 Ice 后，测试图标仍显示在菜单栏](/media/bartender-alternatives-mac/ice-test.webp)

*截图说明：这是 Quartz 在只开启辅助功能时记录的结果。点击 Ice 后，尝试收起的图标仍然可见。* [截图来源](https://usetuck.com/best-mac-menu-bar-manager-macos-27/#ice)

如果装上后能看到 Ice 的点，却点了什么都没收起来，先看版本和对应的兼容记录。Quartz 在 27.2.1 上用原版测试时就遇到了这一幕。相同系统上，优先试有明确版本分支的 Thaw，或先用系统设置留出空间。 [Ice 同机结果](https://usetuck.com/best-mac-menu-bar-manager-macos-27/#ice)

## 想要中文设置和外观选项，再试 Barbee

Barbee 的商店页列出图标分组、缩短间距、自定义图标和配置同步。商店版本 5.0 的更新记录提到重构改善新版 macOS 兼容性。商店没有给出上表那样的逐项结果，公开反馈也有差异，尤其是升级后图标能否正常折叠和显示。重点先试自己每天会点的两个图标，确认折叠、重新展开和点击都过关，再考虑内购。商店列出年度订阅与一次性选项，价格以当地商店为准。 [Barbee 商店与版本记录](https://apps.apple.com/cn/app/id1548711022?mt=12) · [macOS 27 用户反馈](https://www.reddit.com/r/MacOS/comments/1wlonfm/anyone_having_issues_with_barbee_on_macos_27/)

![Barbee 商店截图，菜单栏布局分为显示、隐藏和始终隐藏区域](/media/bartender-alternatives-mac/barbee-layout.webp)

*截图说明：这是开发者展示的布局编辑界面。试用时先放一枚常用图标进隐藏区，再从菜单栏把它叫出来，确认能打开原菜单。* [Barbee 商店截图](https://apps.apple.com/us/app/barbee-hide-menu-bar-items/id1548711022?mt=12)

## 哪些 Bartender 用户可以先不换

如果每台屏幕都用不同的预设，或者你已经设好了「拔电源时显示电池」「开会时显示麦克风」这类触发器，就先列出实际会用的两三条。第三方工具能藏图标，只完成了第一项。Bartender 7.3.0 的发布说明也明确提到连接或断开显示器时的处理改进。用 Bartender 6 的人还可以先查 7.1 起提供的旧预设导入。官方提醒，升级到 macOS 27 时仍有部分菜单栏项目无法迁移。 [Bartender 功能](https://www.macbartender.com/) · [Bartender 发布说明](https://www.macbartender.com/Bartender7/release_notes/)

![Quartz 在 macOS 27.2.1 上重开 Bartender 7 后的菜单栏](/media/bartender-alternatives-mac/bartender-test.webp)

*截图说明：Bartender 重开后保留了折叠状态，菜单栏仍有省略号入口。截图来自 Quartz 的外屏测试。* [Bartender 测试与截图](https://usetuck.com/best-mac-menu-bar-manager-macos-27/#bartender)

## 换之前用五个动作验收

1. **先记顺序。** 记下当前常驻图标、隐藏图标和自动规则。一次只开一款菜单栏工具，免得两个 App 同时移动图标。
2. **藏同一组图标。** 选一个常用第三方图标、一个偶尔用的第三方图标，再选一个你确实想折叠的系统图标。若系统设置已关闭某 App 的菜单栏显示，先恢复显示再测折叠。
3. **展开后点开原菜单。** 看得到图标后还要点一次。比如打开同步工具的状态菜单，确认能查看进度。
4. **退出再打开。** 看哪些图标仍留在原组，再退出工具确认需要的入口能找回来。要验证开机恢复时，另做一次重启检查。
5. **用平时的桌面。** 在笔记本屏幕和外接屏各做一遍。常用 App 的左侧菜单较长时也试一次，确认右侧还留得出入口。

如果做完第二步就解决了问题，系统设置已经够用。如果你需要第三步，先在目标系统上试 Thaw。最后一步还有触发器和多台屏幕的规则要保留，就先让 Bartender 留着，等替代工具逐项通过再迁走。

继续阅读 [Mac 分屏、菜单栏与外接屏指南](/article/mac-window-menu-display-2026)、[Ice 单品介绍](/article/ice-for-mac) 和 [Barbee 单品介绍](/article/barbee)。更多对比见 [平替软件专题](/tag/平替软件)。
