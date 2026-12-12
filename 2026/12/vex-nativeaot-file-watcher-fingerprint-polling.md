---
title: "14/37 · AOT 之后，FileSystemWatcher 罢工了"
slug: vex-nativeaot-file-watcher-fingerprint-polling
description: "NativeAOT 发布后，程序会在用户保存文件的瞬间随机消失——fail-fast、无托管栈、无法复现。11 张插画讲完这个坑：怎么定位、怎么查证、怎么止损，以及实测数字。"
date: 2026-12-07 05:45:00
lastmod: 2026-12-08 06:10:00
cover: 2026/12/vex-nativeaot-file-watcher-fingerprint-polling-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - NativeAOT
tags:
  - NativeAOT
  - C#
  - FileSystemWatcher
draft: false
---

我们有一个 .NET 桌面应用，NativeAOT 发布：启动即满速、单文件、内存减半。

![第 1 拍](vex-nativeaot-file-watcher-fingerprint-polling-aot01.png)

用户保存文件的瞬间，程序随机、整个地消失。退出码 0xC0000409：fail-fast，运行时直接终止自己，转储里没有托管栈。同一份代码，JIT 调试发布从未崩过。

主角不难猜：崩溃点在 `FileSystemWatcher` 的事件分派线程上——文件树靠它感知变化。但「在它的地盘上崩」不等于「它的锅」，得先拿证据。

![第 2 拍](vex-nativeaot-file-watcher-fingerprint-polling-aot02.png)

证据是拿到的：给所有事件处理器包一层守卫，崩溃时把异常打进崩溃目录。守卫全程零命中——但事后复盘，当时守卫覆盖得并不完整（文件树监视器的处理器包了，单文件监视的两个处理器一直裸奔），所以「我们的代码无辜」并没有被证明。能确定的只有一条：崩点在我们看不见的位置，无栈，无法继续深挖。

![第 3 拍](vex-nativeaot-file-watcher-fingerprint-polling-aot03.png)

嫌疑人锁定了，接下来查案底。

![核查卡](vex-nativeaot-file-watcher-fingerprint-polling-aot03b.png)

查证结果要说清楚：**不是**「FileSystemWatcher 在 NativeAOT 下不能用」——官方限制清单没有这条，dotnet/runtime 也没有同类报告；唯一一例「AOT 下不触发」（#95811）最后证明与应用自身的生命周期有关。倒是有三条有出处的旧账要背：官方文档明说**一次保存可能触发多次 Changed**（NTFS 把数据和元数据分开提交）；线程池回调里**未捕获的异常会终止整个进程**（#41737）——这是设计行为不是 FSW 的错，应用自己的处理器必须自兜底，dotnet watch 团队都栽在这上面（#56578）；缓冲区溢出后 FSW 会**静默停止抛事件**，这是官方确认的 SDK bug（#81226）。JIT 下出了事你能看到栈，AOT 下栈没了，就成了一张白纸。

所以局面是：一个随机出现、直接杀进程、无栈无法定位的崩溃，卡在我们不可控的分派层里。修不了的东西不修，绕。

![第 4 拍](vex-nativeaot-file-watcher-fingerprint-polling-aot04.png)

AOT 下改用**指纹轮询**：每 10 秒枚举一次工作区，算一个轻量指纹——文件数 + 最新修改时间。指纹不变，直接返回；变了，才触发一次全量缓存失效加重新枚举。

```csharp
private string? ComputeFingerprint()
{
    var latestWrite = 0L;
    var count = 0L;
    foreach (var path in EnumerateFiles(_rootPath))   // 跳过点目录与链接
    {
        count++;
        var write = File.GetLastWriteTimeUtc(path).Ticks;
        if (write > latestWrite) latestWrite = write;
    }
    return $"{count}:{latestWrite}";
}
```

![第 5 拍](vex-nativeaot-file-watcher-fingerprint-polling-aot05.png)

代价实测：

![数字](vex-nativeaot-file-watcher-fingerprint-polling-aot06.png)

反思一下「事件 vs 查询」这道选择题：

![天平](vex-nativeaot-file-watcher-fingerprint-polling-aot07.png)

需要每一条变化的**明细**（增删改名），用事件；只需要「重新加载」这种粗粒度反应，查询是更稳的选择。顺带一个反直觉的细节：事件路径其实也不「实时」——`FileSystemWatcher` 的高频事件本来就要自己合并去抖（我们用 500 毫秒批次），轮询只是把「500 毫秒」换成了「10 秒」。

![第 8 拍](vex-nativeaot-file-watcher-fingerprint-polling-aot08.png)

**写在最后。** 三条能搬走的：崩溃无栈时，先包一层守卫拿现场，再谈修复——只是守卫要在崩溃发生前就覆盖全部事件处理器，事后补的守卫没有排除能力（我们的守卫没抓到罪证，也不敢说排除了自己）；`RuntimeFeature.IsDynamicCodeSupported` 是 AOT 分叉的标准开关；事件回调的未捕获异常是进程级事故（#41737），守卫包裹要成为默认。AOT 不是地雷阵——只是有些捷径，要换成大路。

这个方案已在开源的 Vex 里落地（文件树周期刷新兜底）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [NativeAOT 文档](https://learn.microsoft.com/dotnet/core/deploying/native-aot/)：限制与兼容性说明
- [dotnet/runtime #41737](https://github.com/dotnet/runtime/issues/41737)：FileSystemWatcher 事件处理器未捕获异常会终止进程
- [dotnet/runtime #95811](https://github.com/dotnet/runtime/issues/95811)：「AOT 下不触发」的报告与官方复现结论
- [dotnet/runtime #92687](https://github.com/dotnet/runtime/issues/92687)：NativeAOT 崩溃诊断能力弱（无 dump）
- [FileSystemWatcher.Changed 事件（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/api/system.io.filesystemwatcher.changed)：官方明说单次操作可能触发多次
- [dotnet/runtime #81226](https://github.com/dotnet/runtime/issues/81226)：溢出异常后静默停止抛事件（官方确认）
- [dotnet/sdk #56578](https://github.com/dotnet/sdk/issues/56578)：FSW 线程池回调异常终止 dotnet watch 的实锤案例
- [PollingFileChangeToken](https://learn.microsoft.com/dotnet/api/microsoft.extensions.fileproviders.physical.pollingfilechangetoken)：微软自家的轮询兜底
- [Vex](https://github.com/dotnet9/Vex)：文中方案落地的仓库
