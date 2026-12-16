---
urlSlug: "mac-file-organization-2026"
title: "Mac 下载文件夹总是乱？Dropover 和 Hazel 这样选"
seoTitle: "Mac 下载文件夹整理｜Dropover 暂存文件、Hazel 自动归档"
date: "2026-12-16"
heroImage: "/media/mac-apps-2026/file-cover.jpg"
description: "用一次素材交付和一条 PDF 规则说明 Dropover 与 Hazel 的区别，附 Finder 手动整理办法、Hazel 预览步骤和试用判断。"
categories: ["效率工具"]
tags: ["2026 Mac 软件年终盘点", "文件管理"]
draft: false
---

准备发一份项目交付包，截图放在桌面，PDF 在「下载」，原始素材在另一个项目目录。把这几样临时凑齐，是一个问题。下周又来一批命名固定的 PDF，想让它们自己归档，是另一个问题。

## 临时凑一批文件，用 Dropover

打开几个访达窗口。从第一个窗口拖出两张截图，拖动时晃一晃指针，让 Dropover 的浮动托盘出现，把截图放进去。再到另一个目录加 PDF。等东西齐了，从托盘一起拖进交付文件夹或上传框。发送前看一下是不是把原图、草稿或多余附件也拖进来了。 [Dropover 官网和操作演示](https://dropoverapp.com/)

![Dropover 托盘的实际界面，五个文件中两份处于选中状态](/media/mac-apps-2026/screens/dropover-ui.webp)

*截图说明：托盘顶部显示项目数，蓝色高亮的是本次选中的附件。可以先展开托盘看文件名，再选其中两份发出去。截图来自 Dropover。* [Dropover 官网示例](https://dropoverapp.com/)

做一次发稿交付时，可以在托盘收好正文 PDF、三张图片和附件，展开后去掉一份旧稿，再决定存到项目目录还是拖入邮件。要保留每份原件时，使用明确的 `Copy to` 入口，把副本写入交付目录。要腾空原位置时，再用移动。不要光凭一个拖动手势就判断文件最后落在哪儿。 [Dropover 文件动作说明](https://dropoverapp.com/)

![Dropover 菜单里的 Copy to 子菜单，列出最近目的地并选中 Client Deliverables](/media/mac-apps-2026/screens/dropover-copy.webp)

*截图说明：选中 `Copy to` 后，右侧是最近用过的目的地。交付给不同客户时，先读清选的是哪一个目录。截图来自 Dropover。* [Dropover 官网示例](https://dropoverapp.com/)

如果所有文件原本就在同一目录，访达里多选一次就行。Dropover 更适合来源分散、还没打开目的地时先把东西攒起来。官网提供 14 天试用，之后一次性购买，当前要求 macOS 13 或更新版本。 [Dropover 官方下载说明](https://dropoverapp.com/)

## 每周都要归档同类文件，用 Hazel

从一条能解释清楚的规则开始。比如你每周收到的项目发票，文件名都以 `Invoice-` 开头，想统一放进「发票」目录。用几个副本先练一遍。

1. 建一个测试文件夹，放进 `Invoice-042.pdf`、`Invoice-043.pdf`、`Project-Brief.pdf` 和 `cover.png` 的副本。
2. 在 Hazel 里监控测试文件夹，新建规则，设为同时满足「扩展名是 PDF」和「名称以 `Invoice-` 开头」。动作用「移动」，目的地选另一个测试目录。
3. 保存时先保持规则停用。在「Rule → Preview Rule」里依次选 `Invoice-042.pdf` 和 `Project-Brief.pdf`，确认一个命中、另一个不命中。预览只检查条件。
4. 启用规则，检查实际挪过去的文件是否只有那两份发票。确认没问题后，再把规则用到真实目录。

[Hazel 创建规则指南](https://www.noodlesoft.com/manual/hazel/work-with-folders-rules/create-edit-rules/create-a-rule/) · [Hazel 预览规则指南](https://www.noodlesoft.com/manual/hazel/work-with-folders-rules/create-edit-rules/preview-a-rule/)

![Hazel 官方 Rule Preview 界面，显示 Rule matches 和选中文件的条件值](/media/mac-apps-2026/screens/hazel-ui.webp)

*截图说明：左侧绿色勾回答「整条规则有没有命中」，右侧浮层解释选中文件的条件值。图中是 Noodlesoft 的对账单示例；复现本文时，换成测试目录里的 PDF。* [Hazel 规则预览手册](https://www.noodlesoft.com/manual/hazel/work-with-folders-rules/create-edit-rules/preview-a-rule/)

| 文件 | 这条规则的预期结果 |
| --- | --- |
| `Invoice-042.pdf`、`Invoice-043.pdf` | 移到「发票」测试目录 |
| `Project-Brief.pdf` | 留在原地，文件名不符 |
| `cover.png` | 留在原地，格式不符 |

![Hazel 规则示意：两份发票 PDF 移至发票目录，其余两份文件留在原处](/media/mac-apps-2026/hazel-rule.webp)

### 从练习规则迁到真实目录

- **先扩样本。** 给测试目录加一份与规则相似的 PDF，例如 `Invoice-draft.pdf`。如果草稿也会命中，就先把条件收紧到你确实能识别的已完成发票，或约定把草稿留在单独的来源目录。
- **先解决一个分类。** 把发票归档跑稳，再考虑截图、安装包之类。文件异常时，用规则状态看是条件没匹配，还是匹配后动作失败；第二种情况再去查目的地、权限或日志。 [Hazel 规则状态与排障](https://www.noodlesoft.com/manual/hazel/work-with-folders-rules/manage-rules/troubleshoot-rules/)
- **给真实目录留个暂停点。** 接手别人的项目、调整命名或暂时离线时，可先暂停这个文件夹上的规则。恢复前抽几份新样本再预览。 [Hazel 暂停和停用规则](https://www.noodlesoft.com/manual/hazel/work-with-folders-rules/manage-rules/enable-disable-or-pause-rules/)

| 文件从哪来 | 目标何时确定 | 用法 |
| --- | --- | --- |
| 各项目窗口、邮件、聊天附件 | 收齐后才知道发给谁 | Dropover 收集，再手动选目的地。 |
| 固定命名、每天都进入同一目录 | 下载时就能判断应去哪 | Hazel 先识别，再执行窄规则。 |
| 文件数很少、工作偶尔发生 | 每次看一眼就知道 | 用访达边栏、标签或手动多选即可。 |

积累了几条确定有用的规则后再决定购买。核对时 Hazel 6 单人授权为 **42 美元**，同一大版本内更新包含在授权内。要是每个月才归档几份文件，把目标目录放在访达边栏，手动拖过去也很省事。 [Hazel 6 授权与系统要求](https://www.noodlesoft.com/kb/hazel-6-faq/) · [Noodlesoft 官方商店](https://store.noodlesoft.com/store)

如果麻烦出在「压根不知道文件是哪一版」，先看 [Finder 右键与快速查看工具](/article/mac-finder-utilities-2026)。要解决的是截完图满桌面堆文件，可以回头看 [Mac 截图工具对比](/article/mac-screenshot-tools-2026) · [返回年终专题](/article/mac-apps-2026)
