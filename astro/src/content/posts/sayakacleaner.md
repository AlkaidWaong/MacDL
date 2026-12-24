---
developerSubmitted: true
urlSlug: "sayakacleaner"
title: "【开发者自荐】SayakaCleaner：先查看缓存和构建产物，再整理 Mac 磁盘"
seoTitle: "SayakaCleaner 介绍：Mac 磁盘清理、Xcode 缓存与空间分析"
date: "2026-12-23"
description: "SayakaCleaner 是独立开发者 Genjux 制作的 Mac 清理工具，可扫描缓存、安装包和开发构建产物，并查看文件夹占用。了解清理方式、系统要求及定价。"
quickTake: "想知道缓存、旧安装包和开发产物占了多少空间，可以先用 SayakaCleaner 扫描。清理前逐项检查，特别留意 Xcode 数据和废纸篓里的内容。"
price: "扫描与浏览免费；14 天完整功能试用，个人授权 US$8.99 一次性购买"
platform: "当前官网列出的 2.5 版需要 macOS 27 或更新版本及 Apple 芯片"
officialUrl: "https://genjux.app/SayakaCleaner/"
heroImage: "/media/sayakacleaner/clean.jpg"
sources:
  - name: "SayakaCleaner 官网"
    url: "https://genjux.app/SayakaCleaner/"
    note: "功能、截图、价格和系统要求"
  - name: "SayakaCleaner 2.5.0 发布说明"
    url: "https://github.com/PetrGuan/SayakaCleaner-releases/releases/tag/v2.5.0"
    note: "试用期及授权变化"
categories: ["系统工具"]
tags: ["磁盘清理", "系统工具", "独立开发者App"]
draft: false
---

Mac 提示储存空间不足时，下载文件夹里的旧安装包、应用缓存和开发项目的构建产物，可能分散在好几个地方。SayakaCleaner 是独立开发者 Genjux 制作的原生 Mac 工具，提供清理列表、应用管理和空间分析，方便你先看各项占用，再决定处理哪些内容。

## 先扫描，再检查要清理的项目

SayakaCleaner 的 Clean 页面可以扫描应用缓存、下载目录中的安装包、Xcode 构建数据、项目构建产物，以及部分 AI 编程工具的日志和缓存。扫描本身只读取和展示结果。官网说明，清理列表会预先勾选推荐项目，你可以取消勾选，再确认要移入废纸篓的内容。 [SayakaCleaner 官网](https://genjux.app/SayakaCleaner/)

![SayakaCleaner 官网展示的清理列表与分类](/media/sayakacleaner/clean.jpg)

*官网演示画面使用示例数据。清理前可展开分类，核对名称、大小和勾选状态。* [截图来源](https://genjux.app/SayakaCleaner/)

开发者尤其可以留意 Xcode 构建数据和项目产物。能重新生成的文件被清理后，下次构建可能需要更多时间。遇到不熟悉的目录，先保留并回到对应项目确认。官网表示，近期 Xcode 构建数据等部分项目会另行询问，未作答时会保留。

## 找大文件夹、整理应用

Space 页面把选定文件夹画成大小不同的方块，也提供按大小排列的列表。比如想弄清楚个人目录为什么越来越大，可以先从占用最大的文件夹逐层点进去，再到访达确认具体文件。Apps 页面则按磁盘占用列出应用，并提供卸载应用及查看相关残留的入口。 [SayakaCleaner 功能介绍](https://genjux.app/SayakaCleaner/)

![SayakaCleaner 官网展示的磁盘空间方块图](/media/sayakacleaner/space.jpg)

*方块大小反映占用空间，适合先定位大目录。图中内容是官网示例。* [截图来源](https://genjux.app/SayakaCleaner/)

官网说明，Clean、Apps、Space 中确认处理的项目通常先移到废纸篓，清空前可以恢复。**清空废纸篓会同时处理其中其他内容**。删除 Xcode 模拟器或运行时属于永久操作，也需要单独确认。清理前检查操作提示，涉及项目文件和备份时先确认已有可用副本。

## 价格、权限与安装要求

截至 2026 年 12 月 23 日，官网列出的 SayakaCleaner 2.5 需要 **macOS 27 或更新版本，以及 Apple 芯片**。官网称安装包经过 Apple Developer ID 签名和公证，界面支持简体中文、英语和日语。 [官网下载与系统要求](https://genjux.app/SayakaCleaner/)

官网和 2.5.0 发布说明显示，首次符合条件的 Mac 可体验 14 天完整功能。之后扫描和浏览仍免费，清理等功能需要购买 **US$8.99 一次性个人授权**，可用于最多两台自己的 Mac。开发者投稿提供的「macOS 14+、无试用期」与当前官网说明不同，购买和安装前请以当前下载页面为准。 [官网价格](https://genjux.app/SayakaCleaner/) · [2.5.0 发布说明](https://github.com/PetrGuan/SayakaCleaner-releases/releases/tag/v2.5.0)

完整磁盘访问并非使用前提，但不开启时部分受保护的目录可能无法扫描。官网称扫描结果和历史保存在本机，更新、授权和用户主动发起的网络检查会联网。先看免费扫描能否覆盖自己想整理的位置，再决定是否继续。 [官网权限与隐私说明](https://genjux.app/SayakaCleaner/)

如果你更想了解空间在几天内是如何增长的，也可以看看 [DiskFox](/article/diskfox)。想比较应用卸载和清理入口，可以参考 [BuhoCleaner](/article/buhocleaner)。
