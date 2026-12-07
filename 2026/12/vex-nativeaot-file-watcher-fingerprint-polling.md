---
title: "AOT 之后，FileSystemWatcher 罢工了"
slug: vex-nativeaot-file-watcher-fingerprint-polling
description: "NativeAOT 发布后，程序会在用户保存文件的瞬间随机消失——fail-fast、无托管栈、无法复现。11 张手绘插画讲完这个坑：诊断、绕行、实测数字。"
date: 2026-12-07 09:00:00
lastmod: 2026-12-07 22:40:00
cover: 2026/12/vex-nativeaot-file-watcher-fingerprint-polling-cover.png
categories:
  - .NET
  - NativeAOT
tags:
  - NativeAOT
  - C#
  - FileSystemWatcher
draft: true
---

我们有一个 .NET 桌面应用，NativeAOT 发布：启动即满速、单文件、内存减半。

![第 1 拍](vex-nativeaot-file-watcher-fingerprint-polling-aot01.png)

主角：`FileSystemWatcher`，.NET 监听文件变化的标准姿势。

![第 2 拍](vex-nativeaot-file-watcher-fingerprint-polling-aot02.png)

然后，它开始随机崩溃。

![第 3 拍](vex-nativeaot-file-watcher-fingerprint-polling-aot03.png)

先联网核查：这是已知问题吗？

![核查卡](vex-nativeaot-file-watcher-fingerprint-polling-aot03b.png)

不是。那就不修，绕。

![第 4 拍](vex-nativeaot-file-watcher-fingerprint-polling-aot04.png)

AOT 下改用指纹轮询：每 10 秒看一眼整个工作区。

![第 5 拍](vex-nativeaot-file-watcher-fingerprint-polling-aot05.png)

代价实测：

![数字](vex-nativeaot-file-watcher-fingerprint-polling-aot06.png)

反思一下「事件 vs 查询」这道选择题：

![天平](vex-nativeaot-file-watcher-fingerprint-polling-aot07.png)

需要每一条变化的明细，用事件；只需要「重新加载」，查询是更稳的选择。

![第 8 拍](vex-nativeaot-file-watcher-fingerprint-polling-aot08.png)

---

**写在最后。** 方案已在开源的 Vex 里落地（文件树周期刷新兜底），这段 AOT 排查也是它 2.2.2.x 版本线的真实经历。三条能搬走的：崩溃无栈时先包守卫拿现场；`RuntimeFeature.IsDynamicCodeSupported` 是 AOT 分叉的标准开关；事件换查询时把状态指纹算便宜一点，轮询就能开得很密。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [NativeAOT 文档](https://learn.microsoft.com/dotnet/core/deploying/native-aot/)：限制与兼容性说明
- [FileSystemWatcher](https://learn.microsoft.com/dotnet/api/system.io.filesystemwatcher)：事件语义与内部缓冲
- [RuntimeFeature.IsDynamicCodeSupported](https://learn.microsoft.com/dotnet/api/system.runtime.compilerservices.runtimefeature.isdynamiccodesupported)：AOT 判定的标准开关
- [Vex](https://github.com/dotnet9/Vex)：文中方案落地的仓库
