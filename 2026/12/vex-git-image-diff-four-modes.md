---
title: "20/37 · 图片对比：四模式一次做齐"
slug: vex-git-image-diff-four-modes
description: "图片不能逐行 diff：8 张插画讲完并排、滑动、洋葱皮、差值四模式——归一化画布怎么把不同尺寸的图叠齐，后台合成加世代号怎么防旧图串位，滑块裁剪为什么走 code-behind。"
date: 2026-12-12 11:00:00
lastmod: 2026-12-12 11:00:00
cover: 2026/12/vex-git-image-diff-four-modes-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - Git
  - C#
  - SkiaSharp
  - Avalonia
draft: false
---

![封面](vex-git-image-diff-four-modes-cover.svg)

Git 面板里点开一个代码文件，加减号排得整整齐齐。点开一张图呢？行没了，只剩一行「二进制文件，不展示文本对比」。

![第 1 拍](vex-git-image-diff-four-modes-i01.png)

图片的「变」不在字符上：像素挪了、字节涨了、尺寸改了，行级 diff 使不上劲。GitHub Desktop 有现成答案——并排、滑动、洋葱皮、差值四模式，Vex 照这个思路一次做齐，注释里明写「参考 GitHub Desktop」。

认图不靠猜：按扩展名收编 png、jpg、jpeg、gif、webp、ico、bmp 七类，从 HEAD 和工作区各开一个流成对交出；历史页签是父提交对当前提交，新增删除一侧为 null。集合口径与二进制黑名单里的图片一致。

![第 2 拍](vex-git-image-diff-four-modes-i02.png)

**先看最朴素的 2-up。** 左右两卡片各画一版，脚下各挂一行「宽×高 · KB」。顶部汇总抄 GitHub Desktop 口径：`Diff: +14.5 KiB (159%)`；宽高与字节序列全同，就明说「像素相同，仅元数据变化」。

单侧缺失同样有交待：新增的图标「新增图片」，删掉的标「已删除图片」，信息行顺带补上现存那一侧的宽高字节，2-up 的脚注留空即可；面板照常出现，不落占位行。

![第 3 拍](vex-git-image-diff-four-modes-i03.png)

**坑一：尺寸不同，叠不齐。** 滑动、洋葱皮、差值都要把两版图叠起来，叠的前提是等尺寸。旧图 512×512、新图 640×640，直接上下一压，右下角全是错位出来的假差异。

Vex 的解法叫归一化画布：取两边宽高的较大值拼一张透明画布，源图画上去，左上角对齐。

```csharp
private static SKBitmap? NormalizeToCanvas(SKBitmap? source, SKBitmap? other)
{
    if (source is null) return null;
    var width = Math.Max(source.Width, other?.Width ?? 0);
    var height = Math.Max(source.Height, other?.Height ?? 0);
    if (width == source.Width && height == source.Height) return source;
    using var surface = SKSurface.Create(new SKImageInfo(width, height));
    var canvas = surface.Canvas;
    canvas.Clear(SKColors.Transparent);
    canvas.DrawBitmap(source, 0, 0);
    using var snapshot = surface.Snapshot();
    return SKBitmap.FromImage(snapshot);
}
```

尺寸恰好相同时直接复用源图，连拷贝都省。三个叠加模式吃的都是这两张归一化成品——对齐做一次，处处像素级。

![第 4 拍](vex-git-image-diff-four-modes-i04.png)

**差值：黑就是没变。** Difference 最「数学」：`SKBlendMode.Difference` 逐通道混合，官方文档的解释是「较暗者从较亮者中减去」——相同的通道结果归零变纯黑，动过的地方亮起来。

```csharp
private static SKBitmap? BlendDifference(SKBitmap? oldBitmap, SKBitmap? newBitmap)
{
    if (oldBitmap is null || newBitmap is null) return null;
    using var surface = SKSurface.Create(new SKImageInfo(oldBitmap.Width, oldBitmap.Height));
    var canvas = surface.Canvas;
    canvas.Clear(SKColors.Transparent);
    canvas.DrawBitmap(oldBitmap, 0, 0);
    using var paint = new SKPaint { BlendMode = SKBlendMode.Difference };
    canvas.DrawBitmap(newBitmap, 0, 0, paint);
    using var snapshot = surface.Snapshot();
    return SKBitmap.FromImage(snapshot);
}
```

