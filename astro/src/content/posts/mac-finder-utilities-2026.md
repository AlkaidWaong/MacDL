---
urlSlug: "mac-finder-utilities-2026"
title: "让 Mac 的 Finder 顺手一点：QuickRight 和 Unfold 怎么用"
seoTitle: "Mac Finder 扩展推荐｜QuickRight 右键菜单、Unfold 快速查看"
date: "2026-12-16"
heroImage: "/media/mac-apps-2026/finder.jpg"
description: "在访达右键新建文件、查看 ZIP 和 Markdown 内容。用实际任务判断 QuickRight 和 Unfold 是否值得装，并说明系统要求和试用方式。"
categories: ["效率工具"]
tags: ["2026 Mac 软件年终盘点", "Finder", "文件管理"]
draft: false
---

这一年社区周报里有两款挺小的工具，分别补了访达（Finder）里常用的两个入口：右键菜单和空格预览。它们适不适合你，用手头的项目目录就能试出来。 [MacAppScout 第 47 周软件周报](https://www.reddit.com/r/MacAppScout/comments/1y3ing6/best_mac_apps_of_reddit_week_47_of_2026/)

## 想在当前目录新建文件，试 QuickRight

比如在项目目录里建一份空白的 `notes.md`。启用 QuickRight 的访达扩展后，在目标目录用右键的新建文件功能，文件直接落在你刚才工作的地方。它还可以将文件交给指定编辑器，或在所选位置打开终端。建议把菜单里用不到的项目先关掉，留两三个常用的，免得右键打开后还要找半天。 [QuickRight App Store 功能与版本记录](https://apps.apple.com/us/app/quickright/id6763963598?mt=12)

![QuickRight 实际右键菜单和新建文件格式设置，来自开发者商店截图](/media/mac-apps-2026/screens/quickright-menu.webp)

*截图说明：左侧是设置里启用的格式，右侧是访达展开的「New File」子菜单。写文档的人可优先留 Markdown 和纯文本，避免右键菜单越装越长。* [QuickRight 商店截图](https://apps.apple.com/us/app/quickright/id6763963598?mt=12)

先在本地测试目录做一次新建、重命名和打开，确认文件确实创建在当前目录。右键列表少了一项，先看 QuickRight 的动作开关，再确认访达扩展启用、应用已运行，以及你右键的是空白处还是某个文件。三种入口的上下文不同。 [QuickRight 商店说明与版本记录](https://apps.apple.com/us/app/quickright/id6763963598?mt=12)

第一次试，选自己的本地测试目录。项目若存在 iCloud Drive、OneDrive 或其它共享位置，再到平常工作的那个目录里试一次。商店版本记录提到 iCloud Drive 和 OneDrive 可用 `Shift` 加右键唤出对应菜单，外接盘和网络目录也有各自的支持与权限设置。QuickRight 要求 macOS 14 或更新版本，目前功能免费，内购用于自愿打赏。 [QuickRight App Store 兼容性和版本说明](https://apps.apple.com/us/app/quickright/id6763963598?mt=12)

![QuickRight 的订制权限页，显示扩展状态和 iCloud 文件夹的开关](/media/mac-apps-2026/screens/quickright-sync.webp)

*截图说明：先看 Permissions 页的扩展状态和 iCloud 文件夹开关。菜单在本地目录出来、进同步目录就消失时，按商店版本记录用 `Shift` 加右键对照。* [QuickRight 商店截图与更新记录](https://apps.apple.com/us/app/quickright/id6763963598?mt=12)

如果只是想快点移动几个文件，系统也有一个容易漏掉的操作：在原目录按 `⌘ C`，去目标目录按 `⌥⌘ V`。 [Apple 访达快捷键](https://support.apple.com/zh-cn/102650)

## 常打开文件只为看一眼，试 Unfold

收到三个名字差不多的 ZIP，想确认哪一个有相应的素材。或者打开项目目录里的 Markdown，想先看看标题和正文。先选文件按空格试系统快速查看。常用的图片、PDF 已经能预览，有些格式还可以直接标记。 [Apple 快速查看指南](https://support.apple.com/zh-cn/guide/mac-help/-mh14119/mac)

如果你平常用的格式，按空格只看到图标或看不到想要的内容，再看 Unfold。官方展示的能力包括浏览压缩包内容、渲染 Markdown，以及预览部分 3D、表格和电子书格式。挑两三个你每周真的会遇到的扩展名，在官方格式列表里查，再用自己的文件试。当前要求 macOS 15.6 或更新版本，官网下载版可试用，官网标价 10 美元，App Store 版没有试用。 [Unfold 支持的格式](https://unfold.tools/) · [Unfold 系统要求与试用](https://unfold.tools/FAQ)

![Unfold 在快速查看里显示 ZIP 内目录树和文件名](/media/mac-apps-2026/screens/unfold-zip.webp)

*截图说明：先看 ZIP 里面有没有项目目录和预期附件。确认压缩包对了，再解压那个要处理的文件。截图来自 Unfold 官网。* [Unfold 压缩包格式示例](https://unfold.tools/#archives)

![Unfold 在快速查看里渲染 Markdown 和标题导航](/media/mac-apps-2026/screens/unfold-markdown.webp)

*截图说明：预览里的正文、图表和标题导航适合用来确认内容。想改文字时，再用你常用的编辑器打开原文件。截图来自 Unfold 官网。* [Unfold Markdown 格式示例](https://unfold.tools/#markdown)

### 快速查看还是空白时

用同一个本地样本做前后对照。先按空格看系统原来的结果，装好后用同一文件再按空格。先选一个已下载到本机、能用常用 App 打开的文件。遇到某个格式失败时，看官网支持列表有没有相同扩展名，再查系统的快速查看扩展是否开启。留一份图片或 PDF 做对照，可以分清是某种格式没接上，还是整个预览入口都失败。 [Apple 快速查看说明](https://support.apple.com/zh-cn/guide/mac-help/-mh14119/mac) · [Unfold FAQ](https://unfold.tools/FAQ)

最后看两个很实在的结果：QuickRight 能不能让你在项目目录里少切一次 App，Unfold 能不能让你少解压一个压缩包。如果这两个动作只是偶尔遇到，记住系统快捷键就够了。

| 你的文件操作 | 先用哪个入口 |
| --- | --- |
| 想在当前目录建立空文件或打开指定编辑器 | QuickRight 右键动作 |
| 想判断 ZIP 里是什么，或快速翻过一批 Markdown | 先按空格，缺的格式再用 Unfold |
| 想把多个目录的文件暂存在一处，或按规则自动移动 | [Dropover 与 Hazel 指南](/article/mac-file-organization-2026) |

[返回 2026 Mac 软件年终盘点](/article/mac-apps-2026) · [查看 Mac 新机装机清单](/article/mac-new-setup-2026)
