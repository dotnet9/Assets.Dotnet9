---
title: "22/37 · 大图不再卡正文：后台解码"
slug: vex-image-background-decode-remote-cache
description: "图片解码从 UI 线程搬进后台：像素宽 × 高 × 4 字节的内存账、DecodeToWidth 分桶只降不升（4000px 截图稳态 48MB→约 3MB，按公式算）、失败负缓存 30 秒与远程磁盘缓存「从未启用」的修复。基础讲透，落到 Vex 的两笔真实提交。"
date: 2026-12-12 12:00:00
lastmod: 2026-12-12 12:00:00
cover: 2026/12/vex-image-background-decode-remote-cache-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Avalonia
tags:
  - Avalonia
  - C#
  - 性能
  - 缓存
  - 内存
draft: false
---

![封面](vex-image-background-decode-remote-cache-cover.svg)

我们的阅读视图里挂着一篇长文档，塞了几张截图。拖动滚动条，正文一顿一顿地跳——卡的既不是解析，也不是排版，是图片解码。

![第 1 拍](vex-image-background-decode-remote-cache-i01.png)

在 Avalonia 里，`new Bitmap(stream)` 这一行做的事，是把压缩过的 PNG、JPEG 还原成未压缩的像素阵列。还原出来的东西有多大，文件说了不算，得按像素算。

**先算账：像素宽 × 高 × 4 字节。** 32 位位图每像素 4 字节，红绿蓝加透明通道各占一个。一张 4000×3000 的截图，全量解码就是 4000×3000×4 = 48MB——文件本身才几 MB，差出来的全是像素账。

![数字卡](vex-image-background-decode-remote-cache-i02.png)

账算清楚，路子就两条：少解码，或者别在 UI 线程解码。Vex 用两笔提交，把两条都做了，下面从基础讲到落地。

**第一笔：解码下后台。** 11 月 24 日的提交（随 V2.2.2.0 发布）把图片读取、光栅化、位图解码整体搬进 `Task.Run`，就绪后回 UI 线程落位补绘；加载先查进程内字节缓存，远程图默认上限 32MB。核心结构长这样：

```csharp
return await Task.Run(() =>
{
    cancellationToken.ThrowIfCancellationRequested();
    var previewBytes = previewEncoder is null
        ? ResolvePreviewBytes(cacheKey, source, cacheGeneration)
        : previewEncoder(source);
    using var stream = new MemoryStream(previewBytes);
    var bitmap = bitmapDecoder is null ? new Bitmap(stream) : bitmapDecoder(previewBytes);
    var frameCount = source.IsGif ? CountGifFrames(source.Bytes) : 1;
    return new PreparedMarkdownImage(bitmap, previewBytes, frameCount);
}, cancellationToken);
```

![第 2 拍](vex-image-background-decode-remote-cache-i03.png)

线程亲和有测试钉着：编码、解码线程都不是 UI 线程，也不挂 SynchronizationContext；回 UI 落位核对版本号，过期位图直接丢弃。缓存键也在这笔重做：本地文件键带上文件长度与写入时间，文件一改、键就换。

**第二笔：分桶解码。** 11 月 30 日的提交（随 V2.2.2.2 发布）新增一个纯函数：已知原图宽和显示宽线索，算出该解码到多宽。桶一共五档，只降不升：

```csharp
internal static readonly int[] Buckets = [480, 768, 1024, 1440, 2048];
public static int? SelectTargetWidth(int? naturalWidth, double? displayWidth, double renderScaling = 1)
{
    // …原图宽未知（null 或非正）返回 null：首看走全尺寸解码
    var scale = renderScaling > 0 ? renderScaling : 1;
    var desired = displayWidth is { } width && width > 0
        ? width * scale
        : Math.Min(natural, Buckets[^1]);
    if (desired >= Buckets[^1])
    {
        // 有明确显示宽：容器确实宽，保持原图宽；无线索（displayWidth 缺省）：按桶顶封顶。
        return displayWidth is null ? Math.Min(natural, Buckets[^1]) : natural;
    }
    // …桶间向上取桶、低于最小桶按需精确、永不放大原图
}
```

![第 3 拍](vex-image-background-decode-remote-cache-i04.png)

桶间向上取桶保证清晰度：显示宽 860 就取 1024 桶。三条补则写在同一个函数里：低于最小桶按需精确，显示宽 300 就解码 300；达到桶顶保持原图宽，不为超宽容器无上限放大内存；没有显示宽线索时，按桶顶 2048 封顶。

