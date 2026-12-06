---
title: "把手、指示线、一步撤销：块拖拽排序的漫画解剖"
slug: vex-block-drag-reorder
description: "Notion 式块拖拽在 Avalonia 里没有现成方案。这篇用漫画开场、真实交互帧讲解，拆开 Vex 即时编辑的三个环节：悬停出把手、指示线跟随、落位与撤销。以及一个意料之外的发现——这个功能在仓库里出生即死，四处断点，直到为写这篇漫画录制素材时才被实锤。"
date: 2026-12-06 18:30:00
lastmod: 2026-12-06 18:30:00
cover: 2026/12/vex-block-drag-reorder-cover.png
categories:
  - .NET
  - Vex
tags:
  - Avalonia
  - Markdown
  - C#
  - UI 交互
draft: true
---

![封面](vex-block-drag-reorder-cover.svg)

从这一篇起，系列换个讲法：先看漫画，再拆机器。上面四格画的是 Vex 即时编辑里块拖拽排序的完整体验，后面每一步都用**真实交互帧**（headless 录制探针落盘的静帧，不是示意图）配上标注来讲。

先交代一个写作过程中才发现的剧情：这篇文章的素材录制，就是这功能的第一次端到端真实验证——录制当场发现，**块拖拽在仓库里出生即死**：把手从未显示过，按下从未生效过，指示线从未画出来过。功能随版本发了出去，躺了十五天，没有任何人碰到它，因为没有任何测试碰到它。漫画是它第一次被人"用"。

先把三个环节的代码走完，第六节回头算这笔账。

## 1、先讲基础：指针捕获，事件驱动的拖拽循环

Avalonia 没有现成的"块拖拽"：`ListBox` 自带的拖重排要绑 `ItemsControl`，Vex 的即时编辑是自绘的块视图序列；HTML5 那套 `dragstart` 事件在桌面端没有对应物；WPF 的 `DoDragDrop` 走的是 OLE Shell 通道，Avalonia 没有等价层。所以块拖拽要自己搭，而搭它只需要一个机制：**指针捕获**。

```csharp
var pointer = args.Pointer;
pointer.Capture(grip);
```

`Capture(grip)` 的意思是：从这个时刻起，这个指针产生的所有事件（移动、释放、离开窗口）都只投递给 `grip` 这一个控件，不再走命中测试。拖拽从此不需要渲染循环、不需要每帧问"指针在谁头上"，只需要两个事件处理器——`PointerMoved` 更新落点，`PointerReleased` 收尾。捕获在松手时解除（`Capture(null)`），循环自然结束。

这正是第 3 篇讲过的"视图级捕获，块级放行"的同一件武器：跨块拖选靠它保证指针滑出文档也算选区，块拖拽靠它保证指针滑出窗口也不丢。

## 2、第一环：把手——悬停出现的 18×18

Notion 的交互约定：把手平时不占地方，悬停才浮现，松开鼠标即走。Vex 的把手是块视图右上角一枚 18×18 的 `Button`，内容是盲文点图案 `⠿`（U+2807，六点阵天然传达"可拖拽"），光标换成四向箭头：

![把手：真实交互帧与放大镜特写](vex-block-drag-reorder-grip.png)

可见性由三个条件共同把守，写在 `UpdateGripVisibility` 里：

```csharp
_grip.IsVisible = !_editing && IsPointerOver && !IsDiagram;
```

正在编辑的块不显示（编辑框已经占满注意力），Mermaid 图表块不显示（图上有自己的编辑覆盖层），其余块悬停即出。

到这里都是正常剧情。反转是：**录制探针悬停之后，树上根本找不到这枚把手**。它存在，`IsVisible` 也被置真了，但 `IsAttachedToVisualTree()` 是 false——它没有挂在可视树上。根因在两天前埋下：11 月 19 日一笔重构给块视图引入了显示面切换（`SetDisplay`），切换时 `_layer.Children.Clear()` 再只把"显示面"和"编辑层"补回去。两天后把手挂进同一个层——任何一次显示面切换都会把它清掉，且没人补它。

这枚把手从出生那一刻起就游离在树外。修法一行：`Clear` 之后把常驻件补回。

## 3、第二环：按下与指示线

把手按下，把事件连参数一起交给宿主（`ReorderDragStarted`），宿主接管指针循环，同时往文档容器上挂一根 2px 的指示线：

![指示线：贴目标块顶，中线规则](vex-block-drag-reorder-indicator.png)

第二处反转也在这里：按下根本没到达我们写的处理器。`GRIP-PP reached handled=True`——探针用 `handledEventsToo: true` 订阅的观察者看到事件到达时**已经被标记为已处理**，而正常订阅（默认不接收已处理事件）永远轮不到。标记它的正是 `ButtonBase` 自己：按钮的类处理器会处理 `PointerPressed`（这是"点按钮"语义的一部分）。所以 `button.PointerPressed += ...` 这种日常写法，在 Button 身上是**收不到事件的**。功能得用 `AddHandler` 并显式声明 `handledEventsToo: true` 才能穿透。

