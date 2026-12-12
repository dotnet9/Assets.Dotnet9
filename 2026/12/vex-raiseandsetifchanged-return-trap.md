---
title: "21/37 · 一个返回值，面板永不隐藏"
slug: vex-raiseandsetifchanged-return-trap
description: "VM 状态全对，界面却卡死：切换文件后图片对比面板赖着不隐藏。6 张插画讲完这次复现与修复——RaiseAndSetIfChanged 返回的是新值，不是「变了没」。"
date: 2026-12-12 11:30:00
lastmod: 2026-12-12 11:30:00
cover: 2026/12/vex-raiseandsetifchanged-return-trap-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - C#
  - ReactiveUI
  - Avalonia
  - MVVM
draft: false
---

![封面](vex-raiseandsetifchanged-return-trap-cover.svg)

用户发来一张截图：修改列表从 png 切到 xlsx，文本 diff 上叠着两个白色空块——图片面板的「旧版本」「新版本」卡片，本该隐藏，赖着不走。

![第 1 拍](vex-raiseandsetifchanged-return-trap-i01.png)

图片对比面板是点开图片时的预览区，显隐由布尔属性 `IsImageDiff` 派生。怪就怪在：VM 里已是 false，界面纹丝不动。

**链路：通知没发，绑定就死。**

Avalonia 编译绑定不轮询，只认 INPC：通知发出来，绑定才重算。绑到面板的是派生属性 `ShowWorkdirImageDiff`，联动通知必须有人发——断了，VM 再对界面也卡在旧值上。

![第 2 拍](vex-raiseandsetifchanged-return-trap-i02.png)

**误用：把新值当「变了没」。** 当时的写法大意，是把联动刷新挂在 `if (this.RaiseAndSetIfChanged(...))` 的返回值上（示意，非源码引用）。

想当然读作「值变了才联动」，可它返回的是新值本身——实际是「新值为 true 才联动」，变 false 永远不走。不信可以量：用 Vex 依赖的 ReactiveUI 28.0.0 写个六行验证。

```csharp
var t = new Thing(); // class Thing : ReactiveObject { public bool Flag; }
var r1 = t.RaiseAndSetIfChanged(ref t.Flag, true);  // false → true
var r2 = t.RaiseAndSetIfChanged(ref t.Flag, false); // true → false
var r3 = t.RaiseAndSetIfChanged(ref t.Flag, false); // false → false
Console.WriteLine($"{r1} {r2} {r3}"); // True False False
```

![数字卡](vex-raiseandsetifchanged-return-trap-i03.png)

三行结果：false→true 返回 True、通知一次；true→true 返回 True、通知零次；false→false 返回 False、通知零次。通知机制是好的——变了才发；问题只在返回值不管变没变，一律递回新值。包内 XML 注释早写了：它 "fully implements a Setter"。

**修复：相等判断先行。** 一行修法：显式相等判断打头，联动通知移出 if、无条件执行。

```csharp
public bool IsImageDiff
{
    get => _isImageDiff;
    set
    {
        if (_isImageDiff == value) return;
        this.RaiseAndSetIfChanged(ref _isImageDiff, value);
        this.RaisePropertyChanged(nameof(ShowWorkdirImageDiff));
        this.RaisePropertyChanged(nameof(ShowCommitImageDiff));
    }
}
```

第一道相等判断挡同值赋值，第二道在 `RaiseAndSetIfChanged` 内部照旧干活。true→false 从此也发通知，面板正常隐藏。

![第 4 拍](vex-raiseandsetifchanged-return-trap-i04.png)

**收编：残留即红。** 复现不靠手点：Vex 自带的运行时验证框架命令行拉起真窗口、程序化切换选中项。image-switch 场景如今是回归门禁——选 png 等解码、切 xlsx 留 300 毫秒串位窗口，再断言状态位已清、「旧版本」「新版本」卡片 `IsEffectivelyVisible` 为假。

```csharp
SelectGitChange(git, p => p.Contains("季度数据"), "xlsx");
Thread.Sleep(300); // 给过期的解码回调留串位窗口
Dispatcher.UIThread.RunJobs();
if (git.IsImageDiff || git.ShowWorkdirImageDiff)
{
    throw new InvalidOperationException("切换文件后图片对比态未清除。");
}
// …视觉树断言后…
Console.WriteLine("GIT-IMAGE-SWITCH PASS");
```

![核查卡](vex-raiseandsetifchanged-return-trap-i05.png)

残留即红：谁再把返回值当标志位用，门禁里立刻见红。

![第 6 拍](vex-raiseandsetifchanged-return-trap-i06.png)

**写在最后。** 三条能搬走的：

一、返回值语义要看文档。`RaiseAndSetIfChanged` 返回新值，不是变化标志——当标志位用，false 分支必死。

二、VM 全对、界面卡死，先查通知。联动通知没人发，绑定链路就地断裂。

三、bug 不白犯。复现脚本收编成门禁，一个 bug 换一条回归红线。

修复已随 v2.4.0.0 发布，落在开源的 Vex 里（Git 面板图片对比的显隐链路）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [ReactiveUI 官网](https://reactiveui.net)：返回值语义以包内 XML 注释为准（"fully implements a Setter"）
- [reactiveui/ReactiveUI](https://github.com/reactiveui/ReactiveUI)：`IReactiveObjectExtensions` 所在仓库，返回新值经 28.0.0 实测确认
- [Vex](https://github.com/dotnet9/Vex)：`IsImageDiff` 修复与 `image-switch` 门禁所在的仓库
