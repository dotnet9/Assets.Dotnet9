---
title: "36/37 · 纯净 Win7 逼出的渲染基线"
slug: vex-win7-render-baseline-skia-loadlibrary
description: "同一份 NativeAOT 产物，旧虚拟机跑了三周，纯净 Win7 SP1 启动即崩。反汇编 17 个版本的 libSkiaSharp.dll 找到分界：SkiaSharp 4.x 改用 LoadLibraryExW 加载 dwrite.dll 且无回退，而这个搜索标志在未打补丁的 SP1 上不存在。本篇讲搜索标志的系统差异、二进制验证、垫片退役与传递依赖的坑。"
date: 2026-12-12 19:00:00
lastmod: 2026-12-12 19:00:00
cover: 2026/12/vex-win7-render-baseline-skia-loadlibrary-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - NativeAOT
tags:
  - NativeAOT
  - Windows 7
  - SkiaSharp
  - LoadLibraryExW
  - DirectWrite
draft: false
---

![封面](vex-win7-render-baseline-skia-loadlibrary-cover.svg)

全新安装、一个补丁都没打的 Win7 SP1 虚拟机，装上刚构建出来的 Vex，双击，进程没了。

![第 1 拍](vex-win7-render-baseline-skia-loadlibrary-i01.png)

崩点在启动最初的字体初始化：`SKTypeface.get_Default` 抛空引用——SkiaSharp 对一个空句柄取了值。蹊跷的是，同一份 AOT 产物，在服役三周的旧虚拟机上一直跑得好好的。

前情回顾：VC-LTL 换 CRT、YY-Thunks 配 Win8+ API，主程序导入表的 api-ms 已经清零，预编译库的残留由一个 105KB 垫片兜着。加载器那关有垫片挡住，这次崩在了更后面。

![第 2 拍](vex-win7-render-baseline-skia-loadlibrary-i02.png)

**坑一：两台 Win7，两种命。**

环境差异类 bug 的正确姿势：先别加兼容代码，把两台机器摆在一起找差异。差异很快浮出来——旧 VM 装过 WebView2，它的 Win7 前置更新顺带补齐了一族系统补丁；纯净 SP1 停在出厂状态。

「旧机器一直正常」不是基线，是运气。换台干净机器复现，比再加一层兼容代码更接近真相。

![第 3 拍](vex-win7-render-baseline-skia-loadlibrary-i03.png)

**半个现代 API：搜索标志是补丁送来的。**

