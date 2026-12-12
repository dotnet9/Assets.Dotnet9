---
title: "28/37 · 点进段落就变样？同引擎排版"
slug: vex-same-engine-text-layout-instant-edit
description: "7 张插画讲完：点进段落就变样，根因是编辑框与渲染态各用一套排版引擎，对同一段文本度量不一致。Vex 的解法是先用渲染态同款引擎拿权威断行，再二分反推官方 TextLayout 的 maxWidth——断行逐行一致，行内图片也进了同一条排版流。"
date: 2026-12-12 15:00:00
lastmod: 2026-12-12 15:00:00
cover: 2026/12/vex-same-engine-text-layout-instant-edit-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Avalonia
tags:
  - Avalonia
  - C#
  - TextLayout
  - 排版
  - 即时编辑
draft: false
---

![封面](vex-same-engine-text-layout-instant-edit-cover.svg)

我们在 Vex 里做 Typora 式的即时编辑：正文平时是排版好的段落，点进去就地变成输入框。用户的一封反馈只有一句话——点击不要变样式。

![第 1 拍](vex-same-engine-text-layout-instant-edit-i01.png)

字号、字族、行高这些没变，它们在 V2.2.2.3 那次修复里已经逐项对齐。变的是断行：同一段两行的文字，点击前后折行的位置不一样，眼睛立刻报异常。

先补一堂排版课。Avalonia 里文本断行由 [TextLayout](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.Base/Media/TextFormatting/TextLayout.cs) 完成：给它一段文本、一组字体属性和一个 maxWidth，TextFormatter 逐词量测装行，宽度一到就折——maxWidth 直接决定每一行装得下几个字。

![第 2 拍](vex-same-engine-text-layout-instant-edit-i02.png)

问题就出在这页里住着两个引擎。渲染态的自绘段视图用 IncrementalTextLayout——从流式渲染那套移植的行级增量排版，改一行只从分叉行起重排；编辑框是 TextBox，走官方 TextLayout。两套引擎对同一段文本的度量并不一致（代码注释里记的量级是 ~5%），把同一个 maxWidth 递过去，临界宽度的段落就给出两种断行。

我们试过不换引擎的笨办法：段宽贴齐、宽度 +12、+32 地凑，断点始终复刻不出来。度量差是逐字符累积的，靠调参对齐等于用尺子追影子——根治只有一条路：让编辑框换用渲染态同款引擎。

![第 3 拍](vex-same-engine-text-layout-instant-edit-i03.png)

方案分三步，收在一个自定义的 `IncrementalTextPresenter` 里——继承官方 TextPresenter，IME、滚动、选区逻辑全部白拿，只抢排版这一件事：

```csharp
// CreateTextLayout 主干（// … 省略空文本与缓存清理分支）：
if (string.IsNullOrEmpty(PreeditText))
{
    _authoritative = new IncrementalTextLayout();
    var runProps = new GenericTextRunProperties(
        new Typeface(FontFamily, FontStyle, FontWeight, FontStretch, FontVariations),
        fontRenderingEmSize: FontSize, foregroundBrush: Foreground, cultureInfo: CultureInfo.CurrentCulture);
    var fixedProps = new GenericTextParagraphProperties(runProps, TextAlignment, TextWrapping, ParagraphLineHeight);
    var naturalProps = new GenericTextParagraphProperties(runProps, TextAlignment, TextWrapping);
    _authoritative.Format(new PresenterTextSource(text, runProps), text.Length, _lastConstraint, fixedProps, naturalProps, 0, _authoritativeCache);
}

// 官方 TextLayout（携带 IME 组合、选区覆盖等基类能力）以反推宽度构造。
var drawWidth = ResolveMatchingMaxWidth(layoutText.Length > 0 ? layoutText : text);
```

第一步，先用渲染态段视图同款、同参数的 IncrementalTextLayout 排一遍，拿到**权威断行**——它就是用户点击前看到的那套折行。第二步，二分反推：官方 TextLayout 在什么 maxWidth 下能排出同样的断行。第三步，官方引擎按反推出的宽度构造，断行与权威逐行一致。

![数字卡](vex-same-engine-text-layout-instant-edit-i04.png)

**坑一：二分的判据怎么定。** 「断行一致」不是感觉，是可判定的：行数相同，且每行的 FirstTextSourceIndex（行首字符索引）逐一相等。判松了对不齐，判紧了二分不收敛——大多数段落一次探测就放行，真正要二分的 16 轮钉死。

```csharp
// 快速路径：约束宽下已与权威一致（常见：无差异段落）
if (ProbeMatches(text, _lastConstraint, expected))
{
    return _lastConstraint;
}

// 二分 16 轮：lo=总字符×0.6（必太窄），hi=max(最宽行×2.5, 约束宽×1.5)（必太宽）。
for (var i = 0; i < 16; i++)
{
    var mid = (lo + hi) / 2;
    if (ProbeMatches(text, mid, expected)) hi = mid; else lo = mid;
}

return hi;
```

每次探测都要真构造一个官方 TextLayout 排一遍再比对，用完立刻 Dispose。听着奢侈，但它只发生在排版失效的那一刻，快速路径又拦下了绝大多数段落。

