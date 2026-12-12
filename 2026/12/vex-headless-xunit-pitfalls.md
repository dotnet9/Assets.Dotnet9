---
title: "23/37 · headless 单测的四个坑"
slug: vex-headless-xunit-pitfalls
description: "Avalonia headless 单测的四个实锤坑：渲染平台只在 headless UI 线程可用、并发初始化竞态、集合夹具组合范式与 MouseMove 修饰键，再把 headless 走到录制端录博文动图。库级单测全绿不等于真机行为。"
date: 2026-12-12 12:30:00
lastmod: 2026-12-12 12:30:00
cover: 2026/12/vex-headless-xunit-pitfalls-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Avalonia
tags:
  - Avalonia
  - xUnit
  - 单元测试
  - headless
  - C#
draft: false
---

![封面](vex-headless-xunit-pitfalls-cover.svg)

Vex 的控件库几乎每条修复都带着回归测试，其中一大批测试没有窗口——跑在 Avalonia 的 headless 平台上。这篇讲四个实锤坑，以及 headless 的另一个用法：录博文动图。

![第 1 拍](vex-headless-xunit-pitfalls-i01.png)

headless 的官方定位：没有可见窗口，但控件树、样式、布局、数据绑定全是真的；`UseHeadlessDrawing = false` 时渲染走 Skia 离屏，`CaptureRenderedFrame()` 还能把帧抓成位图。

听起来很美，坑全在细节里：渲染平台有线程亲和、初始化有竞态、夹具要成套、模拟输入要带修饰键。四个坑都出过真实事故，一个一个说。

![第 2 拍](vex-headless-xunit-pitfalls-i02.png)

**坑一：渲染平台只认 headless UI 线程。** 公式转图测试在工作线程 `RenderTargetBitmap` 一画，当场炸出 Unable to locate 'Avalonia.Platform.IPlatformRenderInterface'。

渲染接口只在 headless UI 线程可用，工作线程上没人初始化它；修法是断言一律 `platform.Run` 派发。mermaid 用例不用派发——它走纯 Skia 光栅。7 项回归（11 月 29 日，428 项全绿）的边界就画在这。

![第 3 拍](vex-headless-xunit-pitfalls-i03.png)

**坑二：并发初始化竞态。** 夹具注释：xUnit 串行执行仍可能更换工作线程。测试类没挂集合，在 worker 线程构造 Styles 与 ResourceDictionary，与会话初始化并发，AvaloniaHeadlessPlatform 跨线程异常。

表象极其误导：挂的不是肇事类，是一大片不相干测试集体变红，肇事类反而全绿。规则由此定死：凡构造 Avalonia 类型的测试类，必须挂 `[Collection("AvaloniaPlatform")]`。样式测试搬进集合后，434 项全绿。

![第 4 拍](vex-headless-xunit-pitfalls-i04.png)

**坑三：夹具要成套。** 集合夹具按 xUnit 共享上下文范式搭：`[CollectionDefinition]` 加 `ICollectionFixture` 定义集合，测试类挂 `[Collection]` 注入同一个夹具。夹具里只有一个静态会话：

```csharp
private static HeadlessUnitTestSession StartSession()
{
    // 控件构造路径会打点日志（如 MarkdownLiveEditorView.SetText），宿主未初始化时 Logger 会抛异常。
    CodeWF.Toolkit.Logging.Logger.Initialize(new CodeWF.Toolkit.Logging.LoggerOptions
    {
        MinimumLevel = Microsoft.Extensions.Logging.LogLevel.Warning,
        EnableConsole = false,
    });
    return HeadlessUnitTestSession.StartNew(typeof(TestEntryPoint), AvaloniaTestIsolationLevel.PerAssembly);
}
```

入口类只有一件事：`UseSkia()` 配 `UseHeadlessDrawing = false`。headless 才有真 Skia 渲染，`RenderTargetBitmap`、抓帧、像素断言全靠它——这是 headless 单测的最低配置。

```csharp
public sealed class TestEntryPoint
{
    public static AppBuilder BuildAvaloniaApp() => AppBuilder.Configure<Application>()
        .UseSkia()
        .UseHeadless(new AvaloniaHeadlessPlatformOptions { UseHeadlessDrawing = false })
        .AfterSetup(_ => Application.Current!.Styles.Add(
            new global::CodeWF.Avalonia.Markdown.Themes.MarkdownThemes()));
}
```

![第 5 拍](vex-headless-xunit-pitfalls-i05.png)

**坑四：指针注入要带修饰键。** 12 月 11 日修真机壳表格选区时实锤（更新日志记于 V2.4.1.0）：`window.MouseMove(point)` 默认 `RawInputModifiers.None`，拖选状态在第一帧 move 就被清掉。

