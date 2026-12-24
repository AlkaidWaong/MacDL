---
developerSubmitted: true
urlSlug: "flipic-lens"
title: "【开发者自荐】Flipic Lens：用方向键浏览 RAW 和筛选照片的 Mac 看图工具"
date: "2026-12-02"
description: "Flipic Lens 是一款 Mac 看图与选片软件，支持文件夹翻片、RAW 查焦、照片对比和 XMP 星级。了解免费版、Pro、数据保存与下载方式。"
quickTake: "Flipic Lens 适合拍摄后先浏览文件夹、检查对焦并给照片打星。基础看图和选片功能免费且开源，批量工作台等功能需要 Pro。"
price: "免费版；Pro 官网售价 ¥68 一次购买，提供 7 天试用"
platform: "macOS 13 及以上，支持 Apple 芯片和 Intel"
officialUrl: "https://flipic.app/"
heroImage: "/media/flipic-lens/hero.jpg"
sources:
  - name: "Flipic Lens 官网"
    url: "https://flipic.app/"
    note: "功能、快捷键与系统要求"
  - name: "Flipic Lens Pro"
    url: "https://flipic.app/pro/"
    note: "免费版与 Pro 功能、价格和试用"
  - name: "Flipic Lens GitHub"
    url: "https://github.com/xmasdong/flipic"
    note: "源码、许可和数据处理"
  - name: "RAW 文件使用指南"
    url: "https://flipic.app/en/guides/view-raw-files-mac/"
    note: "RAW 格式与 XMP 文件说明"
categories:
  - "效率工具"
tags:
  - "摄影工具"
  - "看图软件"
  - "RAW"
  - "开源软件"
  - "独立开发者App"
aliases: []
draft: false
---

Flipic Lens 是一款面向摄影选片的 Mac 看图软件。打开文件夹中的一张照片后，可以用方向键浏览同一文件夹里的其他照片，再检查对焦、并排比较和打星。基础版免费，代码以 MIT 许可证开源；另外提供付费 Pro。

## 不导入照片库，直接翻看文件夹

Flipic Lens 支持 JPEG、HEIC 和多种相机 RAW 文件。打开照片后按 `←` 或 `→` 切换上一张或下一张，不需要先建立照片库。官网列出的 RAW 格式包括 ARW、CR2、CR3、NEF、RAF 和 DNG；不同相机文件的兼容性仍需结合 macOS 支持情况确认。

拍摄连拍或人像时，可将鼠标移到眼睛等细节处，按住 `0` 放大到 100%，松开后恢复适应窗口。按 `C` 可以并排比较两张照片，`⇧C` 比较四张；缩放和拖动画面时会同步，方便查看相同位置。[RAW 使用指南](https://flipic.app/en/guides/view-raw-files-mac/)。

官网介绍应用会利用 RAW 内嵌预览加快浏览；实际打开速度和内存占用会受文件、存储设备和电脑配置影响。

## 查看直方图和对焦

免费版提供几种照片检查工具：按 `H` 查看 RGB 和亮度直方图，`J` 查看高光与暗部警示，`K` 显示焦点峰值，`A` 显示支持的相机对焦框。对焦框能否显示取决于照片中是否包含受支持的对焦信息。

![Flipic Lens 官方截图，展示照片直方图、焦点峰值和曝光警示](/media/flipic-lens/inspect.webp)

## 打星后交给 Lightroom 或 Capture One

按 `1` 至 `5` 可设置星级，再按一次相同数字可取消；`P` 可以标记要保留的照片。开发者称星级和颜色标签使用标准 XMP，供 Lightroom、Bridge 和 Capture One 读取。

对相机 RAW，星级写入同目录下的同名 `.xmp` 旁车文件，不改写 RAW 原片；JPEG 和 HEIC 则更新文件元数据。移动或备份 RAW 照片时，记得带上对应的 `.xmp` 文件。若要在其他软件中继续筛选，建议先用少量照片检查识别结果。[官方文件说明](https://flipic.app/en/guides/view-raw-files-mac/)。

## 免费版与 Pro

| 功能 | 免费版 | Pro |
| --- | --- | --- |
| 文件夹翻片、RAW 浏览、查焦与对比 | 支持 | 支持 |
| XMP 星级、标签、筛选和清理模式 | 支持 | 支持 |
| 工作台、2–9 图对比及照片内容搜索 | 不包含 | 支持 |
| RAW 与同名 JPG 合并显示 | 不包含 | 支持 |

开发者投稿称软件免费开源；[官网 Pro 页面](https://flipic.app/pro/)进一步说明，**免费版的相关代码以 MIT 许可证开源，Pro 代码未在公开仓库中提供**。官网目前列出的 Pro 价格为 **¥68 一次购买**，最多激活本人两台 Mac，下载后有 7 天试用；到期后免费功能仍可使用。价格及授权条款以购买页面为准。

## 下载与兼容性

Flipic Lens 需要 **macOS 13 或更新版本**，支持 Apple 芯片和 Intel Mac，无需注册账号。官网标注安装包约 9.3 MB，并称安装包已通过 Apple 公证。可从[官网](https://flipic.app/)、[GitHub](https://github.com/xmasdong/flipic) 或 [Mac App Store](https://apps.apple.com/app/id6829623097) 下载；官网提示中国大陆区暂未上架 App Store。封面和正文截图来自官网。
