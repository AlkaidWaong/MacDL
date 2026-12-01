---
urlSlug: "automater-ai"
title: "【开发者自荐】AUTOMATER.ai：在菜单栏查看 AI 编程会话、等待提醒和用量"
date: "2026-12-01"
description: "AUTOMATER.ai 将多个 AI 编程工具的本机会话汇总到可搜索的资料库，并显示等待输入的 Agent 和用量。了解免费版、Pro、隐私设置与用户反馈。"
quickTake: "Automater Lite 适合同时使用多个 AI 编程工具、想集中查找历史会话和查看等待状态的人。免费版无需账号，Pro 增加会话控制等功能。"
price: "Lite 免费；Pro 当前优惠价 $50/年，自动续订"
platform: "macOS（仅 Apple 芯片）、Windows、Linux"
officialUrl: "https://automater.ai/"
heroImage: "/media/automater-ai/hero.webp"
sources:
  - name: "AUTOMATER.ai 官网"
    url: "https://automater.ai/"
    note: "功能、隐私和套餐"
  - name: "官方下载"
    url: "https://automater.ai/downloads/"
    note: "平台与下载"
  - name: "ShowBuild 公开讨论"
    url: "https://showbuild.co/builds/automater-ai/"
    note: "产品投稿与评论"
categories:
  - "开发工具"
  - "AI"
tags:
  - "AI Agent"
  - "AI 编程"
  - "菜单栏"
  - "独立开发者App"
aliases: []
draft: false
---

AUTOMATER.ai 的 Automater Lite 是一款面向 AI 编程工具的菜单栏应用。它读取各工具保存在本机的会话文件，提供统一搜索入口，并显示 Agent 是否正在工作、等待输入或需要批准，以及不同服务商的用量。[AUTOMATER.ai 官网](https://automater.ai/)。

本文根据开发者投稿、官网和公开讨论整理，**尚未独立安装或测试**。会话识别、状态提醒和额度显示的准确性需要在自己的工具组合中验证。

## 查找分散的 AI 会话

开发者称，Lite 的会话库支持 **41 款应用和命令行工具、45 种会话格式**，包括 Claude Code、Codex、Cursor、OpenCode、Antigravity、Grok 和 Kimi。它读取这些工具已经写入的本地历史，在一个资料库中按标题或内容搜索。[支持的工具](https://automater.ai/)。

例如，一个问题先在 Codex 中讨论，后来又在 Claude Code 里继续处理，可以先用关键词查找相关会话。找到后，是否能直接从原工具继续，取决于对应工具是否支持恢复。官网列出的 11 款工具支持一键恢复，使用前应确认自己常用的工具和版本。

## 查看等待输入和用量

「Needs You」会标记等待用户输入或批准的 Agent。多个任务同时运行时，可以从面板查看哪些会话需要处理。官网称此功能包含在免费版中。[Agent 活动与套餐](https://automater.ai/)。

![Automater Lite 官方媒体截图，展示会话活动和用量面板](/media/automater-ai/activity.webp)

Lite 还可在一个面板中查看 **9 家服务商**的用量或额度。各服务商显示的信息及登录条件可能不同，重要的额度和重置时间建议与原服务商页面核对。本站尚未验证每家服务的接入和刷新表现。

## 免费版与 Pro

| 功能 | Lite 免费版 | Pro |
| --- | --- | --- |
| 会话资料库 | 本地搜索，支持的工具可恢复会话。 | 包含免费版功能。 |
| 等待提醒与用量 | 提供 Needs You 标记及用量面板。 | 包含免费版功能。 |
| 会话控制 | 查看活动及等待状态。 | 可启动、控制、中断或停止受支持的会话，并在面板中回复。 |
| 其他 | 本地听写及状态语音。 | 提供内置终端、文件和浏览器等工具，以及可选云端语音。 |
| 价格 | 免费，无需账号。 | 官网当前介绍价 **$50/年**，自动续订。 |

Pro 的部分功能标为测试版，平台支持也有差异。例如官网将 Camera FX 标为 Windows 11 测试功能。购买前应核对当前 Mac 版功能及续订条款。[官方套餐](https://automater.ai/#pricing)。

## 会话数据和隐私

开发者表示，会话内容和整理后的资料库保存在本机。官网同时说明，**使用统计默认开启**，发送的是计数而非会话内容，可在设置中关闭。排行榜发布需要主动选择；Pro 的云端听写会发送音频，云端播放和可选改写会发送文字。[隐私与数据说明](https://automater.ai/)。

对于包含代码、工作文档或客户信息的会话，安装后可以先查看应用设置和系统权限，再决定是否启用云端功能。这些数据流转方式目前依据开发者说明，尚未独立验证。

## 公开反馈和同类工具

在 ShowBuild 的一条公开评论中，一位评论者表示对等待提醒感兴趣，因为自己曾漏看终端里的权限请求。这条评论表达的是**试用意愿**，没有提供实际使用测试结果。当前找到的独立反馈有限，不能据此判断稳定性或提醒准确率。[ShowBuild 讨论](https://showbuild.co/builds/automater-ai/)。

Automater Lite 侧重跨工具查找既有会话、查看等待状态和用量。如果需要集中操作多个 Agent 的线程与 Git 工作流，可以对比 [T3 Code](/article/t3-code)；主要想在菜单栏查看用量，也可以看看 [CodexBar](/article/codexbar-for-mac)。它们各自支持的服务和操作范围需要按当前版本确认。

## 下载与兼容性

开发者投稿称 Mac 版需要 **macOS 12 或更新版本**。官网确认 Mac 版仅支持 **Apple 芯片**，同时提供 Windows 和 Linux 版本。官网称 macOS 安装包已经签名并通过 Apple 公证；本站尚未独立核验签名、公证和最低系统版本。[官方下载](https://automater.ai/downloads/)。

可以先从免费版检查自己的会话能否被识别，以及等待提醒是否符合工作流，再决定是否需要 Pro。封面和正文截图来自开发者媒体资料。[媒体资料](https://automater.ai/media/)。