表象是「按下有锚点、一动全清空」；直调选择控制器 API 却一切正常。事件链与直调的判定分叉是定位的关键——控制器只认修饰键，直调路径自己带了，事件链没带。

```csharp
var press = Center(anchor);
var release = Center(tail);
window.MouseMove(press, RawInputModifiers.None);
window.MouseDown(press, MouseButton.Left, RawInputModifiers.LeftMouseButton);
Dispatcher.UIThread.RunJobs();
for (var step = 1; step <= 6; step++)
{
    var point = new Point(
        press.X + (release.X - press.X) * step / 6,
        press.Y + (release.Y - press.Y) * step / 6);
    window.MouseMove(point, RawInputModifiers.LeftMouseButton);
    Dispatcher.UIThread.RunJobs();
}
```

![第 6 拍](vex-headless-xunit-pitfalls-i06.png)

修法在探针里就一行：每步 move 显式带上 `RawInputModifiers.LeftMouseButton`。同一提交还修了一处 BringIntoViewOnFocusChange 焦点滚动漂移，属另一篇短文，不展开。

**headless 的另一头是录制端。** DemoGifRecorder（12 月 1 日合入，随 V2.2.2.3）把真实程序跑在 Headless 窗口里录博文动图：模拟键盘逐字符驱动即时编辑，每一帧抓位图。帧驱动的骨架：

```csharp
private static void PumpFrames(Window target, int frames)
{
    for (var i = 0; i < frames; i++)
    {
        var dispatcherFrame = new DispatcherFrame();
        using var timer = DispatcherTimer.RunOnce(() => dispatcherFrame.Continue = false, TimeSpan.FromMilliseconds(100));
        Dispatcher.UIThread.PushFrame(dispatcherFrame);
        target.UpdateLayout();
        AvaloniaHeadlessPlatform.ForceRenderTimerTick();
        Dispatcher.UIThread.RunJobs();
    }
}
```

![第 7 拍](vex-headless-xunit-pitfalls-i07.png)

捕获用 `window.CaptureRenderedFrame()`，编码用 ImageSharp：帧延迟 8 厘秒（80ms），按帧数摊派 4~12 厘秒、目标 5.5 秒。产品约束进管线：超微信 300 帧上限，延迟降到 3 厘秒。

录制序列全是真实事件：`TextInputEvent` 逐字符、`KeyDownEvent` 回车与退格。有个细节要伺候：代码块编辑框每字符提交后会被宿主重建，录制器得等焦点回归再打字，否则后续字符打进语言框。

![数字卡](vex-headless-xunit-pitfalls-i08.png)

**最后的坑不在 headless 里，在条件清单里。** 库级短文档单测全绿不等于真机行为：虚拟化宿主只在长文档真机壳条件下激活，惰性块解体重建、分帧续建这些路径，单测根本没走到。

所以选区类回归上真机壳探针：真实 MainWindow、Vex 主题、虚拟化宿主、工具条工厂，三场景——虚拟化首渲染拖选、滚走滚回再拖选、短文档对照。提交原话：库级单测全绿但真机表格仍无法选择，差异全在真实宿主条件。

![第 8 拍](vex-headless-xunit-pitfalls-i09.png)

**写在最后。** 三条能搬走的：

一、渲染平台有线程亲和：离屏绘制与抓帧的断言，一律经夹具派发到 headless UI 线程——报错长在别人脸上，表象与根因隔着一层初始化。

二、凡构造 Avalonia 类型的测试类，一律入 `[Collection]`：竞态的表象是一大片不相干测试变红，肇事类反而全绿。

三、模拟输入要模拟完整语义：修饰键是拖选状态的一部分；库级单测全绿不等于真机行为，测试条件要对齐真机条件。

夹具、公式转图测试与动图录制器都在开源的 Vex 里。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [Avalonia Headless 测试平台（官方文档）](https://docs.avaloniaui.net/docs/concepts/headless)：headless 提供完整控件树与离屏渲染，`UseHeadlessDrawing = false` 走 Skia、`CaptureRenderedFrame` 抓帧——坑一与录制器的官方底座
- [xUnit：Sharing Context Between Tests](https://xunit.net/docs/shared-context)：`[CollectionDefinition]` 与 `ICollectionFixture` 的夹具生命周期——坑二、坑三的机制出处
- [《流式 Markdown 渲染 177× 提速：冻结前缀 + 尾部容错》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)：同系列前情，渲染管线与图片模块的背景
- [《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)：同系列前情，headless 测试所在运行时环境的由来
- [Vex](https://github.com/dotnet9/Vex)：夹具、公式转图测试与动图录制器所在的仓库
