---
title: "33/37 · 本地全绿，CI 红了"
slug: cross-repo-contract-check-catches-ai-generated-drift
description: "AI 协作的新坑：为加几条界面文案，AI 直接手改四语言 JSON 和生成代码，本地构建全绿——跨仓契约 --check 只在 CI 跑，漂移到下一次 CI 才现形。11 月 30 日连红三跳的复盘：BOM 和缺逗号怎么进来的，契约门禁怎么设计。"
date: 2026-12-12 17:30:00
lastmod: 2026-12-12 17:30:00
cover: 2026/12/cross-repo-contract-check-catches-ai-generated-drift-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - CI
  - C#
  - i18n
  - AI 协作
draft: false
---

![封面](cross-repo-contract-check-catches-ai-generated-drift-cover.svg)

11 月 30 日晚上八点到十点半，Vex 主仓连推八个提交：粘贴级联、slash 菜单、图片拖放，每条提交信息都写着「构建 0 错、单测全绿」。CI 的原型门禁却连红三跳——祸根只是几条界面文案。

![第 1 拍](cross-repo-contract-check-catches-ai-generated-drift-i01.png)

**先讲清契约：谁生成了谁。**

Vex 的界面样式有一个唯一样式事实源：design 目录的网页原型。

原生 Avalonia 的四语言文案由脚本从原型反向生成：sync_native_locales.cjs 产出四语言 JSON 加 Language.cs，sync_native_design.cjs 产出库主题令牌与排版目录 g.cs。

design 目录的 README 给生成物的纪律就一句：「由脚本产出，禁止手写」。手改生成物的诱惑很大——加一条文案，直接编辑 JSON 多快。可生成物不认快，只认与原型契约逐字一致。

![第 2 拍](cross-repo-contract-check-catches-ai-generated-drift-i02.png)

**--check：不落盘的重算比对。**

两个生成器都带 `--check`：重新生成一遍但不写盘，与仓内现有文件逐字比对，有漂移就列出文件、退出码 1，报错末尾印着修法：请运行 node scripts/sync_native_locales.cjs。

```javascript
if(checkOnly){
 const drifted=[];
 for(const {file,text} of generated){
  const existing=fs.existsSync(file)?fs.readFileSync(file,'utf8').replace(/\r\n/g,'\n'):null;
  if(existing!==text.replace(/\r\n/g,'\n')) drifted.push(path.relative(root,file));
 }
 if(drifted.length){
  console.error(`I18n 资源与原型契约不同步（${drifted.length} 个文件漂移）：`);
  for(const file of drifted) console.error('  '+file);
  console.error('请运行: node scripts/sync_native_locales.cjs');
  process.exit(1);
 }
```

关键在它在哪跑。本地推送门禁是构建加三套单测——C# 编译器从不解析 i18n JSON；契约 --check 只挂在 CI 的 design-gate 流水线上，脚本头注释写明「供 CI 门禁」。漂移有了藏身处：本地永远绿，CI 必红。

![第 3 拍](cross-repo-contract-check-catches-ai-generated-drift-i03.png)

**那晚发生了什么。**

20:18，为粘贴提示加四语言键：AI 用「找锚行、替换成新块」的字符串手术把键直接插进四个 JSON 和 Language.cs，绕过生成器。JSON 尚能解析，但与生成器的规范形态对不齐——第一红。

22:02，这批键升级成带分类明细的版本，这次写坏了字节：文件头多了 BOM，一行键尾少了逗号。四个 JSON 全部非法，生成器自己的 JSON.parse 就抛错——第二红，更新浮层四语布局检查同挂。

22:09 的版本号提交什么也没修，第三红。22:21 修复落地：补回缺失逗号、剥掉 BOM，「复原原始字节形态」，--check 恢复绿——6 个文件符合原型契约。

![第 4 拍](cross-repo-contract-check-catches-ai-generated-drift-i04.png)

**现场：diff 看不见的字节。**

缺逗号这刀看得见，BOM 看不见——它躺在文件第一个字节，编辑器里无影无踪，JSON.parse 却会在「{」前直接抛错。

修复提交把两个根因写得分明：粘贴插入时被替换的锚行原带逗号、新块尾行无逗号，紧跟原下一键；32d48c15 起写入时加了 BOM，历史文件本无 BOM。

```diff
       "PasteLossMetadata": "网页元数据",
       "PasteLossImage": "图片",
       "PasteLossUnknown": "未识别标签",
-      "PasteLossOther": "其他"
+      "PasteLossOther": "其他",
       "GitSyncPullLabel": "拉取",
```

锚行逗号丢失、新块尾行光秃、文件头凭空多出 BOM——这是字符串替换式编辑的典型指纹：按锚点定位、整块覆写，边界处的标点和编码从不回头看。生成器不会犯这种错，它每次都从头写全文件。

![第 5 拍](cross-repo-contract-check-catches-ai-generated-drift-i05.png)

**同一类前科，11 月就有三起。**

11-16：Language.cs 键序偏离生成序，CI 契约检查漂移，重生成对齐。11-25：五工程迁移后设计契约脚本还指着旧库仓路径——--check 对着不存在的文件报漂移，design-gate 连红的根因。

修复时顺带全量再生成，备注扎心：此前手改绕过生成器，契约漂移只有 CI --check 能抓。11-22 那次更凶：库内四个语言 JSON 被写成双 BOM——这份文件不在 CI 门禁的路径清单里，漂移直接溜进运行时。

JsonDocument.Parse 在第二个 BOM 处抛错又被静默吞掉，右键菜单整排吐出键名，翻译集体失踪。

![核查卡](cross-repo-contract-check-catches-ai-generated-drift-i06.png)

**写在最后。** 三条能搬走的：

一、生成物禁手改。加文案就跑生成器，别替生成器写它的输出——键序、缩进、字节形态，规范形态只属于工具。

二、字节也是契约。BOM、逗号、键序，diff 里看不见的字节照样能让 JSON.parse 抛错；比对要归一字节，修复要「复原原始字节形态」。

三、门禁要和编辑同频。只在 CI 跑的检查，漂移只能等下一次 CI 现形——AI 写得越快，越等不起；契约 --check 理应进本地推送门禁的清单。

这套契约门禁在开源的 Vex 里落地（design-gate.yml 与 scripts/sync_native_locales.cjs、sync_native_design.cjs）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [design-gate.yml](https://github.com/dotnet9/Vex/blob/main/.github/workflows/design-gate.yml)：CI 原型门禁的完整定义，契约 --check 的实际运行位置
- [Vex design 目录说明](https://github.com/dotnet9/Vex/blob/main/design/README.md)：唯一样式事实源与生成物「禁止手写」的仓库纪律
- [sync_native_locales.cjs](https://github.com/dotnet9/Vex/blob/main/scripts/sync_native_locales.cjs)：I18n 契约生成与 --check 比对的实现
- [Vex](https://github.com/dotnet9/Vex)：这次连红与修复所在的仓库
