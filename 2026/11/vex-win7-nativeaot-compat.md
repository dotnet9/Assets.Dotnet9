---
title: "04/37 · .NET 11 AOT 跑上 Windows 7"
slug: vex-win7-nativeaot-compat
description: ".NET 11 NativeAOT 在 Win7 上启动报丢失 api-ms-win-core-synch-l1-2-0.dll——用 PE 导入表定位根因：VC-LTL 换 CRT、YY-Thunks 配载 Win8+ API，渲染基线停在 SkiaSharp 3.119.4（4.x 在未打补丁的 Win7 上初始化不了 DirectWrite）。"
date: 2026-11-21 20:12:00
lastmod: 2026-12-11 00:50:00
cover: 2026/11/vex-win7-nativeaot-compat-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - .NET 11
  - NativeAOT
  - Windows 7
  - VC-LTL
  - YY-Thunks
  - Avalonia
draft: false
---

Vex 主分支用 .NET 11 NativeAOT 发布 win-x64——单文件、启动快、用户机器上不用装任何运行时。代价是老系统跟不上：Windows 7 x64 用户双击 Vex.exe，报「丢失 api-ms-win-core-synch-l1-2-0.dll」，连主界面都没见过。

这个缺失的 DLL 并不是一个真实文件。`api-ms-` 前缀的名字来自 Windows 8 引入的 **API Set** 机制：程序声明一个"契约名"，加载器按系统内置的映射表把它翻到真正实现。Win7 的映射表里没有这个契约，加载器直接终止进程——静态导入在第一行代码运行前解析，失败就没有然后。

## 根因定位：PE 导入表

报错只告诉你缺哪个模块，「谁把它引进来的」要靠证据。做法是逐模块扫描 exe 和全部 DLL 的 PE 导入表，逐项对比版本差异：

1. **Vex.exe 本体**——.NET 11 AOT 运行时 PAL（平台抽象层）静态引入 Win8+ 的 `WaitOnAddress` / `WakeByAddressSingle`（线程等待原语，.NET 的锁靠它实现）。微软官方对 .NET 的 Windows 门槛已抬到 Windows 10（.NET 8 起），AOT 运行时不再为老系统保留兼容路径——这不是某次升级引入的回归，是用这个运行时的固有关联；
2. **渲染库版本**——SkiaSharp 4.x 的 libSkiaSharp.dll 同样静态导入这个 api-set；停在 3.119.4 则没有（为什么必须停在 3.119.4，见下文，原因比导入表更深一层）；
3. **av_libglesv2.dll**（ANGLE 加载器）——仍有一条该 api-set 的导入，但它由 Avalonia 在运行时按渲染模式加载，不在进程启动的静态导入链上；加载失败时 Avalonia 的默认顺序 AngleEgl → Software 会回退软件渲染，界面一致，代价是 Win7 上没有 GPU 加速。

## 两层方案：主程序的两类依赖

主程序 exe 的依赖分两类，各用一个工具解决。

### 第一层：VC-LTL 5.3.1，CRT 换回 Win7 自带的那份

