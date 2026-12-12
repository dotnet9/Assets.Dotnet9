---
title: "35/37 · 资源管理器右键：用我的应用打开"
slug: vex-explorer-context-menu-open-with-vex
description: "右键 .md 出「用 Vex 打开」候选，右键文件夹空白处整个目录进工作区。安装器三条 HKCU 注册项讲键位分工，应用侧从 %V 参数到命名管道转发讲一条链，外加两个真坑：%V 不是 %1，转发端别把目录丢掉。"
date: 2026-12-12 18:30:00
lastmod: 2026-12-12 18:30:00
cover: 2026/12/vex-explorer-context-menu-open-with-vex-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - C#
  - Windows
  - 注册表
  - 安装器
  - 桌面应用
draft: false
---

![封面](vex-explorer-context-menu-open-with-vex-cover.svg)

一个 Markdown 编辑器装好之后，资源管理器里完全看不出它的存在：右键一个 .md，候选列表里没有它；右键文件夹空白处，更没有「整个目录交给它」的入口。桌面应用的可发现性，得自己补课。

![第 1 拍](vex-explorer-context-menu-open-with-vex-i01.png)

Vex 补了两个入口：.md 文件右键多出「用 Vex 打开」候选；文件夹空白处右键「使用Vex打开」，整个目录直接进工作区。这套注册随 Vex v2.2.2.2 发布，走的是 Windows 的静态 verb 老路子。

**键位分工先讲清楚。** 文件类候选挂在 SystemFileAssociations 下——官方文档给它的定位是：即使用户改了默认程序，这里注册的二级动词始终稳定可用。

空白处则挂 Directory\Background\shell，shell 预定义对象表里它叫「文件文件夹背景」，只收快捷菜单类扩展。

![第 2 拍](vex-explorer-context-menu-open-with-vex-i02.png)

安装器侧的细节全写在键值里：菜单文案用 Inno 的 {cm:} 走双语言；Icon 直接指向 exe，菜单项自带图标；每条带 uninsdeletekey，卸载时自动清干净。

整套写进 HKCU\Software\Classes——安装器声明 PrivilegesRequired=lowest 按用户安装，全程不需要管理员。

```
; scripts/Vex.iss——空白处右键三条，受 explorermenu 任务门控
Root: HKCU; Subkey: "Software\Classes\Directory\Background\shell\OpenWithVex"; ValueType: string; ValueName: ""; ValueData: "{cm:OpenFolderWithVex}"; Flags: uninsdeletekey; Tasks: explorermenu
Root: HKCU; Subkey: "Software\Classes\Directory\Background\shell\OpenWithVex"; ValueType: string; ValueName: "Icon"; ValueData: """{app}\Vex.exe"",0"; Tasks: explorermenu
Root: HKCU; Subkey: "Software\Classes\Directory\Background\shell\OpenWithVex\command"; ValueType: string; ValueName: ""; ValueData: """{app}\Vex.exe"" ""%V"""; Tasks: explorermenu
```

**坑一：空白处命令必须用 %V，不是 %1。** %1 的语义是「系统替你填上所点的那个对象」，可空白处右键时没有任何选中对象，%1 无处可填。Background 键下的命令要拿当前文件夹，得用 %V——系统把它替换成你现在所在的那一层。

![第 3 拍](vex-explorer-context-menu-open-with-vex-i03.png)

参数送进门，应用侧一条链接住。Program.cs 的 Main 里先过 SingleInstance.TryAcquire：第一个进程成为主实例并开始监听管道；之后的进程只是信使，转发完就退出——这套单实例互斥加转发从 v1.9.0 就在。

```csharp
using var client = new NamedPipeClientStream(".", PipeName, PipeDirection.Out);
client.Connect(timeout: 400);
using var writer = new StreamWriter(client, Encoding.UTF8) { AutoFlush = true };
writer.WriteLine(string.Join('\n', args));
return true;
```