指示线的定位规则是整个交互里唯一需要动脑的部分——**块中线**：

```csharp
var insertBefore = _blockViews.Count;
for (var i = 0; i < _blockViews.Count; i++)
{
    var middle = top.Y + _blockViews[i].Bounds.Height / 2;
    if (y < middle) { insertBefore = i; break; }
}
```

指针在中线以上，插到这块之前；以下，插到之后。`insertBefore` 就是"第一个中线高于指针的块"的下标，指示线贴着它的顶部（减 1px 压住边线）。这规则让落点有一个稳定的心智模型：想插到某块前面，就把指针压过它的上半身。

第三处反转在指示线自己的渲染上：它被塞进了 `AdornerLayer`——而 Avalonia 的装饰层**只排布声明了被装饰元素（AdornedElement）的子项**，裸 `Children.Add` 进去的子项永远不参与排布，也就永远不绘制。这根线从写下第一天起就没亮过。修补时干脆不再依赖装饰层：在文档容器里加一个与块宿主同 Grid 的透明 `Canvas`，指示线挂进去——坐标系与块定位天然一致，渲染必然发生，`Canvas.SetTop` 更新立即生效。探针断言了三帧三个位置：按下贴引用顶（y=141），拖过代码块贴列表顶（y=314），目标位贴段落顶（y=406）。

## 4、第三环：落位

松手，指针循环收尾。有一个容易忽略的边界先处理掉：

```csharp
if (dragTarget != fromIndex && dragTarget != fromIndex + 1)
{
    MoveBlockTo(fromIndex, dragTarget);
}
```

拖回原位（`fromIndex`）不动，好理解；**拖到相邻块的下方也不动**——"插到下一块之前"在序列里的含义就是留在原地。不写这个判断，用户把块向下拖一格再松手，会触发一次无意义的重建。

真正的移动只有三行：

```csharp
var moved = _models[from];
_models.RemoveAt(from);
_models.Insert(adjusted, moved);
```

`adjusted = insertBefore > from ? insertBefore - 1 : insertBefore`，先移除再插入，目标下标要补偿 1——这是移动语义里最常见的差一错误，值得单独记住。

有意思的是接下来的部分。向下插入新块、局部改写，这些结构变化 Vex 都走增量同步（只动受影响的条目），唯独重排选择**整篇重建**：

```csharp
HostRemoveModel(from);
HostInsertModel(adjusted);
RebuildBlocks();
```

原因藏在渲染状态里：标题的前置装饰、引用块的分组拓扑，这些是**依赖块顺序**的状态，散布在整棵块视图上。重排只挪动个别控件的话，这些序依赖状态就成了漏改点——省下的一次重建，换回一类"偶尔错乱"。凡是不变量与顺序相关的结构操作，整篇重建是更便宜的选项。

## 5、撤销：落位前快照

移动之前，撤销栈先压下落位前的**全文快照**：

![Ctrl+Z：弹出落位前快照，整篇还原](vex-block-drag-reorder-undo.png)

日常打字走的是精细的文本条目（只记被编辑块的前后文本），结构操作走的是全文快照——撤销栈里两种口径并存，回滚时按条目类型解释。快照带活动块下标与选区，所以 Ctrl+Z 不只是文本回去，光标也回到原来的位置。

预算有双上限：条数 200，字符量 800 万（按条目成本累计），超限从最旧丢弃。落位还有两道闸防止历史被污染：`_undoSeparate` 让随后的文本变化不再并入这条记录；`_restoringHistory` 让撤销引发的全文回抛不再往栈里压新条目——不然按一次 Ctrl+Z 会把"撤销后的状态"又存成一条新历史，撤销就永远撤销不干净了。

## 6、出生即死：一次素材录制挖出的四处断点

把三段代码走完，该算账了。这篇文章最初只是想讲交互，结果素材录制的第一个悬停就翻车，翻着翻着挖出了完整的病灶链：

| # | 断点 | 根因 | 后果 | 修复 |
|---|---|---|---|---|
| 1 | 把手不显示 | `SetDisplay` 显示面切换 `Clear` 掉把手不补回（Clear 比把手早出生两天） | 悬停时 `IsVisible` 置真，控件游离树外，界面永不出现 | Clear 后补挂常驻件 |
| 2 | 按下无效 | `ButtonBase` 类处理器把 `PointerPressed` 标成已处理 | 默认订阅永不触发，拖拽循环从未启动 | `AddHandler(handledEventsToo: true)` |
| 3 | 提示没本地化 | 四语 JSON 有 `EditorReorderGripToolTip`，生成的字段类没有它，代码硬编码中文 | 死键 + 英文界面露中文 | 补字段、订阅走本地化 |
| 4 | 指示线不绘制 | `AdornerLayer` 只排布声明了被装饰元素的子项 | 指示线从未画出来；补上声明后与偏移更新又对不上账 | 改为容器自持覆盖层 |