一眼扫过去：黑的一大片说明没动，亮点就是改动落点。重新压缩、格式转换这类「看着差不多」的提交，一眼定性；任一侧缺失时差值不合成，这格留空。

![第 5 拍](vex-git-image-diff-four-modes-i05.png)

**坑二：慢解码追上快切换。** 解码合成不能占 UI 线程，Vex 把全部 Skia 活儿塞进 `Task.Run`，UI 只收成品；Skia 位图和 Avalonia 的 `Bitmap` 不是一家，编码成 PNG 绕一道再解回来。

真正的坑是竞态：快点两下变更列表，png 还在后台解，xlsx 已选中，解码回来一回写，旧图串位到新条目上。解法是世代号（epoch）：每次解码领一个号，回写前对号，对不上丢弃——旧结果静默消失，界面只是等下一次解码。

```csharp
_imageDiffEpoch++;
var epoch = _imageDiffEpoch;
// …读出新旧字节，随后：
_ = Task.Run(() =>
{
    // 全部 Skia 合成留在后台线程：归一化画布、差值混合、PNG 编码
    // …
}).ContinueWith(t =>
{
    if (epoch != _imageDiffEpoch) return; // 已切换选中项：丢弃过期结果
    // …回填 OldImage / NewImage / DiffImage …
}, CancellationToken.None, TaskContinuationOptions.OnlyOnRanToCompletion, uiScheduler ?? TaskScheduler.Default);
```

![第 6 拍](vex-git-image-diff-four-modes-i06.png)

**坑三：裁剪绑 VM，绑不动。** Swipe 是上层旧版按滑块比例横向裁剪、底下露出新版。裁剪矩形要用「渲染出来的实际像素宽」，而 `Bounds` 是控件的布局信息，VM 无从知晓——绑定只认 VM 属性，这条路天生不通。

所以这段走 code-behind：滑块值变、图片 SizeChanged、面板重新可见，三个时机都重算一次 Clip。

```csharp
/// <summary>上层旧版本按滑块比例保留左侧区域，其余露出底层新版本。</summary>
private void UpdateSwipeClip()
{
    var width = SwipeOldImage.Bounds.Width;
    if (width <= 0) return;
    var ratio = Math.Clamp(ModeSlider.Value / 100.0, 0, 1);
    SwipeOldImage.Clip = new RectangleGeometry(new Rect(0, 0, width * ratio, SwipeOldImage.Bounds.Height));
}
```

![第 7 拍](vex-git-image-diff-four-modes-i07.png)

这套显隐本身还踩过一个返回值的坑，那是另一篇短篇的事。解码回调也顺带修过一处：按宿主路由——无同步上下文的宿主（MCP 无头测试）落默认调度器内联回写，不再抛同步上下文异常。

防回归靠仓库自带的运行时验证框架：image-switch 场景程序化构造真窗口，选 png 等解码、断言进入图片对比态，切 xlsx 留 300 毫秒串位窗口，再断言状态位已清、视觉树里「旧版本」「新版本」两张卡片真的不可见。

![核查卡](vex-git-image-diff-four-modes-i08.png)

全过才打印一行 `GIT-IMAGE-SWITCH PASS`，显隐回归从此钉死在门禁里。

**写在最后。** 三条能搬走的：

一、图片 diff 先选看法。并排看尺寸与字节脚注，滑动看渐进，洋葱皮看错位残影，差值看改动落点——四个模式各答一个问题，并排最直观，差值最快定位。

二、不同尺寸，先归一化再叠加。取并集尺寸、左上对齐的画布是位图对齐的通用手法，图层合成的 canvas 是同一套思路，成本一次，处处受益。

三、后台回写要带世代号。先对号再回写，对不上丢弃——快速切换场景下防旧数据串位的标准姿势，宁可不画，不能画错。

图片对比四模式已随 v2.4.0.0 发布，落在开源的 Vex 里（Git 面板修改列表与历史对比）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [SKBlendMode 枚举（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/api/skiasharp.skblendmode)：Difference=「较暗者从较亮者中减去」
- [desktop/desktop](https://github.com/desktop/desktop)：GitHub Desktop 源码仓，四模式形态出处
- [SKBitmap.Decode 方法（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/api/skiasharp.skbitmap.decode)：字节解码、出错返回 null
- [Vex](https://github.com/dotnet9/Vex)：四模式与归一化画布落地的仓库
