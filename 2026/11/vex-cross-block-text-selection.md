---
title: "07/37 · 跨块文本选择：自写选择控制器"
slug: vex-cross-block-text-selection
description: "Avalonia 的 SelectableTextBlock 只能在单块内选择，渲染后的 Markdown 一跨段落、跨列表、跨代码块拖选就断；虚拟化把滚出视口的块回收后，选区和复制更是没人管。Vex 阅读视图自写一个 440 余行的选择控制器：选区只存「块键+偏移」的值不存控件引用，虚拟化回收、流式重建都不丢；命中测试先块后字符两级走 TextLayout；表格按单元格展开成子块，复制对齐网页语义。顺带一个坐标口径的实锤案例：漏一次文档→本地转换，同一个点偏移错位 41 个字符。"
date: 2026-11-29 17:30:14
lastmod: 2026-12-01 06:40:00
cover: 2026/11/vex-cross-block-text-selection-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - Avalonia
  - Markdown
  - C#
  - 交互
draft: false
---

前两篇分别砍了[回写端](https://codewf.com/2026/11/vex-editor-dirty-block-writeback)和[解析端](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)，这一篇转到交互层：选择。前两篇里反复出现一句话——**块在源码里的起始偏移是它的稳定 key（选区、UI 状态都挂在上面）**。这句话是欠着账的：选区到底怎么挂上去？这篇就来兑现。

场景先摆清楚。Avalonia 渲染一篇 Markdown，得到的不是一个大文本框，而是一棵块控件树：一段一个段落控件、列表一项一个控件、代码块整个一个控件。每块内部的文字可以交给 `SelectableTextBlock`，它自带单块内的选择能力。但用户不知道什么叫块——他们按住鼠标从第一段拖到第三段，跨过一个标题、一个列表、一个代码块，这是编辑器和浏览器里最普通的动作。`SelectableTextBlock` 到块边界就地断掉，第二段的拖动变成第一段新选区的开始。

更麻烦的还在虚拟化：超长文档滚出去的块控件被回收（脱离可视树），这时选区怎么保留？滚回来再复制，被回收的块的文本从哪来？Avalonia 对这三件事都没有现成答案。Vex 阅读视图的解法是一个 440 余行的选择控制器（`MarkdownSelectionController`，配一个 265 行的视图事件层），这篇讲它的四个核心决策：选区只存值、视图级捕获指针、两级命中测试、表格按单元格展开——外加一个 41px 坐标错位的实锤案例。

## 问题：块边界就是选区边界

先把"原生选择"在这个场景里的三处断点列全：

| 断点 | 现象 | 根因 |
|---|---|---|
| 跨块断 | 从段落拖到下一段，选区重开 | 每块一个 `SelectableTextBlock`，各自为政 |
| 回收丢 | 虚拟化滚动后选区消失或错乱 | 选区状态挂在控件实例上，控件被回收 |
| 复制缺 | 选区跨过未物化区域，复制丢内容 | 文本要从活着的控件里取 |

三处断点指向同一个结论：**选择不能按块委托，得有一个全局的控制器统一记账**。控制器要管四件事——指针事件、命中测试、选区可视化、复制拼接；块控件从"自己管选择"退化为"被问询和被绘制"。

```mermaid
flowchart TD
    V["MarkdownViewer<br>视图级指针捕获"] --> C["MarkdownSelectionController"]
    C --> M["MarkdownTextPoint<br>块键 + 偏移 + 子块序号（只存值）"]
    C --> H["两级命中<br>HitTestBlock → HitTestOffset"]
    H --> T["TextLayout.HitTestPoint"]
    C --> A["ApplyVisualState<br>三条绘制路径分发"]
    A --> S1["自绘段控件：按偏移区间自画"]
    A --> S2["SelectableTextBlock：SelectionStart/End"]
    A --> S3["无字形块：MdSelectedBlock 类"]
    C --> CP["SelectedText getter<br>跨块拼接 → 剪贴板"]
```

## 选区只存值：一个结构点扛住虚拟化

整个控制器最关键的决策只有一个：**选区不存控件引用，只存值**。

```csharp
/// <summary>
/// 选区坐标：只存值——块键（源码起始偏移）+ 块内子块序号（表格按单元格展开时区分列格）
/// 与块内纯文本偏移。文本始终按块模型取，不依赖控件实例，所以流式重建控件、虚拟化回收
/// 之后选区与复制都不受影响。
/// </summary>
internal readonly record struct MarkdownTextPoint(int BlockKey, int Offset, int SubIndex = 0);
```

一个选区就是两个 `MarkdownTextPoint`：锚点（按下处）和活动点（拖动到哪）。`BlockKey` 是块在源码里的起始偏移——流式重建、块级 diff、虚拟化回收，动的都是控件实例，动不了源码偏移，所以这个身份跨所有重构稳定。`Offset` 是块内纯文本偏移，`SubIndex` 先按下不表（表格那节再讲）。

光坐标存值还不够，**文本也得有值兜底**。每个块注册进控制器时带一份纯文本快照：

```csharp
internal sealed record MarkdownSelectionBlock(
    Control Control,            // 活着的控件：只用于绘制选中底色与命中测试
    int BlockKey,               // 源码起始偏移：选区的真实身份
    MarkdownTextSpan PlainTextSpan,
    string PlainText,           // 纯文本快照：复制从这里取，不问控件
    int SubIndex = 0,
    int Row = -1,
    int Col = -1);
```

控件引用还在记录里，但它的职责被压到两件事：画高亮、参与命中测试。选区语义（从哪到哪、复制出什么）全部由值承担。于是"回收丢"和"复制缺"两个断点同时消失：

- **滚出去被回收的块**：控件没了，`BlockKey + Offset` 还在，复制时从 `PlainText` 快照取文本——虚拟化回收只是把控件移出可视树（`Children.Remove`），不触发块列表重建，快照原地不动；
- **流式/编辑导致的控件重建**：块列表重建时控制器按块键重新定位，键还在（同一块换了控件实例）选区就保留，键消失（内容真的换了）才清空：

```csharp
/// <summary>
/// 重建块列表。选区按块键重新定位：键仍在（同一块的控件被替换/回收）就保留，
/// 键消失（内容真的换了）就清空。控件引用只用于绘制选中底色与命中测试。
/// </summary>
public void SetBlocks(
    IEnumerable<MarkdownSelectionBlock> blocks,
    Visual? coordinateRoot = null,
    bool preserveSelection = false)
{
    // ...
    if (_anchor is { } anchor && FindIndex(anchor) < 0
        || _active is { } active && FindIndex(active) < 0)
    {
        _anchor = null;
        _active = null;
        _hasVisualSelection = false;
        return;
    }

    ApplyVisualState();
}
```

视图只在内容真正变化时才调 `SetBlocks`：换文档传 `preserveSelection: false`（选区该清），流式增量、块级 diff 重建传 `true`。滚动虚拟化根本不碰这个调用——这正是"滚动不丢选区"的全部秘密。

## 指针事件流：视图级捕获，块级放行

控制器自己不碰指针。三个指针事件全部挂在 `MarkdownViewer`（整个阅读区）上，换算成文档坐标后喂给控制器：

```mermaid
sequenceDiagram
    participant P as 指针
    participant V as MarkdownViewer
    participant C as 选择控制器
    P->>V: 左键按下（GetPosition(documentHost)）
    V->>C: Begin：块命中 + 偏移命中 → 锚点
    Note over V: Shift 按下 = 扩展模式（锚点保留）
    P->>V: 拖动
    V->>V: 4px 阈值判定；贴近视口边缘自动滚动（±48px）
    V->>C: Extend：重算活动点
    C->>C: ApplyVisualState：逐块下发选区区间
    P->>V: 释放
    V->>V: 没拖过 → CommitClickWithoutDrag 清选区
    Note over V: Ctrl+C → CopySelectionAsync → 剪贴板
```

几个值得抄走的细节：

**按下时先过滤，别抢交互控件的事件。** 链接命中、按钮、复选框、滚动条、代码块工具条一律放行（`IsLinkPointerSource` / `IsInteractiveSelectionSource` 向上遍历可视树逐个排除），否则链接点不开、滚动条拖不动。

**点击与拖动用 4px 阈值区分。** 按下时只记锚点不动选区，拖动超过 4px 才真正进入选择态；释放时没拖过就清空选区。没有这个阈值，单击会留下一个空选区，跟"点空白清除选区"的预期打架。

**拖动时的边缘自动滚动。** 选区要跨出视口，指针得贴着边缘滚过去——拖到视口上下边缘外时直接拨 `ScrollViewer.Offset`（每步最多 48px）再 `UpdateLayout()`，控制器随后用新的文档坐标做命中。这是长文档跨屏拖选的刚需，少了它用户只能一屏一屏拖。

**指针捕获在 viewer 上，不在块上。** `e.Pointer.Capture(this)` 让拖动过程中所有 move 事件都回到视图层，块控件树怎么重建都不丢事件。

还有一条容易被忽略的暗坑：块内原生选择（`SelectableTextBlock`）从不取键盘焦点，宿主焦点也未必在阅读区，Ctrl+C 的 Tunnel KeyDown 就没路由可走——复制无声失效。修法是点击落进阅读区时把焦点收编进来，但**不能就地 Focus**：Avalonia 原生的点击焦点逻辑会在 bubble 阶段把"点击非可聚焦区"的焦点清掉，得 `Dispatcher.Post` 延后到输入处理完成后再落。

## 地基：命中测试与坐标投影

控制器的每个决定都踩在两块 Avalonia 基础设施上，先把它们讲明白。

**命中测试**：`TextLayout.HitTestPoint(point)` 接收一个**排版对象自己坐标空间**里的点，返回最近字符的下标（`TextPosition`）与字符边界盒。注意"自己坐标空间"——布局对象不知道自己在窗口里的哪里，凡是从指针事件来的坐标，都要先换算到持有布局的控件坐标系再用。

**坐标投影**：视觉树里每个 Visual 都有自己的原点，跨层级换算只有一条合法路径——`TranslatePoint(point, relativeTo)`。控制器把所有指针坐标在入口处统一换算到**视图坐标系**（一个固定的根），块内的二次命中再换算到**块坐标系**；两段换算的口径只要有一个不一致，就是"同一物理点算出两套坐标"的经典错位——后面 41px 的案例正是这么来的。

**文档坐标**（源码偏移）则由块模型负责：块的源码起始偏移加块内可见偏移经换算得到，三层坐标各司其职，换算只发生在相邻层之间。

## 命中测试两级：先问哪块，再问哪个字

指针位置到选区偏移，分两级：

**第一级，块命中（`HitTestBlock`）**——遍历块列表，把每块的文档矩形（`control.TranslatePoint((0,0), coordinateRoot)` 加尺寸）与指针比对。这里有个顺序敏感的细节：表格按单元格展开后，同一行的单元格 Y 区间完全重叠，只按 Y 落块会分不出列。所以先做一轮**精确包含**（矩形 Contains），都失手了再退回**按 Y 落块**——点击块间空隙、左右边距时，就近落到 Y 区间覆盖指针的块，沿用"点空白不算落空"的旧语义。

第二轮里还有一道虚拟化门闸：

```csharp
/// <summary>控件挂在坐标树（即滚动宿主的可视树）上才算可命中；跨树 TranslatePoint 返回 null，
/// 脱离树的块只保留纯文本选区语义（复制/跨块选区），不参与命中测试。</summary>
private bool IsBlockHittable(MarkdownSelectionBlock block) =>
    _coordinateRoot is not null
    && block.Control.TranslatePoint(new Point(0, 0), _coordinateRoot) is not null;
```

虚拟化回收的块虽然还在 `_blocks` 列表里（复制要用），但它已经脱离可视树，`TranslatePoint` 返回 null——**上一帧的 Bounds 是残值，拿它命中会把锚点钉到错误的块上**，用户看到的现象是"点一下冒出一段莫名选区"。这个 bug 的修复就是把命中测试和选区存储解耦：命中只问活着的块，存储不在乎块死活。

**第二级，字符偏移（`HitTestOffset`）**——块内命中分三条支路：

1. **自绘段控件接管**（下文详述）：块子树里实现了 `IMarkdownTextSelectionVisual` 的控件自己算；
2. **公式控件**：按面积最小的命中公式 + X 坐标比例映射偏移（LaTeX 源文长度与渲染宽度线性近似）；
3. **默认路径**：把块内视觉后代投影成 run 级片段（`MarkdownTextProjections`，每个片段带它在块纯文本里的区间），找 Y 向最近的片段，把文档坐标 `TranslatePoint` 到片段控件本地，交给 `TextLayout.HitTestPoint`：

```csharp
var nearest = projected.MinBy(item =>
{
    var bounds = GetDocumentBounds(item.Control);
    return point.Y < bounds.Top ? bounds.Top - point.Y : point.Y > bounds.Bottom ? point.Y - bounds.Bottom : 0;
});
var projectedPoint = _coordinateRoot?.TranslatePoint(point, nearest.Control)
                     ?? point - GetDocumentBounds(nearest.Control).Position;
if (projectedPoint.Y < 0) return nearest.Start;
if (projectedPoint.Y > nearest.Control.Bounds.Height) return nearest.Start + nearest.Length;
if (nearest.TextBlock is not null)
{
    var hit = nearest.TextBlock.TextLayout.HitTestPoint(new Point(
        projectedPoint.X - nearest.TextBlock.Padding.Left,
        projectedPoint.Y - nearest.TextBlock.Padding.Top));
    // ...按 TextLayout 返回的位置夹取到该片段的区间内
    return nearest.Start + Math.Clamp(textPosition - nearest.LocalStart, 0, nearest.Length);
}
```

一个块内的富文本（加粗、链接、代码 span）在视觉上是多个控件，但选区偏移必须落在**块纯文本**这一个坐标系里——投影层干的活就是把视觉控件和纯文本区间对齐。代码块行号这类装饰性文本在投影时直接排除（按 Tag 过滤），不然复制出来会混进行号。

## 41px 的教训：坐标口径只能有一个根

控制器上线后一直稳定，直到段落渲染切换成自绘文本段控件（`MarkdownTextSegmentView`：一个 Control + 一个 `TextLayout`，无控件子树）——**所有段落块的选区整体失准**，而且失准得很规律。

自绘段控件上线时，控制器给它留了条接管通道：块子树里实现了选区接口（`IMarkdownTextSelectionVisual`）的控件，命中测试和选区可视化都委托给它。问题出在委托的姿势上：

```diff
 		if (FindSelectionVisual(block.Control) is { } visual)
 		{
-			return visual.HitTestOffset(point);
+			var localPoint = point;
+			if (_coordinateRoot is Visual root
+				&& visual is Visual visualNode
+				&& root.TranslatePoint(point, visualNode) is { } local)
+			{
+				localPoint = local;
+			}
+
+			return visual.HitTestOffset(localPoint);
 		}
```

修复前直接把**文档坐标**塞给了段控件，而段控件的 `TextLayout.HitTestPoint` 按**控件本地坐标**解释这个点——缺一次文档→本地的转换。仪器化探针把账算实了：同一个 X、Y 差恰好一个块起点的 `origin.Y`（探针文档里是 41px），命中的偏移就差 41 个字符。用户在视口里点第 N 段的开头，TextLayout 收到的是"从这段控件顶部往下又量了 41px"的点，选中的位置整体往下漂。

讽刺的是，默认路径里这步转换一直都在（上一节代码里的 `TranslatePoint(point, nearest.Control)`）——自绘路径是新写的，转换漏了。这不是粗心，是结构问题：**同一个坐标口径的转换在系统里写了两遍，新路径一定会漏一遍**。修法于是只有一条：转换收进控制器，委托前完成文档→本地，口径只算一次、只写在一个地方。

探针测试（`SegmentParagraph_SelectionOffsets_ArePrecise`）把"同一点偏移必须精确"钉成了回归。教训一句话：**跨控件命中测试，先写清坐标系，再写代码；坐标系转换只允许出现一次。**

不过这个故事还有个尾巴。接口本来被指望当合同的载体，修复却只改了代码：接口的 XML 注释还停在旧口径（"实现内部自行 TranslatePoint 到本地"），而实现侧的参数名已经改叫 `pointInBlock`——注释和代码在同一份合同上分了叉。这个"合同漂移"怎么处理，《落到 C#》那节细说。

## 表格：按单元格展开成子块

表格是跨块选择的最后一个盲区。一个表格是一个块、一个控件，但用户拖选表格时的心智模型是网页的：从这一格拖到那一格，高亮跟手，复制出来行列分明。块级选区对表格只有"整表选中"一个粒度，不够用。

做法：块列表注册时把表格**按单元格展开成子块**——同一个块键，用 `SubIndex` 区分格，行列号挂在旁边供复制用：

```csharp
if (block.Kind == MarkdownBlockKind.Table && block.Control is MarkdownTableBlock tableBlock)
{
    var subIndex = 0;
    foreach (var cell in EnumerateTableCells(tableBlock))   // 按（行,列）排序枚举
    {
        var text = ExtractCellPlainText(cell);
        if (text.Length == 0) continue;
        blocks.Add(new MarkdownSelectionBlock(
            cell,                    // 控件是单元格 Border
            block.Start,             // 块键仍是表格块在源码里的偏移
            new MarkdownTextSpan(0, text.Length),
            text,
            subIndex++,              // 子块序号：选区坐标里的 SubIndex
            Grid.GetRow(cell),
            Grid.GetColumn(cell)));
    }
    continue;
}
```

子块的块键相同，所以对控制器其余部分几乎零侵入：命中测试第一级的"精确包含优先"保证同行单元格能区分；排序、可视化、偏移命中全都照常工作。代价只有一处——表格内的可选文本块不再走原生单格选择（原生会截断跨格拖选，按下时检测到表格祖先就直接不交给原生），跨格完全由控制器接管。

收益在复制端：`Row/Col` 让拼接规则能分清"同一行的下一格"和"下一行的开头"——同行格间 Tab、跨行换行，正是从浏览器里复制表格粘贴进 Excel 的行列结构。

## 复制：对齐网页语义的跨块拼接

选区有了值的表示，复制就是一个纯函数：把有序块区间里的文本片段拼起来。拼接规则不长，但每条都是语义决策：

```csharp
if (hasPending)
{
    if (block.BlockKey == pendingKey)
    {
        builder.Append(block.Row == pendingRow ? '\t' : '\n');   // 表格子块：同行 Tab、跨行换行
    }
    else
    {
        builder.Append(Environment.NewLine).Append(Environment.NewLine);  // 块间：空行分段
    }
}
builder.Append(text[from..to]);
```

三条规则对齐网页复制语义：**不同块之间空行分段**（段落、标题、列表项、代码块一视同仁——标题和正文复制出来是两段，不是一个换行）；**表格同行 Tab、跨行换行**；**首尾块按选区偏移裁剪**，中间块全量。各块的纯文本在渲染期就由块模型定好了，拼接时不关心块类型，也就不需要为每种块类型写分支。

落剪贴板走一条**级联**：跨块选区 → 块内原生选择 → 无选区不动作。最后一条值得展开——早期版本无选区按 Ctrl+C 会兜底复制整篇，误点一下再按 Ctrl+C，几万字就把剪贴板覆盖了，体感是"复制键失控"。收紧成无选区不动作之后，整篇复制只走右键菜单的显式入口。**兜底要挑不会误触的动作，兜底的便利性和误触的代价要放一起称。**

## 高亮：三条绘制路径，一个分发点

选区算出来了，画在哪？每块的渲染形态不同，控制器按块内能找到什么来分发（`ApplyVisualState`）：

1. **自绘段控件**：`visual.ApplySelection(from, to)` 下发块内纯文本区间，控件自己重绘。绘制就一行 `TextLayout.HitTestTextRange`——返回区间覆盖的逐行矩形，逐个画半透明刷子：

```csharp
if (_selectionFrom >= 0 && _selectionTo > _selectionFrom)
{
    var brush = ResolveSelectionBrush();
    foreach (var rect in _layout.HitTestTextRange(_selectionFrom, _selectionTo - _selectionFrom))
    {
        context.DrawRectangle(brush, null, rect, 2, 2);
    }
}
```

2. **SelectableTextBlock**：按投影分组设置 `SelectionStart/SelectionEnd`——原生控件的原生选区皮，和自绘路径视觉上无缝衔接；
3. **无字形块**（图片、图表）：整块加 `MdSelectedBlock` 类，主题样式接管；公式控件单独走按区间高亮的附加态。

三条路径共用同一份区间换算（块内 `fromOffset/toOffset`），所以跨块拖选时，段落的高亮、表格格子的原生高亮、图片的整块高亮看起来是**一条连续的选区**——这正是"控制器统一记账"要买的那个结果。

## 回归网

这个控制器的测试不大讲"应该怎样"，专钉"出过的事"：

| 测试 | 钉住什么 |
|---|---|
| `SegmentParagraph_SelectionOffsets_ArePrecise` | 41px 坐标错位——同一点偏移必须精确 |
| `TableCrossCellSelection_JoinsByRowAndLine` | 跨格选拼接：同行 Tab、跨行换行 |
| `CtrlC_WithCrossBlockSelection_CopiesSelection` | 跨块选区 Ctrl+C 落剪贴板 |
| `CtrlC_WithNativeBlockSelection_CopiesBlockSelection` | 块内原生选择级联回退 |
| `CtrlC_WithoutSelection_DoesNothing` | 无选区不覆盖剪贴板 |
| `DragSelection_ProjectsFormulaGeometryAndCopiesLatex` | 公式块投影命中与 LaTeX 复制 |

外加 `WindowedStackPanelViewportCoverageTests` 一组虚拟化物化回归，守住"回收不丢选区"依赖的那个前提（滚动不触发块列表重建）。

## 还剩什么

几处诚实的边界：公式块内的偏移是 X 比例近似，LaTeX 源文长度和渲染宽度不是严格线性，命中精度到字符级别但不保证逐字符精确；双击选词、三击选段还没接（块内原生选择保留着这些能力，跨块粒度只有拖选和 Shift 扩展）；编辑视图（所见即所得）有一套平行的事件层——控制器本身是共享的，指针处理因编辑语义不同而分叉。

## 落到 C#：几个能搬走的细节

### readonly record struct：热路径上的值身份

选区端点是个"位置"，不是"实体"——没有生命周期，除了相等比较不需要任何行为。控制器把它做成只读记录结构体：

```csharp
internal readonly record struct MarkdownTextPoint(int BlockKey, int Offset, int SubIndex = 0);
```

三个收益全是免费的。

**值相等白送。** `Extend` 里有一道去重门闸：

```csharp
var next = new MarkdownTextPoint(block.BlockKey, HitTestOffset(block, point), block.SubIndex);
if (_active == next)
{
    return false;
}

_active = next;
ApplyVisualState();
```

拖动时 pointer move 每秒上百次，绝大多数落在同一个字符格里。逐字段生成的 `==` 把这些冗余事件挡在门外——命中测试照跑（便宜），但 `ApplyVisualState` 被跳过（贵：清全量选区视觉、按区间重投影、逐控件下发选区）。没有值相等，这道门闸要么手写比较器，要么干脆没人写。

**栈上分配白送。** 换成 class，拖动热路径每次 move 堆一个对象；readonly record struct 待在栈上，拖完一篇长文档，这场交互的 GC 账单是零。

**排序白送。** `GetOrderedPoints` 判定锚点/活动点谁前谁后，比的还是 BlockKey 与 Offset 这对值；换成 class，这段得写 `IComparable` 或者现场拉 lambda。

一条可迁移的判断：**引用类型表达生命周期，值类型表达位置。** 凡是 (id, offset) 形状的量——选区端点、光标、滚动锚点、命中结果——先问一句"它是位置吗"，是，就上 record struct。

### 快照与租客：跟回收共存的交互状态

`MarkdownSelectionBlock` 一条记录里住了两个世界：

```csharp
internal sealed record MarkdownSelectionBlock(
    Control Control,        // 活着的控件：只用于画高亮和命中测试
    int BlockKey,           // 源码起始偏移：选区的真实身份
    MarkdownTextSpan PlainTextSpan,
    string PlainText,       // 纯文本快照：复制从这里取，不问控件
    int SubIndex = 0,
    int Row = -1,
    int Col = -1);
```

顺带一个语法细节：位置参数带默认值，普通块传前四位，表格格子传全部七位——一份声明伺候两种形态，不必为表格再造平行类型。

"身份用值、皮用控件、内容用快照"的三层分离，不止为虚拟化而生。Android 的 RecyclerView、前端框架的虚拟滚动列表，凡做回收的 UI 都撞同一堵墙：**交互状态挂控件上，回收即蒸发**。解法在哪个平台都长一个样——状态降格成数据，稳定身份做 key，控件降格成可替换的渲染皮。这份 C# 实现算是把这个通用模式写了个完整样本。

### 接管接口与合同漂移

第二渲染路径（自绘段控件）接入时，控制器没有长出新分支树，只是多了一个插槽：

```csharp
/// <summary>块控件子树内的自绘选区视觉（自绘文本段）：存在时接管命中与选区可视化。</summary>
private static IMarkdownTextSelectionVisual? FindSelectionVisual(Control control)
{
    if (control is IMarkdownTextSelectionVisual self)
    {
        return self;
    }

    foreach (var descendant in control.GetVisualDescendants())
    {
        if (descendant is IMarkdownTextSelectionVisual visual)
        {
            return visual;
        }
    }

    return null;
}
```

块子树里有人实现接口就接管，没人实现走默认投影路径——旧块一个不用改，新块只实现三个方法。这是开闭原则在可视树上的落地：**扩展点不是继承，是子树里的接口探测**。

但接口当合同载体这件事，被 41px 那次修复打脸了。修复把文档→本地的转换收进控制器，实参从文档坐标变成控件本地坐标；接口的 XML 注释却还停在旧口径：

```csharp
/// 坐标口径：documentPoint 与选区控制器的坐标根一致（滚动宿主
/// 可视树坐标系）；实现内部自行 TranslatePoint 到本地。
public interface IMarkdownTextSelectionVisual
{
    /// <summary>块内文档坐标点 → 纯文本偏移（含边界夹取）。</summary>
    int HitTestOffset(Point documentPoint);
```

而实现侧的参数名已经是另一个口径：

```csharp
int IMarkdownTextSelectionVisual.HitTestOffset(Point pointInBlock)
{
    if (_layout is null || _content is null)
    {
        return 0;
    }

    return Math.Clamp(_layout.HitTestPoint(pointInBlock).TextPosition, 0, _content.Text.Length);
}
```

同一份合同，三处证据两个口径：XML 注释说"文档坐标、实现自行转换"，控制器实参是本地坐标，实现参数名叫 `pointInBlock`。修复改了代码，没改注释——**合同与代码分叉**。下一个照注释实现的人会把坐标再转一遍，错回去，bug 复活且更难查（双重转换的偏移错位和单次转换方向相反，现象更诡异）。修法朴素：合同注释与代码同一提交更新。再进一步，合同有三层寿命——**参数名最短，XML 注释次之，钉住行为的测试最长**。`SegmentParagraph_SelectionOffsets_ArePrecise` 不在乎注释说什么，它只认偏移精确。三层都写，别赌哪层先腐烂。

### 命中测试是一条降级链

两级命中细看不止两步，是一条逐级放宽的降级链，每级编码一种宽容度：

```mermaid
flowchart TD
    P["文档坐标点"] --> H1{"矩形精确包含？<br>（同行单元格 Y 重叠时唯一可靠）"}
    H1 -->|"命中"| T["块内：TextLayout.HitTestPoint"]
    H1 -->|"未命中"| H3{"Y 区间覆盖？<br>（块间空隙、左右边距就近落块）"}
    H3 -->|"命中"| T
    H3 -->|"拖出所有块"| H4["最近中心的块<br>ResolveExtensionIndex"]
    H4 --> T
    T --> H5{"块内 Y 出界？"}
    H5 -->|"上出界"| H6["块首偏移"]
    H5 -->|"下出界"| H7["块尾偏移"]
    H5 -->|"界内"| H8["字符级命中"]
```

宽容度光谱：精确包含（一格之差都不容忍）→ Y 区间（容忍 X 偏差，点空白也算数）→ 最近中心（容忍出块，拖快点不断选）→ 边界夹取（容忍块内出界，落块首/块尾）。UX 需求里的"点块间空隙就近落块""拖到块外不断选"，翻译到代码里就是这条链的每一级。**命中测试的健壮感不是算法给的，是降级链给的**——每级失败都有下一级接住，永远交出"最近的合理位置"，而不是"未命中"。

## 回头看

三条纪律，440 行控制器全部的骨架：

**选区只存值——身份用源码偏移，文本用快照，控件只是租客。** 虚拟化回收、流式重建、块级 diff，凡是不动源码的重构都动不了选区。

**坐标口径只有一个根——转换只写一次，合同与代码同进退。** 41px 的错位不是粗心，是"同一转换写了两遍"的必然；修复后注释的漂移是另一半教训——合同不跟着代码更新，等于给下一个 bug 留了工位。

**降级到"最近的合理位置"，而不是"未命中"。** 交互的健壮感来自每层失败都有下一层接住。

如果你只带走三样：

- **回收式 UI 的交互状态模式**：状态降格成数据（稳定 key + 快照），控件降格成皮——RecyclerView、虚拟滚动列表，通吃；
- **`readonly record struct` 当位置类型**：值相等当去重门闸，栈分配过热路径，(id, offset) 形状的量都值得这么想一次；
- **仪器化探针调试法**：手感类 bug（"选区看着不对劲"）先量化成数字——Y 差恰好一个 origin.Y、偏移差恰好 41 字符，数字自己指认凶手：差值正好一个块起点，那就是少了一次块起点级的坐标转换。

最后的感想：选择这个功能，浏览器和 TextBox 白送了几十年，自绘渲染把它变成 444 行——**自绘的自由度是有账单的**，选择只是其中一页。但把账单翻完才发现，交互层的问题拆到最后全是数据结构问题：选区是什么？一对带身份的坐标。选择怎么做？命中测试加状态重绘。复制是什么？一个纯函数。**把"手感"翻译成数据结构的能力，才是 UI 工程师的真功夫——框架只会把这道翻译题留给你。**

## 参考

- [SelectableTextBlock（Avalonia 文档）](https://docs.avaloniaui.net/docs/reference/controls/selectabletextblock)：单块内选择的原生方案，本文所有"断点"的出发点
- [TextLayout（Avalonia API）](https://reference.avaloniaui.net/api/avalonia.media.textlayout/textlayout/)：`HitTestPoint` / `HitTestTextRange`，块内命中与高亮绘制的地基
- [《Markdown 编辑器每键 22× 提速：脏块回写替代全文序列化》](https://codewf.com/2026/11/vex-editor-dirty-block-writeback)：块模型的源码偏移 key 从这里来
- [《流式 Markdown 渲染 177× 提速：冻结前缀 + 尾部容错》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)：控件重建不断选区依赖的块级 diff 在这里
