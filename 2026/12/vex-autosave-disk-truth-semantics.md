---
title: "25/37 · 自动保存不是加个定时器"
slug: vex-autosave-disk-truth-semantics
description: "7 张插画讲清自动保存的真正难点：开，是磁盘唯一真值，编辑静默落盘、外部修改静默载入；关，是比较与拒绝覆盖。外加一个弹窗漏出来的语义冲突。"
date: 2026-12-12 13:30:00
lastmod: 2026-12-12 13:30:00
cover: 2026/12/vex-autosave-disk-truth-semantics-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - C#
  - 自动保存
  - FileSystemWatcher
  - 桌面应用
draft: false
---

![封面](vex-autosave-disk-truth-semantics-cover.svg)

我们有个 Markdown 编辑器，偏好里有一个「自动保存」开关，默认关着。用户把它打开，改完一篇就点下一篇，屏幕上却弹出「是否保存更改？」。

![第 1 拍](vex-autosave-disk-truth-semantics-i01.png)

自动保存明明开着，为什么还问？因为这个弹窗问的不是编辑，而是「切换」这个动作。要讲清它，得先给「保存」换一种语义。

**基础：脏标记有两种读法。** 动作语义里，「保存」是用户的一个决定：有未保存的修改，切换前就得问——存、丢，还是取消。

![第 2 拍](vex-autosave-disk-truth-semantics-i02.png)

状态语义里，脏只表示「这笔修改还没落盘」，落盘是程序的事，不用问。自动保存这个开关，切的就是两种语义。

2026 年 10 月 27 日，这条需求在 Vex 和同作者的 Vox 里各走了「原型 + 实现」两步，四个提交前后相隔不到半小时。设计文档的行为表里记着拍板原话：自动保存开的语义就是「磁盘为准」，不进对比对话框。

![数字卡](vex-autosave-disk-truth-semantics-i03.png)

开的一边有三件事，头一件是静默落盘：停止输入 2 秒后写回已命名的文件，间隔夹在 2 到 60 秒。但「磁盘是真值」不等于闭眼覆盖，写之前先比对基线：

```csharp
string onDisk;
await using (var stream = new FileStream(path, FileMode.Open, FileAccess.Read, FileShare.None, 4096, useAsync: true))
using (var reader = new StreamReader(stream, document.Encoding, detectEncodingFromByteOrderMarks: true))
    onDisk = await reader.ReadToEndAsync();
if (onDisk != lastSavedMarkdown) return false;
await WriteAtomicallyAsync(path, document.Markdown, document.Encoding);
return true;
```

校验和替换之间还留着一道极小的竞窗——代码注释里自己写着，交给文件监视流程兜底。

![核查卡](vex-autosave-disk-truth-semantics-i04.png)

磁盘还是上次保存的样子才写——临时文件写完再替换目标；变了就返回 `false`。第二件事随之接手：外部修改静默载入，还没落盘的键入被丢弃，但进了撤销栈，Ctrl+Z 能找回。

第三件事是一条 toast 告知，有键入被丢弃时文案里明说「可用撤销找回」。自动保存关着时，契约整个反过来：编辑器里的内容是用户没提交的成果，谁来动都得先问。

![第 3 拍](vex-autosave-disk-truth-semantics-i05.png)

关：保留比较，拒绝覆盖。磁盘被改了，编辑器内容不动，只给提醒；点开对比，在「保留当前版本」「另存当前副本」「载入外部版本」里选。分叉只有一处：

```csharp
// …磁盘内容与上次保存一致：清掉待处理的外部版本
else if (_settingsStore.Current.AutoSave == true)
{
    // 自动保存开启时磁盘为唯一真值：外部修改静默自动载入（2026-10-27 拍板），
    // 未落盘键入随载入丢弃，载入前内容经统一内容通道进撤销栈可找回。
    if (Protection.External is not null) ++_externalCandidateRevision;
    ApplyExternalVersionSilently(incoming);
}
else if (Protection.External is not { } previous
         || !Core.Services.MarkdownTextComparer.EqualsNormalizedLineEndings(previous.Markdown, incoming.Markdown))
{
    ++_externalCandidateRevision;
    Protection.External = incoming;
}
```

此时按 Ctrl+S 也不会写——有外部版本待处理，保存操作直接转去开对比。

![核查卡](vex-autosave-disk-truth-semantics-i06.png)

顺带一个通用细节：`FileSystemWatcher` 官方明说一次操作可能触发多个事件。所以读之前、读之后各取一次文件戳，两次一致才认，最多读三遍。

现在回到开头的弹窗。切换文件走的「未保存确认」是按动作语义写的：脏了就问；而防抖窗口默认 2 秒，改完立刻切走，修改还没落盘，正好是「脏」。消法不是改定时器，是让漏斗认语义：开着自动保存、且有文件路径，就先静默保存再切换。

![第 4 拍](vex-autosave-disk-truth-semantics-i07.png)

```csharp
if (_settingsStore?.Current.AutoSave == true
    && DocumentInfo.IsModified
    && DocumentInfo.CurrentFilePath is not null)
{
    return SaveSilentlyThenContinueAsync(continuation);
}
```

静默保存失败——磁盘满、文件被占——回落到三按钮确认，把决策还给用户；没有文件路径的新文档也照旧弹确认。这处修在 2026 年 12 月 1 日，更新日志登记在 V2.2.2.3。

交个底：静默载入有三条断言钉着——静默载入且不出提醒条、被丢的键入撤销可找回、再撤销一次回到载入前。静默切换这一处，提交里没有配套用例。

**写在最后。** 三条能搬走的：

一、自动保存是语义开关，不是定时器。开了，保存就从「问用户」变成「切换前保证落盘」；凡是按脏标记弹窗的旧路径，都要重新过一遍。

二、磁盘是真值，不等于闭眼覆盖。写之前比对基线，变了就停手，让「载入磁盘版本」接手——两个方向都朝磁盘收敛。

三、丢弃要留后路。静默载入前把当前内容送进撤销栈，toast 里明说可用撤销找回。

你的自动保存遇上外部修改时怎么处理？评论区聊聊。

这套语义在开源的 Vex 里落地（偏好里的「自动保存」）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)。同主线前情：[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [FileSystemWatcher.Changed 事件（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/api/system.io.filesystemwatcher.changed)：官方明说一次文件操作可能触发多个事件——读前读后取文件戳的由来
- [FileShare 枚举（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/api/system.io.fileshare)：`None` 拒绝任何打开请求——独占读校验的含义
- [File.Move（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/api/system.io.file.move)：`overwrite: true` 直接替换目标——临时文件加替换的原子写
- [Vex](https://github.com/dotnet9/Vex)：文中实现所在的仓库
