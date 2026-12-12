---
title: "13/37 · 块拖拽排序：漫画解剖"
slug: vex-block-drag-reorder
description: "Notion 式块拖拽在 Avalonia 里没有现成方案。11 拍手绘漫画讲完块拖拽的一生——包括它出生即死、躺了 15 天无人发现的剧情。所有帧来自真实录制，所有代码都在它该出现的那一拍。"
date: 2026-12-06 18:30:00
lastmod: 2026-12-06 18:30:00
cover: 2026/12/vex-block-drag-reorder-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - Avalonia
  - Markdown
  - C#
  - UI 交互
draft: false
---

Vex 的即时编辑里，长文档的段落一直靠剪切粘贴换位置。去年 11 月我们写过一个块拖拽：悬停出把手、拖动出指示线、松手落位、Ctrl+Z 随时弹回——145 行，一次提交。

11 拍漫画，讲完它的一生。故事有个写作时才发现的转折，先看到最后。

![第 1 拍](vex-block-drag-reorder-s01.png)

把「引用」段挪到列表之后——鼠标拖着走，这本来是全部的故事。

![第 2 拍](vex-block-drag-reorder-s02.png)

悬停的一瞬间，块右上角浮出一枚把手：盲文点图案 ⠿（U+2807），18×18 的 Button。可见性三条件：编辑中不显示、图表块让路、悬停才出现。

![第 3 拍](vex-block-drag-reorder-s03.png)

然后，按下去——什么都没有发生。

![第 4 拍](vex-block-drag-reorder-s04.png)

不是偶发，是从未成功：随 v2.1.0.2 发布，15 天，0 次成功拖拽，0 条测试。它不是「有 bug」，是「不存在」。

![第 5 拍](vex-block-drag-reorder-s05.png)

解剖出四处断点，彼此独立，任何一处都足以让它死掉。

![第 6 拍](vex-block-drag-reorder-s06.png)

四处断点，四个教训：

**① 孤儿把手**——显示面切换 `Clear` 不补回常驻件。写 `Clear` 的同时要写下「补回清单」；判断孤儿很机械：`IsAttachedToVisualTree` 为 false 而 `IsVisible` 为 true。

**② 按下被吞**——ButtonBase 类处理器把 `PointerPressed` 标成已处理，默认订阅永远轮不到。想收按下，必须穿透：

```csharp
grip.AddHandler(Button.PointerPressedEvent, OnGripPressed,
    RoutingStrategies.Bubble, handledEventsToo: true);
```

**③ 提示死键**——四语资源在、生成的字段类缺它，代码硬编码中文：本地化资源和消费侧要一起接线。

**④ 指示线不亮**——装饰层只排布「被装饰」的子项：要么 `SetAdornedElement`，要么自持覆盖层。

修复完，再来一次。拖！2px 指示线亮了，贴着目标块的顶部走。

![第 7 拍](vex-block-drag-reorder-s07.png)

落点由「块中线」决定：第一个中线高于指针的块，就是插入位。

```csharp
if (y < top.Y + Height / 2) { insertBefore = i; break; }
```

松手，落位。模型里三行——目标在出发点之后，下标要补偿 −1；插到相邻块之后等于原地不动，要显式排除。

![第 8 拍](vex-block-drag-reorder-s08.png)

移动之后走整篇重建，而不是增量同步：标题前置装饰、引用分组拓扑都是**依赖块顺序**的状态，只挪个别控件会漏改。凡是不变量与顺序相关的结构操作，整篇重建是更便宜的选项。

反悔了？Ctrl+Z。落位前撤销栈压下了全文快照（结构变化口径），快照带着活动块与选区——文本回去，光标也回到原位。

![第 9 拍](vex-block-drag-reorder-s09.png)

预算双上限：200 条、800 万字符。两道闸防历史污染：`_undoSeparate` 不并条，`_restoringHistory` 回抛不压栈——不然按一次 Ctrl+Z，会把「撤销后的状态」又存成新历史。

出生即死过一次的功能，从此每次发布都要过五关：把手可见挂树、按下出线、松手撤线、落位改序、撤销逐字节还原。探针 `record-reorder` 真鼠标跑一遍，一关不过就发不了版。

![第 10 拍](vex-block-drag-reorder-s10.png)

第 8 篇说过「断言了不变量的探针得真的在门禁里」——这里补上半句：**探针最好在功能出生当天就写**。这十五天里它不是「有 bug」，是「不存在」；出生当天跑一次全流程，静默就不会发生。

漫画之外，代码皆真。

![第 11 拍](vex-block-drag-reorder-s11.png)

---

**写在最后。** 插画的每一格都有出处：文档卡与蓝线来自 `record-reorder` 在真实构建上的录制，实拍对照是真的程序截图。顺带交代 headless 的边界：输入法回车以 `Key.ImeProcessed` 到达、Win32 空白点击清焦点、空文档光标塌陷——headless 一概测不出，靠真机日志加 PostMessage 截图实锤；NativeAOT 反而天然无坑，这段代码没有反射、没有 XAML 名字绑定，v2.1.0.2 起 AOT 门禁一直绿。

Vex 是开源的（MIT），基于 .NET 与 Avalonia，[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)。系列前情：[《块编辑状态机：Typora 式即时编辑的模型层》](https://codewf.com/2026/12/vex-block-editor-state-machine-muya)、[《Avalonia 跨块文本选择》](https://codewf.com/2026/11/vex-cross-block-text-selection)、[《8 小时 42 分：快拖骨架模式的死亡报告》](https://codewf.com/2026/12/vex-fast-drag-skeleton-postmortem)。

**参考**

- [Avalonia 指针与输入事件](https://docs.avaloniaui.net/docs/input-and-pointers)：Pointer 捕获与路由的官方说明
- [Avalonia AdornerLayer](https://api-docs.avaloniaui.net/docs/T_Avalonia_Controls_Primitives_AdornerLayer)：装饰层的排布契约（AdornedElement）
- [ButtonBase](https://api-docs.avaloniaui.net/docs/T_Avalonia_Controls_Primitives_ButtonBase)：按钮基类的按下处理与 Handled 行为
- [Markdig](https://github.com/xoofx/markdig)：Vex 使用的 Markdown 解析库，重排后整篇重建的模型来源
- [Vex](https://github.com/dotnet9/Vex)：文中代码所在的仓库