显示宽线索从哪来？尺寸缓存里的原图宽，配「上次测量内容宽 × 渲染缩放」；首看没有缓存就返回 null 走全尺寸解码，解完回填，从第二次起稳吃红利。缓存还持久化成 image-dimensions.tsv，重启后首轮量测就是正确高度。

![第 4 拍](vex-image-background-decode-remote-cache-i05.png)

全量解码 4000×3000 是 48MB；落到 1024 桶，等比缩到 1024×768，就是约 3MB。提交信息和更新日志里写的「48MB→约 3MB」，就是这笔公式账，不是剖析器读出来的实测值。

策略本身有 8 个用例钉死（只降不升、桶间向上、达桶顶保持原图），分桶解码测试拿 160×80 的 PNG 验证：按 80 解码正好 80×40。加上负缓存 TTL、失败接线，共新增 11 例，Markdown.Tests 446 项全绿。

![数字卡 2](vex-image-background-decode-remote-cache-i06.png)

后台管线里还有一笔小账：SVG 和 GIF 的静态预览字节按缓存键复用，被回收后重新物化的图片块直接跳过解析与光栅化。别小看这一步——重物化是长文档滚动的日常。

**接着是失败负缓存。** 长文档滚动时，图片块解体又重物化，每次重建都从头走一遍加载；失败图最冤——404、断网、文件损坏，明知会失败还是反复打网络。命中负缓存就直接展示失败占位：

```csharp
// 失败负缓存命中：TTL 内不再发起加载（虚拟化重物化不重复打网络），直接展示失败占位。
if (IsNegativeCached(cacheKey))
{
    await ShowFallbackAsync(
        version,
        string.Format(MarkdownLocalization.GetResource(MarkdownL.ImageLoadFailed), AltText ?? source));
    return;
}
```

![第 5 拍](vex-image-background-decode-remote-cache-i07.png)

负缓存 30 秒：失败记下时间戳，TTL 内不再发起加载；成功立即移除记录，显式刷新清空。时钟和 TTL 做成 internal 钩子，测试把钟一拨就能验证过期与清理。

**然后是磁盘缓存的启用修复。** 分桶那次提交查出一个尴尬事实：`CacheDirectory` 从未被设置——逻辑写得齐全，磁盘缓存却从上线起一次都没启用过，远程图每次都重新下载。修复是宿主启动时设一行：

```csharp
// 远程图片磁盘缓存（此前一直未启用=每次重新下载）：二次打开/断网可看，与内存 LRU 配合。
CodeWF.Avalonia.Markdown.MarkdownImageDiskCache.CacheDirectory = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData), "Vex", "image-cache");
```

![第 6 拍](vex-image-background-decode-remote-cache-i08.png)

磁盘缓存的键是 `remote|` 加 URL，SHA256 后落成文件名；写入用临时文件加 Move 的原子写，避免并发读到半截文件。所有 IO 尽力而为：损坏、被清理，只表现为缓存未命中，不影响图片加载。

**最后把失效收口。** 内存侧是两个按字节计费的 LRU：原图字节缓存上限 128MB、预览字节 64MB，超限从最老的开始丢。显式刷新统一走一个入口：世代号加一，内存、负缓存、磁盘一并清空，旧世代的写入直接拒绝。

![第 7 拍](vex-image-background-decode-remote-cache-i09.png)

**写在最后。** 三条能搬走的：

一、解码的内存账永远按像素算：宽 × 高 × 4 字节。文件几 MB，解码可能几十 MB，先算账再谈优化。

二、降采样在解码时做（`DecodeToWidth`），并且只降不升：桶向上取保清晰，达桶顶保持原图，不为超宽容器无上限放大内存。

三、失败也是一种要缓存的状态：负缓存挡住重试风暴；刷新收口一个入口，世代号拒绝旧写入回填。

这套管线在开源的 Vex 里落地（正文图片的后台解码、分桶与三层缓存）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [Bitmap 源码（Avalonia GitHub）](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.Base/Media/Imaging/Bitmap.cs)：`DecodeToWidth` 在解码阶段按目标宽降采样——文中分桶解码的底座
- [《流式 Markdown 渲染 177× 提速：冻结前缀 + 尾部容错》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)：同一渲染管线的前情，图片模块挂在增量渲染之上
- [《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)：图片管线宿主的 NativeAOT 前情
- [Vex](https://github.com/dotnet9/Vex)：分桶策略、磁盘缓存与负缓存的实现仓库