信使把命令行参数一行一个写进命名管道（400 毫秒连不上说明自己该当主实例），然后退出。主实例的监听循环拆包，经事件总线投递到 UI 线程——管道线程不得直接触碰 Avalonia 对象。

![第 4 拍](vex-explorer-context-menu-open-with-vex-i04.png)

解析端按 File/Directory 分流：文件夹走 OpenFolderPathAsync 打开整个工作区，文件走 LoadDocumentPathAsync 读单篇。首发启动这条路径本来就支持目录，一直没动过。

**坑二：转发端把目录丢了。** 灵异现象是——装完第一次右键空白处，工作区好好打开；等 Vex 已经开着，再右键就毫无反应。表象像解析端坏了，根因却在转发端：管道那头有一行 Where(File.Exists)，目录被静默滤掉。

```csharp
// 修复前：目录在转发阶段就被丢掉
.Where(File.Exists).ToArray();
// 修复后（提交 9e283259）：
.Where(path => File.Exists(path) || Directory.Exists(path)).ToArray();
```

![对照卡](vex-explorer-context-menu-open-with-vex-i05.png)

修复就一行。这个坑阴险在两端「各自都对」：解析端早就支持目录；转发端过滤不存在的路径，对单文件场景完全正确——只有目录场景全灭，还不留任何日志。判断「支持不支持」时，链路上每个环节都得一起看。

注册表条目本身也进了契约测试。断言 Vex.iss 的 Root: 注册表行数恰为 14、每条都受任务门控、不得触碰 UserChoice。右键菜单加 3 条后行数从 11 变 14，发布流水线在 v2.2.2.2 首跑就被旧断言拦下——契约随即跟上，语义不变。

![核查卡](vex-explorer-context-menu-open-with-vex-i06.png)

契约钉死的是两条原则：所有注册项必须受安装任务开关控制，用户装的时候可以不勾；右键菜单只加「候选」，用户的默认打开选择神圣不可侵犯——候选和默认之间隔着一条红线。

**写在最后。** 三条能搬走的：一、右键注册做「候选」不做「默认」，文件类与空白处分挂 SystemFileAssociations 和 Directory\Background\shell，HKCU 加 uninsdeletekey，免管理员、卸载自动清理；二、占位符看场景，%1 靠选中对象活着，空白处没有对象，要用 %V；三、单实例应用加新参数类型时，转发端要跟解析端一起过一遍——Vex 的目录就是被一行 Where(File.Exists) 滤没的，而解析端从头到尾都支持。

这些能力在开源的 Vex 里落地。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)。

**参考**

- [Vex.iss](https://github.com/dotnet9/Vex/blob/main/scripts/Vex.iss)：explorermenu 任务、三条 HKCU 注册项与 "%V" 命令、{cm:} 双语言与 uninsdeletekey
- [SingleInstance.cs](https://github.com/dotnet9/Vex/blob/main/src/Vex/Core/Services/SingleInstance.cs)：命名管道转发、400 毫秒连接与目录放行修复
- [ShellExternalPathResolver.cs](https://github.com/dotnet9/Vex/blob/main/src/Vex/Modules/Shell/Services/ShellExternalPathResolver.cs)：启动参数 File/Folder 分流
- [windows_setup_contract_test.ps1](https://github.com/dotnet9/Vex/blob/main/scripts/tests/windows_setup_contract_test.ps1)：14 条注册表行、任务门控与 UserChoice 红线断言
- [Creating Shell Extension Handlers（Microsoft Learn）](https://learn.microsoft.com/en-us/windows/win32/shell/handlers)：Directory\Background 即「文件文件夹背景」右键的官方定义
- [Application Registration（Microsoft Learn）](https://learn.microsoft.com/en-us/windows/win32/shell/app-registration)：SystemFileAssociations 提供随默认程序变化仍稳定的二级动词
- [Vex](https://github.com/dotnet9/Vex)：文中链路落地的仓库
