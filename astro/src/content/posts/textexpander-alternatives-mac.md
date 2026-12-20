---
urlSlug: "textexpander-alternatives-mac"
title: "Mac 上的 TextExpander 平替：系统文本替换、Raycast 和 Espanso 怎么选"
seoTitle: "TextExpander 平替推荐｜Mac 文本替换、快捷短语与团队模板迁移"
date: "2026-12-16"
description: "同一组中文短句和带变量的工单回复，比较 Mac 自带文本替换、Raycast Snippets 和 Espanso。附配置样本、官方截图，以及从 TextExpander 导出和验收的方法。"
heroImage: "/media/textexpander-alternatives-mac/hero.jpg"
quickTake: "常打邮箱、地址或一句固定回复，先用 Mac 自带的文本替换。已经在用 Raycast，带姓名、工单号的回复可以从 Search Snippets 调用。想把规则存成普通文件、自己备份，选 Espanso。团队迁移时，先用一组模板验证编辑权限和更新能否到达每位同事。"
categories: ["效率工具"]
tags: ["平替软件", "文本扩展", "TextExpander"]
draft: false
---

每天都要打「收到，我会在下一个工作日更新进度。」，Mac 自带的文本替换就能省掉这几秒。要是在一句回复里填两次同一个工单号，或是五个人得统一改一套退款话术，选工具时还要看它怎么填变量、怎么分配权限。

下面用同一组中文模板比较三种用法。个人用户可以跟着设两条规则，团队可以挑一组现用模板试迁。文中截图来自官方资料，样本做了结构、字段和预期输出核对。中文输入法、自动展开和跨 App 粘贴效果可以按文末清单在你的日常环境里验收。

## 按你每天在打的那段话选

| 常见任务 | 先试 | 试用时看什么 |
| --- | --- | --- |
| 邮箱、地址、固定短句 | macOS 文本替换 | 常用输入框是否支持替换，中文输入时是否会先进入候选状态。 |
| 按标题找模板，填两个字段后粘贴 | Raycast Snippets | 搜索到模板后能否一次填完，换行和重复工单号是否正确。 |
| 用文件保存规则，用表单生成多行回复 | Espanso | 配置文件是否好备份，换一台 Mac 后能否用相同规则。 |
| 团队统一口径，少数人能改模板 | 用现有 TextExpander 分组做基准，再看 Raycast Teams | 普通成员能否使用、维护者能否更新、撤销成员权限后是否生效。 |

## 固定短句先交给 Mac 自带的文本替换

