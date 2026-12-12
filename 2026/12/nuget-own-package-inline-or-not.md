---
title: "30/37 · 要不要把 NuGet 包内联源码？"
slug: nuget-own-package-inline-or-not
description: "自研 NuGet 包要不要内联进主工程？盘完真实使用面、同族消费与回归面：经典动机全不成立，真痛点是版本列车耦合，拆个版本变量五分钟解决。7 张插画讲完这次完整评估。"
date: 2026-12-12 16:00:00
lastmod: 2026-12-12 16:00:00
cover: 2026/12/nuget-own-package-inline-or-not-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - NuGet
  - C#
  - 桌面应用
  - 依赖管理
draft: false
---

![封面](nuget-own-package-inline-or-not-cover.svg)

Vex 的窗口基类、自研主题、统一提示泡，都来自自家维护的 NuGet 包 CodeWF.Avalonia.Controls。

![第 1 拍](nuget-own-package-inline-or-not-i01.png)

有段时间我们认真讨论过一个念头：把包拆了，源码内联进主工程，从此少一个依赖——理由听着都硬气：不怕断供、不怕废弃、工程图干净。真盘了一轮账，结论是：不清，这篇把账摊开。

**先盘使用面：内联要搬多少东西？** 当时盘出的账约 2500~3000 行。主题子系统三件——ACSemiTheme、StudioTheme、Chrome.axaml，全在 App.axaml 挂着。

![第 2 拍](nuget-own-package-inline-or-not-i02.png)

窗口基类 CodeWFWindow：主窗口和一个 MCP 确认窗拿它当基类，浮动窗口工厂还直接 `new` 它。统一提示泡 ToolTipHelper 最散——XAML 里 93 处、摊在 24 个文件，成文这天再数已经涨到 103 处：

```xml
xmlns:helpers="using:CodeWF.Avalonia.Controls.Helpers"
<!-- GitBranchDeleteConfirmView.axaml：提示泡是声明式的，贴着控件写 -->
helpers:ToolTipHelper.Text="{i18n:I18n {x:Static l:VexL.Close}}"
```

账里还有生成物。仓里现成的先例是 MenuIconGeometry.g.cs：图标几何数据从 Lucide 0.468.0 由脚本批量生成。这种文件复制过来就冻结——上游换色板、补图标，内联方全靠手工追。

![第 3 拍](nuget-own-package-inline-or-not-i03.png)

**再盘消费面：谁在跟这个包走？** 同族应用也在吃它：AvaGithubDesktop 挂 12.1.4.18，QuickApp 挂 12.1.4.25，Vex 挂 12.2.0.1。一个包喂三个应用，三条版本线。

内联等于让 Vex 从这份共享源码里分叉，给现役的「互为副本」再添一份——双维护从此开始倒计时：

```csharp
// 与 Controls/CodeWF.Avalonia.Controls/Controls/WindowedStackPanel.cs 互为副本：
// Markdown 包不依赖 Controls 主工程（斩断 Semi 传递依赖），修改任一侧须评估同步另一侧。
```

![第 4 拍](nuget-own-package-inline-or-not-i04.png)

**然后把经典动机逐条过堂。** 供应与废弃风险：包在自家 MIT 仓库里，断供只发生在自己不想干了——不成立。AOT 裁剪：自家包自己能加注记、能修，轮不到靠内联解决——不成立。

回归风险是真的，但方向反了：包的视觉层本来就是测试覆盖最弱的一层。内联进主仓，这些回归直接砸进主工程——风险变大，不是变小。

![第 5 拍](nuget-own-package-inline-or-not-i05.png)

**那真正的痛点在哪？版本列车耦合。** 三个自研包共用一个 $(CodeWFAvaloniaVersion)，一动全动：

```xml
<CodeWFAvaloniaVersion>12.2.0.1</CodeWFAvaloniaVersion>
<!-- Directory.Packages.props：一个变量拽三个包 -->
<PackageVersion Include="CodeWF.Avalonia.Controls" Version="$(CodeWFAvaloniaVersion)" />
<PackageVersion Include="CodeWF.Avalonia.DataGrid" Version="$(CodeWFAvaloniaVersion)" />
<PackageVersion Include="CodeWF.Avalonia.Lang" Version="$(CodeWFAvaloniaVersion)" />
```

![数字卡](nuget-own-package-inline-or-not-i06.png)

而且真出过版本线事故：废线 12.2.51 带着面板宽度回归，金丝雀单测钉住 width=0，只能回退等修；nuget.org 上 12.2.52 至今仍 listed，SemVer 排序压过新线 12.2.0.x，工具报「最新版本」会误报。

痛点真实，解法却便宜：拆独立版本变量，或加注释护栏，五分钟的事。犯不着为它动「包还是内联」这个层面的结构。

![第 7 拍](nuget-own-package-inline-or-not-i07.png)

**所以答案是分层。** 11 月 18 日那次架构迁移就是按这个逻辑切的：高频改动区随仓迭代——Markdown 五个工程源码进仓，月月在动；成熟稳定区走包——Controls/Lang/DataGrid/Toolkit，升级等于改版本号。

反向案例也一致：Vex 专属的状态徽章、缩放坞，10 月底从独立工程迁回了主工程——只伺候一个应用的控件，进仓不进包。

决策清单四条：改频率，月月在动的进仓；消费面，多应用共用的走包；生成物占比，生成物多的连生成链一起搬，搬不动别搬；回归面，测试覆盖最弱的区域，别让主仓直接吸收。

**写在最后。** 三条能搬走的：

一、去依赖的动机要逐条过堂：断供、废弃、裁剪，对自家维护的包全不成立；要盘的是使用面、消费面、生成物，不是盘感觉。

二、内联即分叉：共享包被任何一个应用复制源码，双维护就开始倒计时；「互为副本」注释是分叉的现场证据，见到先问要不要合并。

三、真实痛点常在版本管理层：拆个版本变量五分钟，比动依赖结构便宜两个数量级——先治疼，再谈爱恨。

这次评估发生在开源的 Vex 里（MIT）。[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，高频改动区的代表见前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [Central Package Management（Microsoft Learn）](https://learn.microsoft.com/en-us/nuget/consume-packages/central-package-management)：$(CodeWFAvaloniaVersion) 所在的中央版本表机制，一个变量拽三包的底座
- [Vex](https://github.com/dotnet9/Vex)：账单与分层决策所在的仓库，迁移提交 c466b81e
