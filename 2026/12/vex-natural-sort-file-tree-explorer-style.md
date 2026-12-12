---
title: "26/37 · 文件树排序：10 夹在 1 和 2 之间"
slug: vex-natural-sort-file-tree-explorer-style
description: "7 张插画讲清文件树的自然排序：字典序为什么不近人情、自然序比较器怎么写、并列时怎么定局，以及 Vex 文件树里一次「基建早就在」的修复。"
date: 2026-12-12 14:00:00
lastmod: 2026-12-12 14:00:00
cover: 2026/12/vex-natural-sort-file-tree-explorer-style-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - C#
  - 字符串比较
  - 自然排序
  - 算法
draft: false
---

![封面](vex-natural-sort-file-tree-explorer-style-cover.svg)

我们的 Markdown 编辑器有一棵文件树。用户截了张图：一排「0-」「1-」「2-」「9-」「10-」开头的文档，「10-」夹在了「1-」和「2-」中间。

![第 1 拍](vex-natural-sort-file-tree-explorer-style-i01.png)

程序没出错，字符串确实就该这么排。要理解它，得先说清比较字符串有几套口径。

**基础：比较字符串有三套口径。** 序数比较逐个码位比，`OrdinalIgnoreCase` 先抹平大小写再比码位；文化敏感比较按某种语言的规则比，同一个程序换个区域可能换一种排法。

![数字卡](vex-natural-sort-file-tree-explorer-style-i02.png)

文件路径这类标识符，微软的建议是用序数比较，稳定又快。字典序的「不合常理」就出在码位上：`-` 是 45，`0` 是 48，`1` 是 49。

比「1-」和「10-」时第一位都是 1，第二位 `-` 小于 `0`，于是「1-」在前；「10-」的第一位又小于 2，所以 1、10、2 这样排了下来。官方文档说得很直白：序数比较是二进制序，结果摆到用户面前可能显得奇怪。

![第 2 拍](vex-natural-sort-file-tree-explorer-style-i03.png)

微软给这个需求留了现成 API `StrCmpLogicalW`，一句话定义：数字按数值算，不当文本。跨平台的托管代码还得自己写，Vex 的 `NaturalStringComparer` 整个文件才 51 行。

它实现的是 `IComparer<string>`。两边都踩到数字时，它把整段数字切出来：

```csharp
if (leftDigit && rightDigit)
{
    var liEnd = li; while (liEnd < left.Length && char.IsDigit(left[liEnd])) liEnd++;
    var riEnd = ri; while (riEnd < right.Length && char.IsDigit(right[riEnd])) riEnd++;
    var leftText = left[li..liEnd].TrimStart('0');
    var rightText = right[ri..riEnd].TrimStart('0');
    var byLength = leftText.Length.CompareTo(rightText.Length);
    if (byLength != 0) return byLength;
    var byText = string.CompareOrdinal(leftText, rightText);
    if (byText != 0) return byText;
    li = liEnd; ri = riEnd;
    continue;
}
```

![核查卡](vex-natural-sort-file-tree-explorer-style-i04.png)

不解析成整数，而是先 `TrimStart('0')`，再比长度、后比序数。去掉前导零之后，位数多的数一定大；位数一样，逐位比就行。再长的数字串也不怕溢出，「01」和「1」算相等。

非数字的部分逐字符比，忽略大小写；全部走完还并列，就补一句序数比较定局：

```csharp
var byChar = string.Compare(
    left[li].ToString(), right[ri].ToString(), StringComparison.OrdinalIgnoreCase);
if (byChar != 0) return byChar;
li++; ri++;
// …（循环走完，有一边到了头）
var byRest = (left.Length - li).CompareTo(right.Length - ri);
return byRest != 0 ? byRest : string.CompareOrdinal(left, right);
```

![核查卡](vex-natural-sort-file-tree-explorer-style-i05.png)

为什么要定局？`OrderBy` 是稳定排序，并列时保留输入顺序，而输入顺序来自枚举，不保证每次一样。「Readme」和「readme」谁在前，得由字符串自己说了算。

**Vex 实例：一次「基建早就在」的修复。** 文件列表有五键排序，比较器在 2026 年 10 月 29 日就写好了，却只有「自然排序（降序）」一个键在用。其余名称排序仍是 `StringComparer.OrdinalIgnoreCase`，也就是开头那棵树。

![第 3 拍](vex-natural-sort-file-tree-explorer-style-i06.png)

12 月 1 日的修复只做两件事：给比较器补一个 `Ascending` 静态实例，把四处调用点换过去。文件夹排在文件前面的语义没动：

```csharp
// 文件树子项按资源管理器式自然序：数字段按数值（1、2、…、10），文件夹在前。
foreach (var childFolder in folder.Folders.Values
             .OrderBy(childFolder => childFolder.Name, Core.Services.NaturalStringComparer.Ascending))
{
    // …
}

foreach (var file in folder.Files.OrderBy(file => file.Name, Core.Services.NaturalStringComparer.Ascending))
{
    // …
}
```

![核查卡](vex-natural-sort-file-tree-explorer-style-i07.png)

测试补了 9 个 [Fact]：6 个钉比较器，3 个钉分组树，截图同款的场景被直接写成了断言。提交信息记的是测试工程 60 条全绿，更新日志登记在 V2.2.2.3。

交个底，还有一处没扫干净。读当前代码，`ShellFilesViewModel.Projection.cs` 里还有三处名称排序仍是 `OrdinalIgnoreCase`——这是静态读码的结论，我没跑应用验证界面表现。

这恰好印证了教训：同一条排序规则散在几个调用点，修一次就容易漏。更稳的做法是把「名称怎么比」收拢成一个入口，调用点只管调用。

**写在最后。** 三条能搬走的：

一、给用户看的名称列表，序数比较是安全默认，但不近人情；数字要按数值比，得自己写自然序比较器。

二、数字段不去解析，去前导零后先比长度再比序数：不溢出，前导零天然等价。

三、凡是忽略大小写的比较器，都要补一个确定的定局规则，否则并列项的顺序由输入决定。

你的文件列表是字典序还是自然序？评论区聊聊。

这个比较器在开源的 Vex 里落地（文件列表的名称排序）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)。同系列前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)。

**参考**

- [在 .NET 中比较字符串的最佳做法（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/standard/base-types/best-practices-strings)：序数比较是二进制序而非词典序，给用户看可能显得奇怪
- [StrCmpLogicalW（Microsoft Learn）](https://learn.microsoft.com/en-us/windows/win32/api/shlwapi/nf-shlwapi-strcmplogicalw)：数字按数值而非文本比较的官方定义，行为可能随版本变化
- [Enumerable.OrderBy（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.orderby)：稳定排序，键相等时保持原顺序——定局规则的必要性
- [Vex](https://github.com/dotnet9/Vex)：文中比较器所在的仓库
