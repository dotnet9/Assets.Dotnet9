---
title: "27/37 · 即时编辑三件套：斜杠、拖放、粘贴"
slug: vex-instant-editor-slash-dragdrop-paste-cascade
description: "8 张插画讲透即时编辑三件交互：输入 / 弹出块菜单（不拦输入、IME 安全）、拖图片按落点插入（双链路防双触发）、粘贴网页自动转 Markdown（三级分流带损失清单）——外加两条输入通道、Tunnel 拦截与光标锚定三堂课。"
date: 2026-12-12 14:30:00
lastmod: 2026-12-12 14:30:00
cover: 2026/12/vex-instant-editor-slash-dragdrop-paste-cascade-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Avalonia
tags:
  - Avalonia
  - C#
  - 路由事件
  - 剪贴板
  - IME
draft: false
---

![封面](vex-instant-editor-slash-dragdrop-paste-cascade-cover.svg)

我们在 Vex 的即时编辑模式里补了三件 Typora 式交互：输入一个斜杠弹出块菜单，把图片文件拖进正文按落点插入，粘贴网页内容自动转 Markdown。三件都是「编辑器接住用户动作」的小事，凑在一起正好覆盖 Avalonia 输入系统的三堂课。

![第 1 拍](vex-instant-editor-slash-dragdrop-paste-cascade-i01.png)

先交代门牌：即时编辑自 2026-12-02 起改为显式开启，定位是体验性功能。入口在工作区顶部切换条最右侧——点开那颗显示当前布局名的按钮（比如「布局：源码」），在布局预设画廊里选「即时编辑」这张卡片。

选过一次会落盘认领标记，此后每次启动都固定进即时模式；没认领过的旧配置一律回落源码。三件交互都只在即时模式下可用，第 1 件是斜杠菜单，踩在键盘输入的地基上。

**第 1 件：斜杠菜单。** Avalonia 里一个按键走两条通道：`KeyDown` 路由事件报告「按了哪个物理键」，`TextInput` 只送「已提交的文本」。

![第 2 拍](vex-instant-editor-slash-dragdrop-paste-cascade-i02.png)

输入法组合期的拼音不算已提交——组合串走 `PreeditText`，候选确认后才产生一个 TextInput。这条时序差决定了菜单的设计原则：**触发，但不拦输入**。

「/」与后续字符照常进文本框，兼作过滤串；对输入法来说这就是普通打字，组合流程不会被打断。同一条 TextEntering 通道还兼管块首标记转换族——`#` 空格变标题、`-` 空格变列表——slash 菜单是它的邻居，不抢它的活。触发判定就挂在 TextInput 通道上。

![第 3 拍](vex-instant-editor-slash-dragdrop-paste-cascade-i03.png)

**坑一：TextEntering 在插入之前触发。** 回调名叫「Entering」，听着像「输完之后」，实际时机在 TextBox 默认插入之前——此刻「/」还没落进文本框。判定用的 `slashText[slashCaret - 1]`，取到的是插入点的前一个字符，「块首或空白后」全靠它。

```csharp
if (e.Text is not { Length: > 0 } input || sender is not MarkdownBlockView { ActiveEditor: { } box } view) return;
// slash 菜单触发："/" 且位于块首/空白后（不吞字符——"/" 照常进入文本作为过滤基底）。
if (input == "/")
{
    var slashCaret = Math.Min(box.SelectionStart, box.SelectionEnd);
    var slashText = box.Text ?? string.Empty;
    if (slashCaret == 0 || char.IsWhiteSpace(slashText[slashCaret - 1]))
    {
        TryOpenSlashMenu(view, box);
    }
}
// …后面照常执行 TextBox 默认插入，"/" 原样落进文本。
```

菜单本体是纯逻辑 ViewModel：11 项全块类型、忽略大小写包含匹配、上下键循环回绕；确认按项分流——块类型走转换，表格与分隔线插模板文本。弹层用 Popup 锚定光标：`GetTextBounds` 拿像素矩形，`TranslatePoint` 换算坐标系。

**坑二：Enter 是有主人的。** 菜单开着时按 Enter，块级处理器的本行是「拆块」，想让 Enter 改行归菜单就得提前截住。路由事件分 Tunnel 与 Bubble 两趟，Tunnel 从根向下先跑，把拦截挂在这趟就快人一步。

![第 4 拍](vex-instant-editor-slash-dragdrop-paste-cascade-i04.png)

```csharp
private void OnBlockKeyDown(object? sender, KeyEventArgs e)
{
    if (_slash is not null && sender is MarkdownBlockView slashView && ReferenceEquals(slashView, _slashBlock))
    {
        switch (e.Key)
        {
            case Key.Enter:
            case Key.Tab:
                ConfirmSlashMenu();
                e.Handled = true;
                return;
            // …Down/Up 循环导航、Escape 关闭，同款 Handled 拦截。
```

挂接处只有一行：`view.AddHandler(InputElement.KeyDownEvent, OnBlockKeyDown, RoutingStrategies.Tunnel)`。确认的最后一刀是删掉「/过滤」区间再应用转换，回写与撤销都走既有快照链路——菜单不是旁路，是主编排的一部分。

