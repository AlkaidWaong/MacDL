---
developerSubmitted: true
urlSlug: "kilobat"
title: "【开发者自荐】Kilobat：连接手机热点时，查看并限制 Mac 应用流量"
date: "2026-12-06"
description: "Kilobat 是一款 Mac 网络监控工具，可查看应用流量，并通过 Pro 管理热点流量和连接规则。本文结合手机热点场景，对比 Mole 的网络监控。"
quickTake: "免费版可以查看各应用实时流量；需要按应用阻止连接、设置热点规则和流量预算时，需要 Pro。"
price: "免费版；Pro 29 美元买断，支持两台 Mac，7 天试用"
platform: "macOS 14 及以上"
officialUrl: "https://kilobat.app/"
heroImage: "/media/kilobat/hero.png"
sources:
  - name: "Kilobat 手机热点指南"
    url: "https://kilobat.app/zh/save-hotspot-data?ref=reg#plan"
    note: "流量统计与热点规则"
  - name: "Kilobat 官网"
    url: "https://kilobat.app/"
    note: "功能、价格及系统要求"
  - name: "Kilobat 流量说明"
    url: "https://kilobat.app/docs/usage"
    note: "按应用统计与运营商数据差异"
categories:
  - "系统工具"
tags:
  - "网络监控"
  - "手机热点"
  - "菜单栏工具"
  - "独立开发者App"
draft: false
---

Kilobat 是一款 Mac 网络监控工具，可以在菜单栏查看各应用的实时上传和下载流量。付费 Pro 增加按应用阻止连接、网络配置和流量预算，适合在手机热点等流量有限的网络下管理后台联网。

## 用手机热点时怎么查流量？

连接热点后，打开 Kilobat 的菜单栏面板，查看各应用和进程的实时上传、下载情况。例如，发现云盘同步或更新程序正在传输时，可以先判断是否需要暂停它。免费版提供实时查看功能。

接着检查当前网络是否被识别为计量网络。开发者说明，macOS 可能识别 iPhone 热点，但部分 Android 热点或 USB 共享网络未必会自动识别；此时可以在 Kilobat 中手动标记为计量网络。[开发者中文指南](https://kilobat.app/zh/save-hotspot-data?ref=reg#plan)。

如果希望只允许指定应用联网，Pro 提供面向热点的配置方案，也支持按应用设置阻止规则和预算。规则生效后，应确认浏览器、会议工具等必要应用仍能连接；重新切回普通 Wi-Fi 时也要检查当前方案。预算达到上限时，官网说明会阻止新的连接，不能将它理解为立即终止所有已有连接。

Kilobat 的统计与运营商账单可能不同，例如统计时段、协议开销或其他设备使用的流量不同。需要控制套餐额度时，应同时查看运营商的数据。[官方统计说明](https://kilobat.app/docs/usage)。

## Kilobat 和 Mole 有什么区别？

| 场景 | Kilobat | Mole Mac 版 |
| --- | --- | --- |
| 查看各应用流量 | 免费版提供实时上传、下载信息。 | 状态面板的网络卡片可查看各 App 流量。 |
| 限制热点后台联网 | Pro 提供应用阻止、网络配置与预算。 | 现有介绍侧重流量查看、测速和 Wi-Fi 低延迟模式。 |
| 其他用途 | 网络诊断、Wi-Fi 工具和连接规则。 | 缓存清理、卸载、磁盘分析和系统监控。 |

如果只是想顺便查看网络与系统状态，可以先看已有的 [Mole 介绍](/article/mole)。如果经常使用有流量上限的热点，需要按网络管理应用联网，Kilobat Pro 提供更具体的控制功能。

## 价格和兼容性

官网列出免费版；Pro 为 **29 美元一次购买，支持两台 Mac**，提供 7 天试用和 14 天退款。按应用阻止连接、流量预算和历史记录属于 Pro；官网同时提供免费开源 CLI。Mac 应用需要 macOS 14 或更新版本。[官方下载与价格](https://kilobat.app/)。

封面来自 Kilobat 官网。
