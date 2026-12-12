---
title: "37/37 · 按下就漂移：GotFocus 隐式滚动"
slug: vex-avalonia-12-scrollviewer-bringintoview-on-focus-change
description: "阅读模式里第一次按下鼠标，视口自己平移 30px，此后拖选落点全错——不是坐标算错，是内容在按下之后被平台挪走了。根因是 Avalonia 12 ScrollViewer 的 GotFocus 类处理器默认 BringIntoView。一行关掉，代价与取舍都在这篇。"
date: 2026-12-12 19:30:00
lastmod: 2026-12-12 19:30:00
cover: 2026/12/vex-avalonia-12-scrollviewer-bringintoview-on-focus-change-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Avalonia
tags:
  - Avalonia
  - C#
  - ScrollViewer
  - GotFocus
  - BringIntoView
draft: false
---

![封面](vex-avalonia-12-scrollviewer-bringintoview-on-focus-change-cover.svg)

阅读模式里打开一篇长文档，第一次按下鼠标，视口自己平移了 30px——此后拖选落点全错，表格怎么框都选不中。

![第 1 拍](vex-avalonia-12-scrollviewer-bringintoview-on-focus-change-i01.png)

第一反应是坐标算错：文档坐标到块本地坐标的投影、命中测试、拖选锚点，查了三轮，全都对。表象「表格无法选择」离真相「焦点」隔着十万八千里。

最后一招最笨也最快：给 ScrollViewer 的 Offset 挂个属性监听，值一动就打 Environment.StackTrace。栈里赫然是 OnGotFocus——滚动不是我们触发的，是焦点。

![第 2 拍](vex-avalonia-12-scrollviewer-bringintoview-on-focus-change-i02.png)

**根因：Avalonia 12 的类处理器。**

翻 Avalonia 12.2.1 的源码：ScrollViewer 注册了附加属性 `BringIntoViewOnFocusChangeProperty`（`RegisterAttached`，默认值 true），还挂着一个类处理器：

```csharp
protected override void OnGotFocus(FocusChangedEventArgs e)
{
    base.OnGotFocus(e);

    if (e.Source != this && e.Source is Control c && BringIntoViewOnFocusChange)
        c.BringIntoView();
}
```

任何焦点变化冒泡到 ScrollViewer，它都会把刚聚焦的元素滚进视口。默认就开，没有提示——撞上了才知道。

**链路拼起来。**

![第 3 拍](vex-avalonia-12-scrollviewer-bringintoview-on-focus-change-i03.png)

谁在按下时改了焦点？FocusManager 在静态构造里挂了两个 Tunnel 类处理器，监听全树的 PointerPressed / PointerReleased——首按落下，它从点击处沿视觉树向上找到第一个可聚焦控件，收编为焦点元素。

完整链路：FocusManager 预览指针 → Focus → KeyboardDevice.SetFocusedElement → GotFocus 冒泡 → ScrollViewer.OnGotFocus → BringIntoView → ScrollContentPresenter 把元素滚进视口。焦点收编，成了隐式滚动源。

![第 4 拍](vex-avalonia-12-scrollviewer-bringintoview-on-focus-change-i04.png)

为什么库级单测全绿？焦点已在窗内，按下不产生焦点切换，OnGotFocus 根本不触发。真实用户的首按必经焦点收编——测试条件与真机条件的差异，又一次应验。

**修法一行，代价一个。**

阅读视图的滚动管辖权本就全在自己手上：光标跟随、大纲导航、阅读锚点，都是显式定位。平台这份「好意」属于越俎代庖，关掉：

```csharp
// src/Vex/Modules/Workspace/Views/MarkdownPreviewView.axaml.cs
// Avalonia 12 的 ScrollViewer 默认 GotFocus 即 BringIntoView（把焦点元素滚进视口）。
// ……
PreviewScrollViewer.SetValue(ScrollViewer.BringIntoViewOnFocusChangeProperty, false);
```

代价要连着接受：键盘 Tab 聚焦不再自动滚进视口，需要滚的场景自己显式定位。Vex 本就是宿主自管滚动，这一行零成本；依赖默认滚动的应用，得把 Tab 导航的定位补回来。

**一个附加属性装下三种策略。**

![策略卡](vex-avalonia-12-scrollviewer-bringintoview-on-focus-change-i05.png)

回看这个 API 设计：默认 true，总是滚——列表、表单里焦点落哪滚哪，符合直觉；显式 false，从不滚——时机全归宿主；宿主接管后按需自己调 BringIntoView，是第三档「平台给开关，时机宿主管」。

**不变量值得探针钉住。**

![第 5 拍](vex-avalonia-12-scrollviewer-bringintoview-on-focus-change-i06.png)

指针交互有条地基契约：按下采样点与内容位移必须零漂移。漂移一旦发生，拖选、命中的坐标系全部作废——表象离根因十万八千里，就是这么来的。

这条现在钉在真机壳回归探针里：按下 → 分步拖动 → 抬起全程，视口不许自己动。

**写在最后。** 三条能搬走的：

一、坐标换算查三轮都对时，先怀疑平台自动行为。GotFocus、RequestBringIntoView 这类焦点副作用是隐式滚动源；给 Offset 挂监听打堆栈，比断点快。

二、一行修法要连代价一起接受。关掉焦点滚动，Tab 聚焦的自动滚进视口也没了——显式化你要的滚动策略，别依赖平台默认。

三、按下零漂移是指针交互的不变量，值得钉进回归探针；漂移的表象与根因，可以相距极远。

这个修复在开源的 Vex 里落地（阅读视图预览滚动器，同批阅读模式选区修复的第四根，其余三根不在本篇展开；fd01b8c5，更新日志记在 V2.4.1.0，2026-12-11）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [ScrollViewer.cs（Avalonia 12.2.1 源码）](https://github.com/AvaloniaUI/Avalonia/blob/12.2.1/src/Avalonia.Controls/ScrollViewer.cs)：BringIntoViewOnFocusChange 附加属性默认 true，OnGotFocus 类处理器对焦点元素 BringIntoView
- [FocusManager.cs（Avalonia 12.2.1 源码）](https://github.com/AvaloniaUI/Avalonia/blob/12.2.1/src/Avalonia.Base/Input/FocusManager.cs)：PointerPressed / PointerReleased 的 Tunnel 类处理器，首按收编焦点
- [Vex](https://github.com/dotnet9/Vex)：文中修复落地的仓库
