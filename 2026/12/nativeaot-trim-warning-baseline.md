---
title: "32/37 · AOT 裁剪警告：只许少不许多"
slug: nativeaot-trim-warning-baseline
description: "NativeAOT 发布日志里的 IL2xxx 裁剪警告怎么管：一份每 RID 基线文件锁住上限，超出即构建失败；降到基线以下就主动收紧。156 条收到 135、又随 Svg.Model 回到 136——升降都有案可查的棘轮流程，与三类真实修法。"
date: 2026-12-12 17:00:00
lastmod: 2026-12-12 17:00:00
cover: 2026/12/nativeaot-trim-warning-baseline-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - NativeAOT
tags:
  - NativeAOT
  - C#
  - Trimming
  - CI
draft: false
---

![封面](nativeaot-trim-warning-baseline-cover.svg)

NativeAOT 发布跑完，日志尾部总有一串 `warning IL2xxx`：黄色、不挡构建，多数人就放它过去了。

Vex 的发布链没放过：10 月 28 日起，警告被逐条数出来、记进基线文件，超过基线，发布直接失败。

![第 1 拍](nativeaot-trim-warning-baseline-i01.png)

**先把警告讲明白。**

NativeAOT 发布要裁剪：静态分析从入口出发，把够不到的代码裁掉，体积才下得来。分析器看不见的路径——反射、运行时代码生成——被标成 IL2xxx 警告。

IL2026 是「目标成员声明了 RequiresUnreferencedCode」，IL3050 是「RequiresDynamicCode，AOT 无法动态生成代码」。每条警告都是一句直译：这条路裁剪后可能走不通。

![数字卡](nativeaot-trim-warning-baseline-i02.png)

首次实测 145 条（win-x64）：IL3050×62、IL2026×62、IL2104×8、IL3053×5、IL2075×4、IL3000×3、IL2007×1。

此前从没量过——反射元数据全保全也压不住应用自身反射路径的警告，145 当即记为基线。

**门禁：数出来，比基线。**

实现就一段，收在 scripts/publish.ps1 的尾部：

```powershell
$trimWarnings = @(Select-String -LiteralPath $publishLog -Pattern 'warning IL\d+' -AllMatches)
$baselineFile = Join-Path $PSScriptRoot "aot-trim-warning-baseline.txt"
$baseline = $null
# ……从基线文件读「win-x64=136」这样的行（每 RID 一行）……
if ($null -eq $baseline) {
    # ……基线未收录的 RID：只提示，不拦截……
} elseif ($trimWarnings.Count -gt $baseline) {
    $trimWarnings | Select-Object -First 10 | ForEach-Object { Write-Host $_.Line -ForegroundColor Red }
    throw "AOT 零回归门禁失败：$RuntimeIdentifier 出现 $($trimWarnings.Count) 条 IL 裁剪警告，超过基线 $baseline（详见 $publishLog）"
} elseif ($trimWarnings.Count -lt $baseline) {
    Write-Host "AOT 门禁提示：$RuntimeIdentifier 裁剪警告降至 $($trimWarnings.Count) 条（基线 $baseline），可下调 scripts/aot-trim-warning-baseline.txt 收紧门禁。" -ForegroundColor Green
}
```

三种结局：超过基线，构建失败；低于基线，提示下调收紧；没收录的 RID 只提示。变少是好事，好事要当场锁定——这个「零裁剪警告当门禁」的思路，脚本注释里写明借鉴自 StreamMark。

![第 3 拍](nativeaot-trim-warning-baseline-i03.png)

它在哪跑？本地发布脚本自带；推 `v*` tag 时 CI 的 release.yml 五个 RID 矩阵全走同一个 publish.ps1；pre-push 钩子推 tag 前先跑一遍同源的 win-x64 发布门禁。三层同一把尺。

**基线的六次变动。**

![第 4 拍](nativeaot-trim-warning-baseline-i04.png)

145（10-28 设线）→ 149（10-29）：依赖 CodeWF.Avalonia 12.2.26 改变裁剪可达性，Watermark 既有的六条反射绑定进了 IL3050 清单——本轮没加一条绑定，基线随依赖上调。149 不体面，但谎报更不体面。

→ 135（11-11）：MCP 协议层迁官方 C# SDK，自研线协议与源生成条目下线，反射面变小。→ 156（11-17）：改从源码编译库，包边界曾遮住的注记缺口现形——上调附原因：下次列车补注记收敛。

**修法一：反射绑定改编译绑定。**

10 月 30 日门禁第一次咬人：157 > 149，红。出处是状态栏两枚缩放坞——此前图省事挂了 `x:CompileBindings="False"`，四条反射绑定各产出 IL2026 + IL3050，共 8 条。

```diff
-  <vex:VexZoomDock x:Name="ReadingZoomDock" VerticalAlignment="Center" x:CompileBindings="False"
+  <vex:VexZoomDock x:Name="ReadingZoomDock" VerticalAlignment="Center"
+                   x:DataType="wpvm:MarkdownPreviewViewModel"
                    IsVisible="{Binding ShowStatusZoom}"
```

删「关编译绑定」，把 `x:DataType` 指准 ViewModel，8 条当场消失，回到基线内。反射绑定是 IL2026/IL3050 最常见的自家货源：绑定表达式靠反射解析，裁剪器看不见它。

![第 5 拍](nativeaot-trim-warning-baseline-i05.png)

**修法二：依赖升级，警告白降。**

11 月 21 日全量核查升级（Semi.Avalonia、SkiaSharp 4.159.0-rc、HarfBuzzSharp 15.0.0-rc、Toolkit），应用代码一行没动，实测警告 156 → 135。

同一天基线下调收紧（156 → 135）。警告是全链路的账：你的清单里也记着依赖的债，依赖还债，你跟着受益。

![第 6 拍](nativeaot-trim-warning-baseline-i06.png)

**修法三：修不掉的，记录在案。**

12 月 11 日为救纯净 Win7 启动，渲染基线退回 SkiaSharp 3.119.4，Svg.Model 5.1.1 带回两处 IL2026：TypeDescriptor.GetConverter。

调用处自带 try/catch 兜底，裁掉了只是退化，不会炸。基线 135 → 136，一条换一个记录在案的理由。

![第 7 拍](nativeaot-trim-warning-baseline-i07.png)

**写在最后。** 三条能搬走的：

一、IL2xxx 是裁剪器递来的账单——先量出来再谈治理，没量过就等于裸奔。

二、基线是棘轮：超过即红拦住变坏，低于就下调锁死收益。上调必须附理由，下调要主动——「只许少不许多」是流程，不是口号。

三、修法排序：反射绑定改编译绑定，先清自家货源；依赖升级白捡的收紧当天落账；实在修不掉的写进提交和基线，让每条警告都有主。

这套门禁在开源的 Vex 里落地（scripts/publish.ps1 + scripts/aot-trim-warning-baseline.txt）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)、[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)。

**参考**

- [Fixing trim warnings（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/core/deploying/trimming/fixing-warnings)：IL2026/IL3050 等裁剪与 AOT 兼容警告的官方处置指引
- [IL2026 警告（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/core/deploying/trimming/trim-warnings/il2026)：RequiresUnreferencedCode 成员被调用的警告定义
- [Trimming options（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/core/deploying/trimming/trimming-options)：PublishTrimmed 与裁剪分析的开关与行为
- [NativeAOT 文档](https://learn.microsoft.com/dotnet/core/deploying/native-aot/)：AOT 发布方式与兼容性限制
- [Vex](https://github.com/dotnet9/Vex)：门禁脚本与基线文件所在的仓库