主程序对 UCRT 的依赖以 `api-ms-win-crt-*` 的形式躺在导入表里，Win7 上这套契约同样不存在。[VC-LTL](https://github.com/Chuyu-Team/VC-LTL5) 做的事一句话讲完：**把 CRT 的链接目标从 UCRT 换成 msvcrt.dll**——Win7 系统自带，不用装任何 KB 或运行库包。效果直接落在导入表上：主程序引入的模块从 19 个降到 12 个，`api-ms-win-crt-*` 全部消失。

### 第二层：YY-Thunks 1.2.4-beta.2，Win8+ 的 API 链接期配转发

CRT 换完，运行时 PAL 还静态引用着 `WaitOnAddress` 这类 Win8+ 函数。[YY-Thunks](https://github.com/Chuyu-Team/YY-Thunks) 在**链接期**把这类 API 的引用替换成自带的 thunk 代码：Win7 上走它的模拟实现，新系统上直接转发原生 API。这是链接器层面的事，源码一行不用改。

接入就是 Vex.csproj 里两个 PackageReference，版本定在 build/Versions.props：

```xml
<PackageReference Include="VC-LTL" />
<PackageReference Include="YY-Thunks" />
```

两层叠加后，主程序导入表里的 api-ms 清零（实测）。

## 渲染基线：必须停在 SkiaSharp 3.119.4

Avalonia 12.2.1 自己的依赖基线就是 SkiaSharp 3.119.4 / HarfBuzzSharp 8.3.1.3，但传递依赖会把它悄悄抬走：Svg.Skia 自 5.2.0 起最低要求 SkiaSharp 4.148.0（Svg.Controls.Skia.Avalonia 自 12.0.0.14 起跟随 5.2 系）。而 4.x 有两层问题，第二层在纯净 Win7 上是致命的：

- **导入表多一条 api-set**：Win7 报「丢失 api-ms-win-core-synch-l1-2-0.dll」；
- **加载方式变更**：反汇编 17 个版本的 libSkiaSharp.dll，3.x 用普通 `LoadLibraryW` 加载 dwrite.dll；4.x（4.148.0～4.159.0 全部）改用 `LoadLibraryExW(LOAD_LIBRARY_SEARCH_DEFAULT_DIRS)` 且无回退。微软文档标注该标志在 Win7 上需要 [KB2533623](https://support.microsoft.com/kb/2533623)（后由 KB3063858 取代），全新安装的 SP1 没有——DirectWrite 加载失败，Skia 的字体管理器返回 NULL，SkiaSharp 对空句柄取值，启动即崩（`SKTypeface.get_Default` 空引用）。

第二个问题没有任何用户态的绕法：加载调用在官方预编译二进制里，搜索标志不被系统支持就是失败。所以 Vex 把 Svg.Skia 钉在 5.1.1（Svg.Controls.Skia.Avalonia 钉在 12.0.0.13，最后一个基于 5.1.1 的版本），随 Avalonia 解析出 SkiaSharp 3.119.4 / HarfBuzzSharp 8.3.1.3——这两个版本的原生库不导入 api-set，静态导入全部是 Win7 自带模块。约束和原因写在 build/Versions.props 的注释里，防止后续升级无感地带走兼容性。

「装过 WebView2 的机器上 4.x 也能跑」是个诊断陷阱：WebView2 的 Win7 前置更新恰好补齐了 KB2533623 这块，崩溃只在纯净系统上现形。判断一台 Win7 有没有这个前提，在 PowerShell 里查 kernel32 是否导出 `AddDllDirectory` 即可：

```powershell
Add-Type -Namespace W -Name K -MemberDefinition '[DllImport("kernel32.dll")] public static extern IntPtr AddDllDirectory(string p);'
try { [void][W.K]::AddDllDirectory('C:\Windows'); 'KB2533623/KB3063858: present' }
catch [System.EntryPointNotFoundException] { 'KB2533623/KB3063858: MISSING' }
```

## 验证

三道验证收尾：

- **PE 导入表扫描**：Vex.exe 的 api-ms 导入由 VC-LTL 与 YY-Thunks 消掉；随包原生库（libSkiaSharp 3.119.4 / libHarfBuzzSharp 8.3.1.3）静态导入全部是 Win7 自带模块；
- **Win11 冒烟**：AOT 发布产物 `--verify-ui` 64 次渲染零操作错误——新系统路径没有被兼容改动碰坏；
- **Win7 x64 真机**：全新安装、未打任何补丁的 SP1 虚拟机安装启动进入主界面（用户实测确认）。

## 收尾

win7-archive 分支（.NET 10 + 旧 SkiaSharp 的冻结线，停在 1.20.1.0）正式删除——主线已兼容，冻结分支没有存在的理由。

一条主线，从 Win7 跑到 Win11，维护成本回到一份代码。

延伸阅读：此前《[Windows 7 上的 .NET Native AOT 启动崩溃：别先怪字体，先对齐渲染依赖](/2026/09/dotnet-native-aot-win7-skia-dependency)》记录了另一次同症状的崩溃——那次是渲染依赖版本没对齐。两件事合起来是同一句话：桌面应用的 Win7 兼容 = 运行时两层（VC-LTL + YY-Thunks）+ 渲染基线（SkiaSharp 3.119.4），三者缺一不可，且渲染基线必须钉住，传递依赖随时会把它抬走。

---

> 本文在 Vex（基于 .NET 与 Avalonia 的开源 Markdown 编辑器）中写作完成。