![核查卡](vex-same-engine-text-layout-instant-edit-i05.png)

**坑二：继承拿来了能力，也拿来了失效链。** 属性桥逐项绑过 Text、光标、选区、Font 全家、行高、对齐；IME 组合串由官方输入法客户端直写 `PreeditText`，不用桥。但排版缓存只认基类属性——自有属性 `ImageUrl` 改了不触发重排，得走显式的 `RefreshExternalInputs`。

度量对上了，行框还要对上。

```csharp
// 段视图 LineHeight 绑定主题（MarkdownViewer.ParagraphLineHeight，默认 28），
// 但主题延迟生效时控件值可能是 NaN——直接从宿主 Viewer 读绑定源兜底，
// 否则编辑框落到自身默认行距（紧），点击后两行挤紧=「行距变了」（真机对比截图实锤）。
if (double.IsNaN(previewLineHeight) && _preview is not null)
{
    previewLineHeight = _preview.GetValue(MarkdownViewer.ParagraphLineHeightProperty);
}

// 旧固定 MinHeight（1.6×字号）高于单行行框，TextBox 垂直居中使文字位移 2~3px
// （「点击后文字动了/变样式」的微移来源）——编辑框高度贴段视图实际行框：
if (!double.IsNaN(previewLineHeight) && previewLineHeight > 0)
{
    _editor.MinHeight = previewLineHeight;
}
```

![第 4 拍](vex-same-engine-text-layout-instant-edit-i06.png)

**第 1.5 步：行内图片也进这条流。** 与文字同段的软换行图，旧管线是叠绘在文字之上，新 presenter 下得另找出路。答案是让图片参加排版：排版源里把图片语法区间换成一个 U+FFFC 对象替换符，TextFormatter 走到这个位置，就向文本源索取一个 drawable run。

```csharp
// 命中图片占位区间：返回 drawable run（TextFormatter 把它当作单个对象字符）
if (textSourceIndex >= imageStart && textSourceIndex < imageStart + 1)
{
    return new InlineImageDrawableRun(image, double.PositiveInfinity);
}
if (textSourceIndex == imageStart + 1)
{
    // 占位符之后：剩余文本（图片 run 的 TextSourceLength=1 已被消费）
    var rest = text[(imageStart + 1)..];
    return rest.Length == 0 ? null : new TextCharacters(rest.AsMemory(), props);
}
if (textSourceIndex < imageStart)
{
    var head = text[..imageStart];
    return head.Length == 0 ? null : new TextCharacters(head.AsMemory(), props);
}
return null;
```

位图本体的绘制不在 presenter 里——它的 Render 方法被基类密封了。块视图在旁边挂一个 Image 兄弟控件，按 presenter 暴露的占位矩形定位，URL 注入、失效、定位全在 LayoutUpdated 流程内自洽。行高不够时，增量排版的自然行高回退机制负责撑行。

![第 5 拍](vex-same-engine-text-layout-instant-edit-i07.png)

一致与否，探针说了算。paragraph-style 探针点击前后逐项采样字号、字族、字重、行高、颜色，并对前后截图做像素 diff——同构两行段落，不同的只剩光标像素。svg-overlap 探针拿一张 320×120 的内嵌 SVG 验证行内图：位图解析成功、占位矩形真实存在。

边界也交代清楚：远程行内图暂不内嵌，回落源码显示，避免编辑时同步网络；本地 SVG 走光栅化管线转位图。删掉图片语法时宿主要记得撤下兄弟层、清掉注入——不然一张空位图悬在编辑层上，就是「删除图片后的大白占位」，那是同引擎上线后修的最后一个尾巴。

**写在最后。** 三条能搬走的：

一、「变样式」先归因再动手：字号、字族、行高逐项采样对齐之后还在变，才轮到排版引擎——两套引擎对同文本度量不一致，靠调宽度猜是猜不齐的。

二、要逐像素一致，别调参，换引擎：先用渲染态同款引擎排出权威断行，再二分反推官方 maxWidth 让绘制引擎照抄；判据落在行首索引上，不是落在眼睛上。

三、继承基类拿能力，也继承它的失效链：非基类属性必须显式 `RefreshExternalInputs`，否则缓存还停在注入前的形态。

这套同引擎排版在开源的 Vex 里落地（2026-12-02 两笔提交，随 v2.2.2.4 进入发布）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)（IncrementalTextLayout 的出处）、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [TextLayout 源码（Avalonia）](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.Base/Media/TextFormatting/TextLayout.cs)：maxWidth 与断行的官方实现，基础课的主角
- [TextPresenter 源码（Avalonia）](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.Controls/Presenters/TextPresenter.cs)：自定义 presenter 继承的基类，PreeditText 与失效链所在
- [U+FFFC Object Replacement Character](https://www.compart.com/en/unicode/U+FFFC)：行内图片在排版源里占位的对象替换符
- [Vex](https://github.com/dotnet9/Vex)：IncrementalTextPresenter 与 InlineImageDrawableRun 落地的仓库