时间线同样值得看：11 月 18 日，显示面重构埋下 `Clear`；11 月 21 日，块拖拽出生——随它问世的断点彼此独立，任何一处都足以让功能死掉；随即随 v2.1.0.2 发布；`git log -L` 显示此后十五天，两个核心函数的提交历史里只有出生那一笔。直到 12 月 6 日，为这篇漫画录制素材，第一次有人真的把鼠标放到块上。

这十五天里它不是"有 bug"，是"不存在"。根因清单的最后一条：这个功能没有测试。探针 `record-reorder` 现在钉死了五件事——把手可见且挂树、按下出指示线、松手撤线、落位改序、撤销后全文与载入逐字节一致——并且接进了发布校验与持续集成。第 8 篇说过"断言了不变量的探针得真的在门禁里"，这里多一条：**探针最好在功能出生当天就写**。

## 7、headless 测不出什么

这一段代码在 headless 测试环境里跑得很稳，但同月同编辑器踩过的另一些坑，headless 一概测不出来：输入法激活时回车以 `Key.ImeProcessed` 到达（要用物理键归一化）；Win32 在空白区点击会清掉焦点（要 `e.Handled` 拦截）；空文档的光标高度塌陷到不可见。三件都是真机日志加 PostMessage 截图链路才实锤的，headless 里的合成事件走不到那些系统路径。

NativeAOT 倒是天然无坑：这一段没有反射、没有 XAML 名字绑定，事件全部代码接线——预期里"容易踩坑"的地方，恰恰是这段代码风格上规避掉的。从 v2.1.0.2 起，AOT 门禁一直绿。教训不是"AOT 没问题"，而是：**把高风险面收窄，门禁才有意义**。

## 8、落到 C#：几个能搬走的细节

### 8.1、Button 会吞 PointerPressed

给 `Button` 挂 `PointerPressed` 事件，默认订阅收不到——类处理器先把它标成已处理。要么 `AddHandler(..., handledEventsToo: true)`，要么干脆别用 Button 承载非按钮语义。反过来这也是个工具：控件库大量依赖"Button 自己处理按下"这个行为，只是别在它身上叠加自定义按下逻辑时忘了穿透。

### 8.2、AdornerLayer 不是普通 Canvas

装饰层只排布声明了被装饰元素的子项。要么 `AdornerLayer.SetAdornedElement(child, target)`，要么像这次一样，自持一个与目标同坐标系的覆盖层——后者调试成本远低于前者，因为它必然渲染、必然跟随失效。

### 8.3、重建式刷新要有"补回清单"

`Children.Clear()` 是布局重建的常用手段，但每个常驻件（把手、装饰层、角标）都是 Clear 的潜在受害者。写 Clear 的同时写下补回清单，而不是等游离控件在运行时现形。判断依据可以很机械：`IsAttachedToVisualTree` 为 false 而 `IsVisible` 为 true，就是孤儿。

### 8.4、移动语义的下标补偿

先移除后插入，`insertBefore` 大于出发点时要减 1；"插到相邻块之后"等价于不动，要显式排除。这两个边界是所有列表重排逻辑（拖拽、上移下移、剪切粘贴）的公共坑。

### 8.5、没有测试的功能等于不存在

功能"写完了"和"存在"之间隔着一次端到端的真实验证。这个拖拽在 145 行里写完了三环交互、撤销口径、序依赖重建，看起来滴水不漏——实际按下都到不了处理器。出生当天跑一次全流程，十五天的静默就不会发生。

## 写在最后

这篇换了讲法：漫画开场，真实帧讲解。漫画里的每一格、讲解图里的每一个像素，都来自 `record-reorder` 探针在真实构建上录制的帧——包括那些翻车的帧，它们最后变成了第六节的表格。

下一篇漫画解剖的目标是块编辑的键盘侧：回车的四种命运、退格的两段决策，第 5 篇讲过的状态机会配上它从未有过的画面。Vex 是开源的（MIT），基于 .NET 与 Avalonia，[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)。这个系列的前情：[《块编辑状态机：Typora 式即时编辑的模型层》](https://codewf.com/2026/12/vex-block-editor-state-machine-muya)、[《Avalonia 跨块文本选择》](https://codewf.com/2026/11/vex-cross-block-text-selection)、[《8 小时 42 分：快拖骨架模式的死亡报告》](https://codewf.com/2026/12/vex-fast-drag-skeleton-postmortem)。

## 参考

- [Avalonia 指针与输入事件](https://docs.avaloniaui.net/docs/input-and-pointers)：Pointer 捕获与路由的官方说明
- [Avalonia AdornerLayer](https://api-docs.avaloniaui.net/docs/T_Avalonia_Controls_Primitives_AdornerLayer)：装饰层的排布契约（AdornedElement）
- [ButtonBase](https://api-docs.avaloniaui.net/docs/T_Avalonia_Controls_Primitives_ButtonBase)：按钮基类的按下处理与 Handled 行为
- [Markdig](https://github.com/xoofx/markdig)：Vex 使用的 Markdown 解析库，重排后整篇重建的模型来源
- [Vex](https://github.com/dotnet9/Vex)：文中代码所在的仓库