打开「系统设置 → 键盘 → 文本替换」，新增一条，缩写填 `maq2026`，短语填「收到，我会在下一个工作日更新进度。」。先在文本编辑的空白文稿里输入缩写，再按空格试试。App 如果提供「编辑 → 替换 → 文本替换」开关，也可以在那里检查。Apple 特别说明，这项替换只在支持它的 App 里生效。所以第一条设好后，最好马上去你最常回复消息的输入框试一次。 [Apple 的 Mac 文本替换说明](https://support.apple.com/guide/mac-help/replace-text-punctuation-documents-mac-mh35735/mac)

如果手头已有一批短语要备份，在「文本替换」窗口选中要保存的条目，拖到桌面生成 `.plist`；导入时把文件拖回列表。使用同一个 Apple 账户并开启 iCloud 云盘时，Apple 也提供跨设备同步。维护一份自己的地址或签名，这套流程就够轻。每次都要填姓名、日期或工单号时，再看下面两款的填空模板。 [Apple 的备份与同步说明](https://support.apple.com/en-my/guide/mac-help/mchl2a7bd795/27/mac/27)

## 常用 Raycast，先试搜索后填写

在 Raycast 运行 `Create Snippet`，标题写「工单回复」，正文写下面三行。留空 Keyword，平时从 `Search Snippets` 按标题找到它，填写字段后插入当前输入框。

```text
{argument name="姓名"}，你好！

已收到工单 {argument name="工单号"}。
我会把处理进度更新在 {argument name="工单号"} 下。
```

![Raycast 官方手册展示 Snippet 编辑器的名称、关键词和正文设置](/media/textexpander-alternatives-mac/raycast-editor.webp)

*填写 Name 和正文即可保存一条可搜索的模板。固定短句再按需填写 Keyword。* [Raycast 官方截图](https://manual.raycast.com/snippets)

名字相同的占位符共用一次输入，所以有两处工单号也只填一遍。Raycast 支持最多三个不同的输入参数。常用的固定短句则可以直接设 Keyword，例如 `;;maq`，然后按「立即展开」或「输入分隔符后展开」的偏好配置。如果时不时误触，可以先改成输入分隔符后展开，再检查那个空格要不要保留。 [Raycast 占位符说明](https://manual.raycast.com/dynamic-placeholders) · [Raycast Snippets 手册](https://manual.raycast.com/snippets)

![Raycast 官方手册展示 Mac 上的 Snippets 设置与自动展开选项](/media/textexpander-alternatives-mac/raycast-settings.webp)

*固定短句用 Keyword 时，可以在 Snippets 设置里调整触发时机。只想保留搜索和粘贴，可以关闭自动展开。* [Raycast 官方截图](https://manual.raycast.com/snippets)

Raycast 的个人免费版可以用内置 Snippets。想把自己的片段同步到另一台 Mac，官方 Cloud Sync 需要 Pro。希望同事也能使用共享模板，则看 Raycast Teams，免费团队方案目前可共享最多 30 条 Snippet。选方案时先想清楚，自己有两台电脑，还是两个人要用同一份内容。 [Raycast 定价](https://www.raycast.com/pricing) · [Cloud Sync 手册](https://manual.raycast.com/cloud-sync) · [共享片段说明](https://manual.raycast.com/snippets#shared-snippets-teams)

## 想把规则留在自己手里，试 Espanso

Espanso 把触发词和正文写在 YAML 文件里。安装后的 Mac 终端运行 `espanso path` 可以找到配置目录，把样本放进其中的 `match` 文件夹。常用短语可以按用途拆文件，以后搬家时备份这一批配置即可。Espanso 在 macOS 上做全局展开需要辅助功能权限。 [Espanso 配置目录](https://espanso.org/docs/configuration/basics/) · [macOS 安装说明](https://espanso.org/docs/install/mac/)

用样本中的 `:mareply` 触发工单表单，`customer` 填「林同学」，`ticket` 填 `MC-2048`。同一个表单字段可以在正文中出现多次。以后要换一句话，打开 YAML 修改正文就行。团队如果打算通过仓库分发这份配置，得另外安排谁审核、谁更新，以及成员如何拿到最新版。 [Espanso 表单语法](https://espanso.org/docs/matches/forms/)

![Espanso 官方文档中的 macOS 表单，展示文本框和可选字段](/media/textexpander-alternatives-mac/espanso-form.webp)

*触发一条表单规则时，先填写字段，再插入完整文本。本文样本只用两个文本框，这张图也展示了下拉框和列表的样子。* [Espanso 官方截图](https://espanso.org/docs/matches/forms/)

## 从 TextExpander 迁移，先挑一个小分组

TextExpander 本身也有免费方案。截至 2026 年 12 月 16 日，官网给出的限额是同时启用 5 条 Snippet，每两周可更换其中一条。如果实际常用的短语就在这个规模内，可以先看现有方案够不够。 [TextExpander 套餐页](https://textexpander.com/pricing)

1. **从最常用的一组导出。** 在 TextExpander 网页端用「Import/Export → Export」下载 CSV。组内拥有 Can Edit 或 Can Manage 权限的人可以导出。只有 Can Expand 时，请组内维护者导出。 [TextExpander 导出手册](https://textexpander.com/learn/using/importing-and-exporting-snippet-groups)
2. **抽三条逐一检查。** 选一条纯文本、一条含填空字段的回复、一条有列表、链接或格式的模板。Raycast 手册支持导入从 TextExpander 导出的片段，遇到已有关键词时会去掉新条目的关键词。Espanso 可按样本手动把文字和触发词写成规则。导完看字段还会不会询问、链接目标是否正确，截图或富文本也单独验收。 [Raycast 导入手册](https://manual.raycast.com/snippets) · [Espanso 基础规则](https://espanso.org/docs/matches/basics/)
3. **请另一位同事走一遍。** 在测试分组里让普通成员调用模板，维护者修改一处话术，再确认另一端何时收到更改。若现有工作流区分「能用」「能改」「能管成员」，迁移后逐个角色确认。新旧工具并行试用时，给测试模板临时用一个不同的触发词。 [TextExpander 分组权限](https://textexpander.com/learn/using/snippet-groups/snippet-group-permissions) · [Raycast 团队共享手册](https://manual.raycast.com/teams/shared-features)

## 用同一份中文工单试一遍

[下载 Raycast JSON 样本](/media/textexpander-alternatives-mac/raycast-samples.json) · [下载 Espanso YAML 样本](/media/textexpander-alternatives-mac/espanso-samples.yml)。样本只含虚构的文字和字段。在 Raycast 运行 `Import Snippets` 选择 JSON，或把 YAML 放到 Espanso 的 `match` 目录。Raycast 固定短句是 `;;maq`，工单模板通过 `Search Snippets` 打开。Espanso 的两条触发词是 `:maq` 和 `:mareply`。

| 检查项 | 预期结果 |
| --- | --- |
| 固定短句 | 得到「收到，我会在下一个工作日更新进度。」，只插入一次。 |
| 两个填空字段 | 填「林同学」和 `MC-2048`，正文保留空行，两处工单号一致。 |
| 日常 App | 先用空白文稿，再用未发送的邮件或消息草稿，对照换行和光标落点。 |
| 中文输入法 | 用平时的输入法输入触发词，观察是否被候选框截住；必要时切英文重试，确认多出的操作能不能接受。 |

如果你是为了少打一两句话，只要常用 App 里的固定短句通过，就可以先用起来。带变量的模板要看填写后能不能直接发，团队模板则以同事收到新版并能正常调用为准。

继续阅读 [Mac 剪贴板与启动器专题](/article/mac-clipboard-launcher-2026)，了解 Raycast 的搜索和剪贴板用法。更多迁移文章见 [平替软件专题](/tag/平替软件)。