方向键里只有左右不拦：光标一动菜单自动关，键还给文本框。**第 2 件：图片文件拖放。** 拖一张图片进窗口有两条链路候着：窗口级管「打开文档」，编辑器子树管「按落点插入」——两条都命中就是双份插入，修法是编辑器这层标 Handled，冒泡到窗口就停。

![第 5 拍](vex-instant-editor-slash-dragdrop-paste-cascade-i05.png)

```csharp
private void OnImageFileDrop(object? sender, DragEventArgs e)
{
    if (FindFirstImageFilePath(e) is null)
    {
        return;
    }

    e.DragEffects = DragDropEffects.Copy;
    e.Handled = true;
    _ = InsertImageFileAtDropAsync(e);
}

// 落点定位：纵坐标找最近块 → 聚焦 → 块内命中偏移；定位失败落活动块光标。
var index = FindNearestBlockIndex(e.GetPosition(_container).Y);
```

拦截只认「图片文件落在编辑器里」这一组合，不是图片就不吞。落点定位与指针点击共用同一命中口径：纵坐标找最近块，聚焦，块内偏移换算光标。插入走公共入口 `InsertImageFileAsync`：saver 落盘到文档旁的 assets/（偏好可改），成功插 `![](相对路径)`，失败一个字符都不插。

**第 3 件：粘贴级联。** Ctrl+V 的内容花样最多：可能是截图、图片文件、一段网页、一串纯文本。Vex 的答案是级联回落：图片落盘插入（与拖放同入口）、带 HTML 的转 Markdown、最后一级落回 TextBox 默认粘贴，纯文本维持原行为。

![第 6 拍](vex-instant-editor-slash-dragdrop-paste-cascade-i06.png)

HTML 的读取有三个格式名依次试：`text/html`、macOS 的 `public.html`、Windows 的「HTML Format」。第三种就是 CF_HTML，官方连字节偏移头的文法都有规范，Windows 上复制网页走的基本是它。级联的主干很短：

```csharp
// HandleClipboardPasteAsync 主干（// … 省略空值守卫与 try/catch 回落）：
if (await HandleClipboardImagePasteAsync()) return true;

var html = await MarkdownClipboardHtmlReader.TryReadHtmlAsync(clipboard);
if (string.IsNullOrWhiteSpace(html)) return false;
var result = converter.Html2MarkdownWithIssues(html);
if (string.IsNullOrWhiteSpace(result.Markdown)) return false;
InsertText(result.Markdown);
HtmlPasteCompleted?.Invoke(this, new MarkdownHtmlPasteCompletedEventArgs(result.Issues.Count));
return true;
```

**坑三：转换必有损失，损失要报数。** 网页里的 svg、script 这类元素注定带不过来，没认出来的标签只能退化成子内容。转换器把两类损失记成清单（`dropped-element` / `unknown-element`），转换继续、不打断。

![核查卡](vex-instant-editor-slash-dragdrop-paste-cascade-i07.png)

宿主拿到清单发一条轻提示：「已从 HTML 转换粘贴，N 项未能保留（样式与脚本×2、图片×1）」。要什么给什么，比一句含糊的「已转换」诚实得多。

清单怎么穿过深递归的静态转换方法族？没有层层加参数，用了一个 ThreadLocal 线程槽：带清单的重载进门时挂上收集列表，旧重载读到的恒为 null，零成本。顺带修了个死接线——源码编辑器那侧转换器注册了却没人消费，这次一起接上。

![数字卡](vex-instant-editor-slash-dragdrop-paste-cascade-i08.png)

三件交互的行为都有测试钉着：斜杠菜单 9 个（状态机 7 个纯测、接线 2 个走 headless），图片拖放 3 个，HTML 转换 5 个。数字不是功劳簿，是回归时先跑起来的那排哨兵——包括 headless 平台上弹不开的 Popup：状态机照常断言，弹层随平台。

**写在最后。** 三条能搬走的：

一、输入系统的两条通道是交互设计的地基：`TextInput` 只收已提交文本，IME 组合走 `PreeditText`；要「改一个键的语义」，得在 Tunnel 趟动手，Bubble 到达时块级处理已经做完了。

二、可触发的交互别拦输入。斜杠菜单从触发到过滤全程不吞字符，文本框状态永远是真值，输入法、撤销、过滤串三者互不亏欠。

三、多来源内容走级联回落，转换要说实话：能转的转，转不了的列清单报数，最后一级永远留给默认行为——用户宁可要原文，不要静默吞掉。

三件交互都在开源的 Vex 里（即时编辑模式，布局画廊显式开启）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [Avalonia 路由事件](https://docs.avaloniaui.net/docs/concepts/input/routed-events)：Tunnel/Bubble 策略与 Handled 语义，坑二的依据
- [Drag and drop（Avalonia 文档）](https://docs.avaloniaui.net/docs/input-interaction/drag-and-drop)：AllowDrop 与 DragOver/Drop 事件，拖放双链路的挂法
- [HTML Clipboard Format（Microsoft Learn）](https://learn.microsoft.com/en-us/windows/win32/dataxchg/html-clipboard-format)：Windows「HTML Format」即 CF_HTML 的官方规范，三级读取的第三级
- [Vex](https://github.com/dotnet9/Vex)：三件交互落地的仓库（MarkdownLiveEditorView 与 MarkdownSlashMenuViewModel 等）
