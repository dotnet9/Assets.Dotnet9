---
title: "09/37 · 块编辑状态机：即时编辑的模型层"
slug: vex-block-editor-state-machine-muya
description: "Typora 式即时编辑的模型层是一个块级状态机：回车拆块、退格合并降级、块首标记转换、围栏补全、有序列表编号自动递增。Vex 把它做成零 UI 依赖的纯逻辑层（语义对齐 Mark Text 的 muya），键盘矩阵用纯模型单测钉死。讲清焦点指令的设计、标记清理的不变式，和 IME 下按键归一化的坑。"
date: 2026-12-01 06:02:00
lastmod: 2026-12-01 19:40:00
cover: 2026/12/vex-block-editor-state-machine-muya-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - Avalonia
  - Markdown
  - C#
  - 即时编辑
  - 状态机
draft: false
---

![封面](vex-block-editor-state-machine-muya-cover.svg)
这个系列的前四篇都在编辑器的"性能与交互外围"打转：[回写端每键 22×](https://codewf.com/2026/11/vex-editor-dirty-block-writeback)、[流式渲染 177×](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[跨块选择](https://codewf.com/2026/11/vex-cross-block-text-selection)、[一键进公众号](https://codewf.com/2026/11/vex-wechat-one-click-copy)。这一篇回到所有人第一眼看到的地方——**即时编辑本身**：像 Typora 那样，在一个"看起来是渲染结果"的界面上直接打字。



![Vex 即时编辑：标题、段落、待办列表连续键入](vex-block-editor-state-machine-muya-intro-overview.gif)

先说清楚这个体验的模型基础。即时编辑的界面里没有一个"大文本框"，文档是一列**块**的列表：一个段落一块、一个标题一块、引用和列表各有自己的组织方式。你敲下的每一个键，都可能只是改某个块的文本，也可能改变"块"这个结构本身——回车把一块拆成两块，退格把两块合并成一块，行首敲 `# ` 把段落变成标题。**结构变化和文本编辑混在同一条按键流水线上**，这就是即时编辑的全部难点。

Vex 的解法是把这条流水线的"结构判决"部分抽成一个零 UI 依赖的纯逻辑层：`MarkdownBlockEditorCore`，语义对齐 [Mark Text](https://github.com/marktext/marktext) 的 [muya](https://github.com/marktext/muya) 模型（[MIT](https://github.com/marktext/marktext/blob/develop/LICENSE)），纯模型单测把键盘矩阵钉死。这篇讲它的状态机怎么设计、每条规则为什么长那样，以及哪些 C# 细节能搬走。

## 基础：块模型与"焦点指令"

先看模型。每个块是一条记录，字段分两层——身份（Kind + Text）和标记（标题级、缩进层、引用层、任务勾选、有序编号）：

```csharp
public sealed class MarkdownBlockModel
{
    public MarkdownBlockKind Kind { get; set; }      // Paragraph / Heading / ListItem / Quote / Code / ...
    public string Text { get; set; }                 // 块正文（不含标记本身：#、- 都不在 Text 里）
    public int HeadingLevel { get; set; }            // 标题独占：1~6
    public int IndentLevel { get; set; }             // 列表独占：缩进层级
    public bool IsOrdered { get; set; }              // 列表独占：有序 / 无序
    public int OrderedNumber { get; set; }           // 列表独占：显示编号
    public bool IsTask { get; set; }                 // 列表独占：任务项
    public int QuoteDepth { get; set; }              // 引用独占：嵌套层数
    public MarkdownBlockSource? Source { get; set; } // 源码快照：同组块共享（回写与分组都靠它）
}
```

设计的关键决策是**标记挂在块上，而不是藏在文本里**。`# ` 这种标记字符只在解析与序列化时出现，编辑态的块永远知道"我是什么"——标题转换不需要重新解析，渲染层直接按 Kind 分发。代价是每次结构操作都要同步维护这些标记，后面会讲到一条专门为此设的不变式。

再看操作协议。核心类的每个键盘级操作都是**纯模型操作，返回焦点指令**：

```csharp
public sealed record BlockEditResult(bool Changed, int FocusIndex, int Caret);

public BlockEditResult Enter(int index, int caret);
public BlockEditResult? Backspace(int index);
public BlockEditResult? MergeForward(int index);
public bool ConvertBlock(int index, MarkdownBlockKind kind, int headingLevel = 0, ...);
```

`Changed` 告诉 UI 要不要重建块视图，`FocusIndex + Caret` 告诉 UI 光标该落哪。**逻辑层不做任何 UI 的事**——不碰焦点、不触发重绘、不持有控件引用。这个设计换来的东西很实在：67 个单测全部是 `new MarkdownBlockEditorCore(models)` 直接断言，不需要 headless 平台、不需要窗口、跑起来毫秒级；同一个核心类在阅读视图的列表编辑、即时编辑、表格单元格三处 UI 里复用，逻辑只有一份。

## 回车的四种命运

回车是即时编辑里语义最重的键。同一次回车，落在不同的块上有完全不同的行为：

```mermaid
flowchart TD
    K["回车 @ caret"] --> Q1{"什么块？"}
    Q1 -->|"代码块 / 原始块"| N1["不拆块：块内换行<br>交还 UI 原生编辑器"]
    Q1 -->|"空列表项"| N2["降级为普通段落<br>焦点留在当前块"]
    Q1 -->|"标题"| S1["拆块：光标后文本进新块<br>新块降级为段落"]
    Q1 -->|"其他"| S2["拆块：新块继承全部标记<br>有序列表编号自动递增"]
```

**代码块不拆**是硬规则：代码块里的回车就是换行，交给 UI 层的编辑器原生处理，状态机直接返回"未变更"。

**空列表项回车降级**是 Typora 的经典语义：连敲两次回车就退出列表——第一键拆出空列表项，第二键把它降级成普通段落，而且焦点留在当前块（用户的心智是"我退出了列表"，光标不该跳走）。

**有序列表的编号递增**藏着一个容易写错的细节：插入新项之后，**后面同组的每一项编号都要加一**。"同组"怎么判？看这个循环：

```csharp
for (var following = index + 2; following < _models.Count; following++)
{
    var item = _models[following];
    if (!ReferenceEquals(item.Source, model.Source)) break;
    if (item.IsOrdered && item.IndentLevel == model.IndentLevel) item.OrderedNumber++;
}
```

`Source` 是解析器在载入时给每个顶层块记的源码快照，**同一个列表的三项共享同一个 Source 引用**。用引用相等（`ReferenceEquals`）而不是值比较做分组判定，比任何字符串比较都便宜，而且不可能把恰好内容相同的两个独立列表误合成一组——引用是解析结构给的，不是内容凑出来的。遇到不同 Source 或者缩进层级变了（子列表不算同层），循环立刻断开。

回车拆块在真实界面里的样子（光标落在「采样率与触发阈值」之后，回车后文本进新段落，随后直接续写）：

![回车拆块](vex-block-editor-state-machine-muya-enter-split.gif)

## 退格的两段决策

退格在块首按下时，做一个两段决策：

```mermaid
flowchart TD
    B["退格 @ 块首"] --> Q1{"什么块？"}
    Q1 -->|"标题 / 列表 / 引用"| D1["降级为普通段落<br>文本保留，标记清零"]
    Q1 -->|"段落"| Q2{"有前一个可合并的块？"}
    Q2 -->|"是"| M["合并：文本接到前块尾部<br>光标落在合并点"]
    Q2 -->|"否 / 前块不可合并"| N["返回 null<br>交还 UI 默认退格"]
    Q1 -->|"代码块 / 原始块"| N
```

第一段是**降级**：标题块首退格，先退掉标题身份（变成普通段落），再退格才会谈合并——"退两下回到正文"的 Typora 语义。第二段是**合并**：段落的块首退格把当前块并进前一个块，光标落在合并点（前块原文本长度处）。

退格合并的实机演示——先回车拆出第二段，块首退格把两段并回一段：

![退格合并](vex-block-editor-state-machine-muya-backspace-merge.gif)

标题块首退格则是降级而非合并——退掉标题身份回到正文，再退才谈合并：

![标题块首退格降级](vex-block-editor-state-machine-muya-heading-demote.gif)

设计上值得注意的是最后那个 `return null`。状态机不是万能的：首块没有前邻、前块是代码块——这些情况下它明确表态"我处理不了"，UI 层就执行自己默认的退格行为。**逻辑层对能力边界诚实，调用方才敢把默认行为安全地接在 null 后面**。`MergeForward`（Delete 键在块末）是同一套决策的镜像：与下一块合并，光标落合并点。

## 块首标记转换：一次"输入即结构"的判定

muya 模型里最精巧的一块：用户在行首敲 `# `（井号加空格）的**瞬间**，这个块就应该变成标题——不是等解析器事后猜。这就是 `EnterBlockMarker`，它在每个字符输入后做一次判定：

```
输入 "# " 后：edited = "# "，rest = ""，标记 = "#"（1~6 个）
输入 "- " 后：rest = "- " → 无序列表
输入 "1. " 后：rest = "1. " → 有序列表，编号取输入值
输入 "> " 后：引用块内 → 嵌套加深一层
```

判定有几个苛刻的触发条件，每一条都堵着一个误转换的口子：

- **光标必须紧跟标记之后**——文档中部的巧合命中（比如在引用块中间打了个 `# `）不转换；
- **4 个以上空格缩进是代码块形态**，永不转换（CommonMark 的缩进代码规则）；
- **引用块内只有 `>` 参与转换**（嵌套加深），其余标记原样保留——引用里敲 `- ` 是引用里的文字，不该逃出引用；
- **有序编号取用户输入的值**（`3. ` 开头就是从 3 开始），N 最多 9 位防溢出。

判定成功后做的是"标记进结构、正文留干净"：`Text` 更新为去掉标记后的正文，Kind 与标记字段同步改写，光标落在正文起点。

## 不变式：块只携带它消费的标记

所有转换操作都要守住同一条不变式——**块只携带其 Kind 实际消费的标记，离开一种块形态时，这种块的独占标记必须清零**：

```csharp
model.HeadingLevel = kind == MarkdownBlockKind.Heading ? Math.Clamp(headingLevel, 1, 6) : 0;
model.IsTask = kind == MarkdownBlockKind.ListItem && isTask;
model.IsOrdered = kind == MarkdownBlockKind.ListItem && isOrdered;
model.OrderedNumber = kind == MarkdownBlockKind.ListItem && isOrdered ? 1 : 0;
model.QuoteDepth = kind == MarkdownBlockKind.Quote ? Math.Max(1, model.QuoteDepth) : 0;
```

不守这条不变式的后果是"僵尸形态"：一个从有序列表转成引用的块，如果还带着 `OrderedNumber = 7`，哪天再转回列表，编号 7 就凭空复活了——用户明明是从头转的。测试里专门有一组用例钉住它（`Convert_QuoteToListItem_DropsQuotePrefix`、`Convert_ListItemToParagraph_ClearsListMarkers`），每种转换路径都断言旧标记确实清掉了。

这条不变式还有个次生好处：转换操作完全无状态。判断"能不能转"和"转成什么"只看当前的 Kind 和传入参数，不需要回忆这个块的历史——状态机的每一步都是干净的。

块首标记转换在真实界面里的一次连贯演示：`# ` 转标题（字号当场跳变）、回车拆出新段落、`1. ` 起有序列表、回车编号自动递增到 2：

![块首标记转换与列表编号](vex-block-editor-state-machine-muya-marker-convert.gif)

待办列表也能一个标记直达——`[] ` + 空格当场转出复选框项，回车自动续项：

![任务列表标记](vex-block-editor-state-machine-muya-task-list.gif)

## 围栏补全：``` + 回车直接进源码

围栏代码块的入口是独立的：已提交的 ` ``` ` 或 ` ```csharp ` 输入加回车，段落直接转成代码块——语言取标记里的 lang，正文清空，光标归零，**直接进入源码编辑态**（Typora 的行为：敲完 ``` 回车，光标已经在代码块里面了）。

参与条件同样收得紧：只有纯段落能转（引用里的 ``` 是引用的文字），lang 不含空格——也不含反引号（CommonMark 规定 info string 出现反引号就不是合法围栏开头，这条同时堵住上游任何污染把脏语言写进模型的口子）。转出后走的是代码块的编辑路径——回车不再拆块（前面说的硬规则），整个状态机对代码块的态度始终如一。

围栏补全的实际演示：敲 ```csharp 回车，光标直接落进代码块源码编辑：

![围栏补全](vex-block-editor-state-machine-muya-fence-completion.gif)

## 键盘矩阵怎么测：67 个纯模型单测

这套状态机的测试方式是它设计的直接收益。因为零 UI 依赖，测试就是"构造块列表 → 调一个方法 → 断言模型与焦点指令"：

```csharp
var core = new MarkdownBlockEditorCore([new MarkdownBlockModel { Text = "hello" }]);
var result = core.Enter(0, 2);

Assert.True(result.Changed);
Assert.Equal(1, result.FocusIndex);
Assert.Equal("he", core.Blocks[0].Text);
Assert.Equal("llo", core.Blocks[1].Text);
```

67 个用例把键盘矩阵钉成一张表：每种块 × 每个键 × 光标位置（块首/块中/块末/越界），外加一条 `Enter_OnDemoDocument_TyporaFlow` 的组合用例——按真实 Typora 操作序列连敲一整段，逐键断言块列表形状。越界下标、空文档、代码块拒绝、围栏语言的合法性，全部有对应用例。改任何一条规则，矩阵里受影响的格子当场变红。

IME 是矩阵之外单独的一个坑。中文输入法的组合键在 Avalonia 里走的是 `Key.ImeProcessed`，如果状态机只认 `Key.Enter`，IME 激活期间的回车就静默失效。修法在 UI 层做一次归一化——把 `PhysicalKey` 映射回稳定的 `Key` 口径再交给状态机，状态机本身对 IME 无感知。**归一化在边界做，不要让每个业务分支都学一遍 IME**。

## UI 只做两件事

回到 UI 层看它的分工。状态机返回焦点指令后，UI 只做两件事：

1. **渲染状态**：`Changed = true` 时重建受影响的块视图（新块建控件、被合并的块摘除）；
2. **执行焦点**：按 `FocusIndex + Caret` 调 `BeginEdit(caret)`，光标落位。

文本编辑（不改变结构的键入）则完全绕过状态机，走[脏块回写](https://codewf.com/2026/11/vex-editor-dirty-block-writeback)的增量路径——状态机只在结构变化时出场。两条路径的分界线就是 `BlockEditResult.Changed`，界限清晰到可以在撤销栈里分别处理（文本条目按块翻转，结构条目按快照翻转）。

跨块导航（↑↓ 在块边界移动光标）也建立在同一个模型上：状态机不管导航，UI 层在块边界的按键事件里调 `FocusAdjacentBlock`，把焦点和列位置交给相邻块——上一篇文章的选区控制器与这一篇的状态机，在这里共享同一份块列表。

## 落到 C#：几个能搬走的细节

### 操作返回指令，而不是回调

`BlockEditResult(Changed, FocusIndex, Caret)` 是个三字段 record，但它是整个设计里最值钱的决定。逻辑层不调 `Focus()`、不触发事件，只**返回**"世界变成了什么样、光标该在哪"——调用方拿到的是数据，什么时候执行、怎么执行都是它的事。测试因此不需要 mock 任何 UI，断言直接落在数据上。

### 引用相等是分组的合法依据

`ReferenceEquals(a.Source, b.Source)` 这种"比引用不比值"的写法，前提是解析器保证同组块共享同一 Source 实例。共享实例由 `record with` 表达式在冻结/拆块时携带传播（[前一篇](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)的 record 结构共享是同一个手法）——引用相等比内容相等便宜一个量级，而且内容巧合相同的两个独立列表不会被误合并。**能用身份的地方不要用值**，前提是身份由结构保证。

### Clamp 一切外来下标

`Enter` 的第一行就是 `caret = Math.Clamp(caret, 0, model.Text.Length)`。状态机的下标来自 UI（用户光标）、来自测试（手写越界值）、来自撤销恢复（旧快照的偏移），来源不可信就统一钳制。67 个用例里专门有一条 `Enter_CaretClampedToTextLength`——防御写在入口一行，比散在每个分支里的 if 都干净。

### 判定顺序即优先级

`EnterBlockMarker` 的标记判定是一条按优先级排的短路链：`>` 引用最先（它只有一个字符，歧义最大）、引用内排除其余标记、`#` 计数限 1~6、无序 `-/*/＋`、有序 `N./N)`（编号上限 9 位）。这条链的顺序就是 Markdown 语法的歧义裁决顺序——**把优先级写进代码结构里，而不是写在注释里**。

## 参考

- [Mark Text / muya](https://github.com/marktext/marktext)：块编辑语义的对齐来源（MIT），Enter/Backspace/转换的行为基准
- [CommonMark Spec](https://commonmark.org/)：缩进代码块（4 空格）与懒续行的规则出处
- [《Markdown 编辑器每键 22× 提速：脏块回写替代全文序列化》](https://codewf.com/2026/11/vex-editor-dirty-block-writeback)：文本编辑路径的增量回写，与状态机以 Changed 分界
- [《Avalonia 跨块文本选择：渲染层的选择控制器怎么做》](https://codewf.com/2026/11/vex-cross-block-text-selection)：同一份块列表上的交互层
- [《流式 Markdown 渲染 177× 提速：冻结前缀 + 尾部容错》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)：record 结构共享与 Source 传播的前文
