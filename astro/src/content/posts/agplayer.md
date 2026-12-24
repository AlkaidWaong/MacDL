---
developerSubmitted: true
urlSlug: "agplayer"
title: "【开发者自荐】AgPlayer：在 Mac 上找段落、分离伴奏和录翻唱"
date: "2026-12-15"
description: "AgPlayer 1.2.1 是一款免费的本地音乐播放器。它用彩色波形定位段落，支持人声与伴奏分离、变调跟唱，以及多轨录音和剪辑。"
quickTake: "常从本地歌曲里挑一小段练唱，偶尔又想录成小样，AgPlayer 能把找段、听原唱、换伴奏和录音接在一起。"
price: "免费、无广告、无需账号（开发者说明）"
platform: "macOS 13 及以上，支持 Apple 芯片和 Intel"
officialUrl: "https://agplayer.com/"
heroImage: "/media/agplayer/hero.jpg"
sources:
  - name: "AgPlayer 官网"
    url: "https://agplayer.com/"
    note: "功能、实机演示与界面截图"
  - name: "AgPlayer 官方下载"
    url: "https://agplayer.com/download"
    note: "macOS 安装说明与使用指南"
  - name: "AgPlayer 1.2.1 发布页"
    url: "https://github.com/gddjag/AgPlayer/releases/tag/v1.2.1"
    note: "安装包、架构与版本说明"
categories:
  - "影音娱乐"
tags:
  - "本地音乐"
  - "音频编辑"
  - "练歌"
  - "独立开发者App"
aliases: []
draft: false
---

练一首歌，有时十分钟都花在同一句上。想听清原唱在哪儿换气，得先拖回那一拍。听懂了，又想切到伴奏，试试自己能不能踩准进拍。AgPlayer 1.2.1 把这些操作放进了本地音乐播放器，还能把分离后的音轨送进多轨编辑器，接着录一版翻唱。

## 先找到那一句，再换成伴奏

彩色波形在这里有个很具体的用处。比如副歌前有一段短暂的安静，可以从整曲波形上找到安静与重拍交界的位置，点过去试听。波形给的是声音的线索，具体哪一个字开始，仍然要靠耳朵确认。桌面版单窗口模式还能在整曲波形上框选一段，把片段拖到桌面留作练习素材。[官网使用指南](https://agplayer.com/download)。

按开发者介绍，人声和伴奏分离后，可以在播放器里切换原曲、人声和伴奏。练一句容易抢拍的歌词时，可以先听原曲里人声和鼓点怎么配合，再单听人声确认咬字，最后只留伴奏跟唱。遇到副歌顶不上去，可以先用变调试低一两个半音，找到适合整段唱下来的调。

这套流程最适合手里已有音频、经常回到同一句练习的人。如果已有对应调的干净伴奏，直接用现成伴奏更省事。遇到和声密集或混响重的歌，值得先试听分离后的副歌，听听是否还有原唱残留，再决定要不要用它录音。

## 想留一版翻唱，再进多轨编辑器

开发者提供的流程是把分离后的音轨对齐送进多轨编辑器，再录自己的声音、修剪片段、加均衡和混响后导出。这里省下的是重复找位置的功夫。从副歌前一小节开始录，听到熟悉的拍子再进唱，回放时也能把自己的录音和原伴奏放在同一条时间线上比较。日常跟唱做到播放器这一步就够了。想把一段练习录成可回听的小样，多轨编辑才开始有用。

## 下载前先看安装要求

**AgPlayer 1.2.1 的 Mac 安装包使用本地签名，尚未经过 Apple 公证。** 首次打开可能遇到 macOS 安全提示。请先核对下载来源和对应文件的 SHA-256，再查看 Apple 的说明。校验值用于确认文件是否一致。[官方下载安装说明](https://agplayer.com/download) · [GitHub 发布页](https://github.com/gddjag/AgPlayer/releases/tag/v1.2.1) · [Apple 安全说明](https://support.apple.com/zh-cn/102445)。

开发者说明，AgPlayer 免费、无广告、无需账号，Mac 版需要 macOS 13 或更高版本。发布页提供 Apple 芯片版、Intel 版和通用版。纯净版按需下载分离模型，集成版预装 MDX KARA，首次配置分离推理环境仍需联网。封面为开发者提供的播放器界面截图。