`LOAD_LIBRARY_SEARCH_DEFAULT_DIRS` 就是「应用目录 + System32 + 用户目录」的组合；老式 `LoadLibraryW` 没有这套标志，走系统默认搜索顺序，哪都能用。冷知识在这：这组标志在老系统上不是天生就有的——微软文档标注，Windows 7 / Server 2008 R2 / Vista / Server 2008 要先装 [KB2533623](https://support.microsoft.com/kb/2533623)（后来由 KB3063858 取代），XP 和 Server 2003 干脆不支持。

想探测一台机器在不在，用 `GetProcAddress` 探一下 kernel32 导没导出 `AddDllDirectory` 就知道。纯净 SP1 没有这笔更新：4.x 用 `LoadLibraryExW` 加载 dwrite.dll 时带着系统不认识的标志直接失败，Skia 的字体管理器建不起来、返回 NULL，而这条调用没有回退。

![第 4 拍](vex-win7-render-baseline-skia-loadlibrary-i04.png)

**二进制才是发出的东西。**

定位的转折点在方法论：源码是上游 main 分支的，实际发出去的却是官方预编译的 libSkiaSharp.dll——两者不必一致。验证假设别读源码，反汇编产物。

把 17 个版本的 libSkiaSharp.dll 逐一反汇编对照，分界线干净利落：3.x 全部用普通 `LoadLibraryW` 加载 dwrite.dll；4.x 从 4.148.0 起改用 `LoadLibraryExW(LOAD_LIBRARY_SEARCH_DEFAULT_DIRS)` 且无回退——4.148.0～4.159.0 抽查的十一个版本无一例外。

3.119.4 在线内，4.148.0 起全部阵亡。这条调用躺在预编译二进制里，应用侧没有任何用户态的绕法。

**修法：基线停回 3.119.4，垫片退役。**

![第 5 拍](vex-win7-render-baseline-skia-loadlibrary-i05.png)

既然 4.x 在纯净 Win7 上无解，渲染基线就停回 3.119.4：Svg.Skia 从 5.2.5 退到 5.1.1，Svg.Controls.Skia.Avalonia 退到最后一个基于 5.1.1 的 12.0.0.13。SkiaSharp 和 HarfBuzzSharp 不再钉版、也不再直接引用，随 Avalonia 12.2.1 自己的依赖基线解析出 3.119.4 / 8.3.1.3。

```xml
<!-- build/Versions.props：约束与原因写在版本变量头顶 -->
<!-- Svg.Skia 5.2.0 起最低要求 SkiaSharp 4.148.0；4.x 的 libSkiaSharp 以 LOAD_LIBRARY_SEARCH_DEFAULT_DIRS 加载 dwrite，
     未打 KB2533623 的 Win7 上字体管理器建不出来（启动 NRE）。5.1.1 随 Avalonia 解析出 SkiaSharp 3.119.4（普通 LoadLibraryW）；
     Svg.Controls.Skia.Avalonia 须同步停在最后一个 5.1.1 基线版 12.0.0.13。 -->
<SvgSkiaVersion>5.1.1</SvgSkiaVersion>
```

下次谁想顺手升级，答案已经摆在现场。基线退回 3.119.4 还有意外收获：垫片可以退役了。

![第 6 拍](vex-win7-render-baseline-skia-loadlibrary-i06.png)

3.119.4 / 8.3.1.3 的原生库导入表里根本没有 api-ms-win-core-synch-l1-2-0，启动静态导入链上还剩的引用只有运行时按渲染模式加载的 ANGLE 加载器 av_libglesv2.dll。服役三周、用 SRWLock + 条件变量模拟 futex 的 105KB 垫片因此退役，连同源码和随包复制项一起移除。

ANGLE 加载失败时，Avalonia 按默认顺序 AngleEgl → Software 回退软件渲染——界面一致，代价只是 Win7 上没有 GPU 加速。Win7 兼容就此收敛成两层：VC-LTL 管主程序 CRT，YY-Thunks 管主程序的新系统 API。

垫片留下的全部遗产，就是这五行导出映射：

```c
LIBRARY api-ms-win-core-synch-l1-2-0
EXPORTS
    WaitOnAddress = shim_wait
    WakeByAddressSingle = shim_wake_one
    WakeByAddressAll = shim_wake_all
```

想找回 Win7 上的 ANGLE 硬件加速，按前文第三层把垫片放回 exe 同目录即可。

![数字卡](vex-win7-render-baseline-skia-loadlibrary-i07.png)

验证数字留在提交里：四套 xunit 551/60/43/79 全过，AOT 发布与运行时自检通过，纯净 Win7 x64 实测启动正常。裁剪基线 win-x64 135 → 136——Svg.Model 5.1.1 两处 `TypeDescriptor.GetConverter` 的 IL2026，调用自带 try/catch 兜底。修复随 v2.4.0.0 发布（2026-12-11 打 tag）。

**同机连环第二案：语言键名。**

崩溃修完复测，纯净 Win7 上又冒出一案：界面显示的是资源键名而不是译文，Win11 上同样的 AOT 产物却正常。闭环它的是另一个简化：启动语言判定不再探测系统语言——Windows「首选 UI 语言列表」顺序会残留，装过日语语言包的机器 ja 排在 zh 前，中文系统曾被默认成日语（真机案例）。

![第 7 拍](vex-win7-render-baseline-skia-loadlibrary-i08.png)

新规则只有一句：配置了就用配置的，没配置过一律中文简体。

```csharp
private string GetInitialCulture(string? savedCultureName)
{
    if (FindLanguage(savedCultureName) is { } savedLanguage)
    {
        return savedLanguage.CultureName;
    }

    return "zh-CN";
}
```

判定可预测之后，2026-12-11 真机 Win7 复测：语言显示与切换正常，键名遗留随之闭环。两案合并是同一句教训：环境差异 bug 的终点，不是更多兼容代码，而是一台能复现的干净机器。

**写在最后。** 三条能搬走的：

一、环境差异 bug，先换台干净机器复现。旧机器上的「一直正常」可能只是补丁齐——旧 VM 装 WebView2 时被顺带补了课，垫片方案因此三周没露馅。

二、源码是假设，二进制才是发出的东西。17 个版本的 libSkiaSharp.dll 反汇编对照，把分界线钉在 4.148.0；预编译产物的行为，要用产物本身验证。

三、渲染基线要钉住，还要写明为什么。Svg.Skia 5.2.0 起最低要求 SkiaSharp 4.148.0，一次顺手升级就能抬走基线；约束记进 build/Versions.props 注释，让下一个想升级的人先看到代价。

这是《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》的续篇——那篇的三层方案，如今收敛为两层加一条钉住的渲染基线。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)。

**参考**

- [LoadLibraryExW function（Microsoft Learn）](https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-loadlibraryexw)：LOAD_LIBRARY_SEARCH_DEFAULT_DIRS 的组成，及「Win7 需先装 KB2533623、可用 GetProcAddress(AddDllDirectory) 探测」的官方标注
- [KB2533623（Microsoft Support）](https://support.microsoft.com/kb/2533623)：给 Win7 / Vista 补上 LOAD_LIBRARY_SEARCH_* 标志的那笔更新，纯净 SP1 没有
- [KB3063858（Microsoft Download Center）](https://www.microsoft.com/en-us/download/details.aspx?id=47442)：取代 KB2533623 的后续安全更新
- [Vex](https://github.com/dotnet9/Vex)：文中渲染基线、版本注释与垫片退役落地的仓库
