---
developerSubmitted: true
urlSlug: "diskfox"
title: "【开发者自荐】DiskFox：追踪 Mac 磁盘空间是什么时候被占满的"
date: "2026-12-15"
description: "DiskFox 比较 Mac 的历次磁盘扫描，显示哪些内容变大、何时开始增长，以及可能的原因，也能拆解部分系统数据。"
quickTake: "如果 Mac 每隔几天就少掉一截空间，DiskFox 的价值在于把历次变化留下来，让你先查增长来源，再决定要不要清理。"
price: "US$10.99 一次性购买；14 天免费试用，无需绑卡"
platform: "macOS 14 及以上，支持 Apple 芯片和 Intel"
officialUrl: "https://diskfox.app/"
heroImage: "/media/diskfox/hero.webp"
sources:
  - name: "DiskFox 官网"
    url: "https://diskfox.app/"
    note: "系统要求、试用、价格和权限"
  - name: "DiskFox 存储追踪指南"
    url: "https://diskfox.app/guides/track-storage-changes-on-mac"
    note: "扫描基线、历史记录和归因方式"
  - name: "DiskFox 系统数据说明"
    url: "https://diskfox.app/mac-system-data"
    note: "系统数据的分类与测量限制"
categories:
  - "系统工具"
tags:
  - "磁盘分析"
  - "存储监控"
  - "系统数据"
  - "独立开发者App"
aliases: []
draft: false
---

周五还有 30 GB，周一只剩 8 GB。打开 macOS 的「储存空间」，只看见「系统数据」变大了。这时最难回答的是，这几天究竟发生了什么。英国独立开发者 Krishan Assi 做的 DiskFox 会保留历次扫描的结果，让你回头看哪些目录长大了、变化发生在哪两次扫描之间，以及可能与什么有关。

## 先留一次基线，再看什么反复长回来

第一次扫描可以用来认识当前的磁盘，也会留下后续比较的基线。假如你怀疑 Xcode 在吃空间，可以先在更新前扫描一次，装完模拟器运行时、跑几天项目后再扫一次。如果变化集中在运行时目录，你就有理由先检查哪些版本还用得上。DiskFox 会区分直接测到的增长和根据时间、位置推断的可能原因。两件事碰巧发生在同一天，仍然需要回到目录或应用里核实。[DiskFox 存储追踪指南](https://diskfox.app/guides/track-storage-changes-on-mac)。

这也是我认为最适合用它的场景。缓存清掉几天又涨回来时，把下一次扫描留到空间开始变少的时候，看看是否又是同一个目录在增长。你才能判断该调整应用设置、整理旧数据，还是给正在用的工具留出更多磁盘空间。如果只想腾出几个 GB 来装更新，先看当前的大文件和可清理项通常更直接。

## 「系统数据」拆开看，才能决定下一步

DiskFox 会尽量把「系统数据」拆成能辨认的项目，例如应用缓存、Spotlight 索引、交换文件和本地快照。部分项目受 macOS 权限和系统接口限制，可能只能看到快照的数量与日期，或者看到大小未知。完整磁盘访问也是可选的，开启后能检查更多受保护的目录。[DiskFox 系统数据说明](https://diskfox.app/mac-system-data) · [官网权限说明](https://diskfox.app/)。

这个拆分有用，是因为同样占去十几 GB，处置方式可能完全不同。确认是已不用的开发工具数据，可以去对应工具里整理。看到备份快照，则可以先了解快照何时产生、系统会如何回收，再决定是否干预。DiskFox 也提供大文件、重复文件和清理建议，需要用户确认后才会执行清理。

## 与 BuhoCleaner、Mole 怎么选

已经知道要删旧应用或清缓存，可以从 [BuhoCleaner](/article/buhocleaner) 的卸载和清理入口开始。想在同一处做磁盘分析、清理和查看实时状态，可以看 [Mole](/article/mole)。如果问题反复出现，最想知道「上次清完以后，是哪一项又长回来了」，DiskFox 的跨次扫描记录更贴近这个问题。

DiskFox 需要 **macOS 14 或更新版本**，支持 Apple 芯片和 Intel Mac。个人版官网标价 **US$10.99 买断**，可用于两台 Mac，提供 **14 天免费试用，无需绑卡**。试用时可以先保留一份基线，等一次应用更新或一轮日常工作后再比较。封面来自官网演示模式，画面中的存储数字为示例数据。[官网套餐与试用](https://diskfox.app/#pricing) · [官方下载](https://diskfox.app/download)。
