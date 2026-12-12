---
title: "17/37 · 长文滚动：别从第一块开始加"
slug: vex-long-doc-scroll-prefix-index
description: "上千块的长文，每帧滚动都在问「第 N 块的顶边在哪」，旧代码每次都从第一块累加。9 张插画讲清前缀和怎么把累加变成查表、二分判定的两种问法、索引什么时候该重建，以及同一个模板在仓库里的三次复用。"
date: 2026-12-12 09:30:00
lastmod: 2026-12-12 09:30:00
cover: 2026/12/vex-long-doc-scroll-prefix-index-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Avalonia
tags:
  - Avalonia
  - C#
  - 性能优化
  - 二分查找
  - UI 虚拟化
draft: false
---

![封面](vex-long-doc-scroll-prefix-index-cover.svg)

我们有一个 .NET 桌面应用，阅读视图是虚拟化的：一篇上千块的长文，屏幕上只挂着视口附近那几十个块，其余的只留一个高度数字占位。

![第 1 拍](vex-long-doc-scroll-prefix-index-i01.png)

拖动滚动条时，程序要反复回答两个问题：视口顶端压着第几块，第 N 块的顶边在哪。前者用来记阅读位置、定锚点，后者用来算锚点位移。

旧代码每次都从第一块开始加。取第 i 块的顶边是这样的（`WindowedStackPanel.cs`，提交 8aea8e93 之前）：

```csharp
public bool TryGetItemTop(int index, out double top)
{
    top = 0;
    if (index < 0 || index >= _entries.Count)
    {
        return false;
    }

    for (var i = 0; i < index; i++)
    {
        top += BandSize(i) + Spacing;
    }

    return true;
}
```

![第 2 拍](vex-long-doc-scroll-prefix-index-i02.png)

问一次是 O(i)：取第 999 块的顶边要加 999 次。调用方更糟，滚动处理器找锚点时对每个已量测的块都问一遍，最坏是 n²。

**基础一：前缀和。** 2026-11-24 的提交顺着文档把高度加一遍，边加边记，第 i 格存的就是第 i 块的顶边：

```csharp
// src/CodeWF.Avalonia.Markdown.Lite/Controls/WindowedStackPanel.cs
private void EnsureLayoutIndex()
{
    // ……
    var top = 0d;
    for (var i = 0; i < _entries.Count; i++)
    {
        _itemTops[i] = top;
        top += BandSize(i) + Spacing;
    }
    _layoutIndexDirty = false;
    LayoutIndexBuildCount++;
}
```

![第 3 拍](vex-long-doc-scroll-prefix-index-i03.png)

建表一次 O(n)，之后任何一块的顶边都是一次数组读取。测试里有三块，高度 20、10、20，表就是 0、20、30。

表不能一直用：块高、间距、块数一变它就过期。所以配了一个脏标记，查询时发现标记才重建。

![核查卡](vex-long-doc-scroll-prefix-index-i04.png)

置位的地方都在几何变化处：插入、删除、清空块，每轮量测结束，间距或估高基准变化，缓存高度预填。漏掉一处，表就悄悄错位。

那次提交随 V2.2.2.0 发布，配了 5 条回归。其中一条用计数器数重建：1000 块连查 101 次，索引只建了 1 次；插入一块变 2 次，改间距变 3 次。

![数字卡](vex-long-doc-scroll-prefix-index-i05.png)

第二步才是在表上二分。反过来问「某个偏移落在第几块」，是滚动时最频繁的查询，而表里的顶边只增不减，天然有序。

**基础二：二分判定。** 它找的不是某个值，而是一条分界线：前半段都不满足，后半段都满足。下面是 `WindowedStackPanel.cs` 里 `FindItemStartIndexAtOffset` 的循环体：

```csharp
var low = 0;
var high = _entries.Count - 1;
while (low < high)
{
    var mid = (low + high + 1) / 2;
    if (_itemTops[mid] <= offset)
    {
        low = mid;
    }
    else
    {
        high = mid - 1;
    }
}
```

![第 6 拍](vex-long-doc-scroll-prefix-index-i06.png)

Vex 里有两种问法，中点的取法相反：找「第一个为真」时往下取，找「最后一个为真」时往上取。后者若也往下取，区间只剩两个元素时就不再缩小，循环出不来。

用测试里的数走一遍：顶边表 0、20、30。问「谁的底边盖住 25」，答第 1 块；问「最后一个顶边不超过 29 的」，也是第 1 块。

![第 7 拍](vex-long-doc-scroll-prefix-index-i07.png)

换成 35，第二种问法答第 2 块。还有第三种需求，只要已量测的块：`FindMeasuredItemAtOffset` 从二分结果往后走，问 25 时跳过没量测的第 1 块，答第 2 块。

阅读位置采样就从它起步，不再从第 0 块开始扫。同一个模板，在滚动这条链上一共出现了三次：

![第 8 拍](vex-long-doc-scroll-prefix-index-i08.png)

另外两处：源码行找块，按块起点偏移二分，给没渲染的块估滚动比例，比面板这次还早三天；源码偏移找行号，原来从开头数换行符，后来改成先建行起点表再二分。

表准不准是另一回事：11 月 28 日起未量测的块按类型估高，为的是让总高度首帧就接近真实，这里不展开。要把这套做法搬走，先过四问：

![第 9 拍](vex-long-doc-scroll-prefix-index-i09.png)

**写在最后。** 三条能搬走的：

一、前缀和把「从头顶加到现在」变成一次查表。建表的 O(n) 只付一次，前提是脏标记把所有几何变化都盖住。

二、二分找的是分界线。找第一个为真，中点往下取；找最后一个为真，中点往上取，否则会原地打转。

三、有序加高频，就该想到二分。滚动这类每帧都跑的路径，先数循环次数，再谈常数。

这套索引在开源的 Vex 里落地（阅读视图的虚拟化面板）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [Array.BinarySearch 方法（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/api/system.array.binarysearch)：要求数组有序，复杂度 O(log n)，对应「二分判定」在一般场景的现成写法
- [Vex](https://github.com/dotnet9/Vex)：文中虚拟化面板所在的仓库，对应阅读视图的滚动定位
