---
title: "18/37 · Git 里的 Word 对比：docx 是个 zip"
slug: vex-git-word-docx-compare
description: "10 张插画讲清：docx 是个什么包、XLinq 怎么按本地名绕开命名空间、git textconv 怎么外接转换，以及「textconv → 内置提取 → 占位」三级回落怎么设计。"
date: 2026-12-12 10:00:00
lastmod: 2026-12-12 10:00:00
cover: 2026/12/vex-git-word-docx-compare-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - Git
  - C#
  - docx
  - XLinq
  - textconv
draft: false
---

![封面](vex-git-word-docx-compare-cover.svg)

我们有个 .NET 桌面应用 Vex，自带 Git 面板，修改列表里的文件点开就能看差异。Markdown 看得，代码看得。直到有人提交了一份 Word。

![第 1 拍](vex-git-word-docx-compare-i01.png)

只改了一句话，差异区却是一屏谁也不认识的字符。git 只管字节：它不知道 docx 里哪段是标题、哪段是正文，更没有「行」的概念，没法逐行比。

更早的实现还埋了个反方向的毛病：二进制黑名单里只有图片、PDF、压缩包、可执行文件，docx 不在其中，于是被当成文本逐行读了出来。

![第 2 拍](vex-git-word-docx-compare-i02.png)

先把 docx 的真身说透。扩展名改成 .zip，压缩软件直接能开——它就是一个 zip 包。正文躺在 `word/document.xml` 里，是一份 XML；样式、页眉页脚、图片各有各的部件。

[微软文档](https://learn.microsoft.com/en-us/office/open-xml/word/structure-of-a-wordprocessingml-document)里的最小结构很干净：`document` → `body` → `p` → `r` → `t`。文档套正文，正文套段落，段落套文本块，文本块里才是文字。

![第 3 拍](vex-git-word-docx-compare-i03.png)

但「是 zip」不等于「只是 zip」。docx 遵循 [OPC，开放打包约定](https://en.wikipedia.org/wiki/Open_Packaging_Conventions)：`[Content_Types].xml` 给每个部件登记类型，`.rels` 文件存部件之间的关系，办公软件一般从 `_rels/.rels` 找入口。

**坑一：解析器读得欢，办公软件却弹警告。** 我们做演示仓库时踩过：包里只放了正文一个部件，提取器照样出字，办公软件却弹了警告。合法的包得带上类型清单和关系链。

![第 4 拍](vex-git-word-docx-compare-i04.png)

知道字在哪，取出来就不难。`DocumentTextExtractor.cs` 里只认一条链：段落 `p` 里找文字 `t`，拼起来，一个段落一行；表格里的段落也按文档顺序走。

```csharp
var lines = new List<string>();
foreach (var paragraph in document.Descendants().Where(e => e.Name.LocalName == "p"))
{
    var text = string.Concat(paragraph.Descendants().Where(e => e.Name.LocalName == "t").Select(t => t.Value));
    if (string.IsNullOrWhiteSpace(text))
    {
        if (lines.Count > 0 && lines[^1].Length > 0) lines.Add(string.Empty);
        continue;
    }
    var style = paragraph.Descendants().FirstOrDefault(e => e.Name.LocalName == "pStyle")
        ?.Attributes().FirstOrDefault(a => a.Name.LocalName == "val")?.Value;
    lines.Add(HeadingPrefix(style) + text.Trim());
}
return Normalize(lines);
```

空段落压成一个空行，`Heading1` 到 `Heading6` 映射成 Markdown 的 `#`。同一个文件提取多少次，结果都一样——输出确定，diff 才稳。

![第 5 拍](vex-git-word-docx-compare-i05.png)

留心查询里的 `Name.LocalName`。[XML 的名字](https://learn.microsoft.com/en-us/dotnet/api/system.xml.linq.xname)由两部分组成：命名空间加本地名，`w:p` 里的 `w` 只是前缀，不是身份。本地名是宽匹配，想把命名空间也钉住，就用 `XName.Get("p", ns)`。

前缀是文档作者随手定的，换个工具导出可能就不叫 `w`。按本地名找节点，前缀怎么换都认得；写死 `w:`，换一个就扑空。我们早先那份 Word 导入功能是正则写的，短板不止这一处：

![核查卡](vex-git-word-docx-compare-i06.png)

**坑二：用正则解 XML，实体原样带出。** 那份实现用正则取标签，`&amp;` 没人解码，用户看到的就是 `&amp;`。换成 XLinq，解析器替你解码，测试把这条钉死了：

```csharp
Assert.Equal("# 标题一\nHello & <tag>\n\n### 小节\n", text);
```

正则还怕属性写法：它假定 `w:pStyle` 后面紧跟 `w:val="…"`，引号和顺序差一点就失配。XML 的语法自由度，正则追不上。

![第 7 拍](vex-git-word-docx-compare-i07.png)

内置提取是一条腿，解包用的是 .NET 自带的 ZipArchive，读 XML 用 XLinq，用户什么都不用装。xlsx 顺着关系链找到每张表、查共享串表取字，pptx 的幻灯片按序号排序，都是同一个入口。

另一条腿是 git 自家的 textconv：给一类文件指定一个「转成文本」的外部命令，做差异前先过这道手。[Pro Git](https://git-scm.com/book/en/v2/Customizing-Git-Git-Attributes)的 Word 例子只有两行：

```
*.docx diff=word
git config diff.word.textconv docx2txt
```

![第 8 拍](vex-git-word-docx-compare-i08.png)

`.gitattributes` 管映射，哪类文件用哪个 driver；config 管命令，driver 跑什么程序。[git 文档](https://git-scm.com/docs/gitattributes)写明了契约：程序吃一个参数，把文本吐到标准输出。

转换是单向的，所以只有 `git diff` 和 `git log` 一族会做，`format-patch` 永远不做——结果不能拿去 apply。装好 docx2txt，不装 Vex，这两行也能让 `git diff` 读出 Word 的改动。

![第 9 拍](vex-git-word-docx-compare-i09.png)

Vex 照契约把机制搬了进来，`TextConvResolver.cs` 做三件事：读仓库根的 `.gitattributes`，用 `git config --get diff.<driver>.textconv` 取命令，把内容落成临时文件再执行。

外部命令优先，没配或跑失败才走内置提取，再失败落占位行。单侧内容先缓冲一份，一个流读两遍；`.gitattributes` 只认 `*.扩展名` 和精确路径，复杂通配符回落内置。这些行为都有测试钉着。

![数字卡](vex-git-word-docx-compare-i10.png)

标了 `-diff` 的文件不进这条管线，git 的口径就是「不比」；有个小瑕疵，这时面板显示的仍是「文档解析失败」那行。文本没变、只是包字节变了的提交，也不许冒出加减号。

**坑三：回落占位，不等于吞掉原因。** 不到两天就吃了亏：换一台机器，docx 历史对比报「文档解析失败」，远程无从查起——最初的 catch 把异常吞得一干二净。修法是全仓 136 处 catch 补上诊断日志，提取器这一处现在长这样：

```csharp
catch (Exception ex)
{
    CodeWF.Toolkit.Logging.Logger.Warn($"[DocumentTextExtractor] {ex}", ex);
    // 损坏包/加密文档/缺部件：不阻断面板，回落占位。
    return null;
}
```

**写在最后。** 三条能搬走的：

一、二进制文档想 diff，先转成文本。docx 是 zip 包里的 XML，段落 `p` 里取文字 `t`；输出要确定，diff 才稳。

二、XML 交给解析器。按 `Name.LocalName` 取节点，前缀怎么换都不怕；用正则解，实体会原样带出。

三、外部优先、内置兜底、占位收尾。回落的时候别吞异常：占位行给用户看，原因写进日志。

这个方案在开源的 Vex 里落地（Git 面板的修改列表与历史对比），已随 v2.4.0.0 发布；补日志的修法还在主干上，没进发布版本。图片对比另走四种预览，这篇不展开。

Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [gitattributes 文档](https://git-scm.com/docs/gitattributes)：textconv 的契约（单个参数、输出到 stdout）、`-diff` 的「不比」语义、只有 diff 与 log 一族做转换
- [Pro Git · Git Attributes](https://git-scm.com/book/en/v2/Customizing-Git-Git-Attributes)：`*.docx diff=word` 加 `docx2txt` 的两行配方
- [WordprocessingML 文档结构（Microsoft Learn）](https://learn.microsoft.com/en-us/office/open-xml/word/structure-of-a-wordprocessingml-document)：`document` → `body` → `p` → `r` → `t` 的最小结构，改后缀即可看 zip 包
- [Open Packaging Conventions（Wikipedia）](https://en.wikipedia.org/wiki/Open_Packaging_Conventions)：包与部件、`[Content_Types].xml` 和 `_rels`/`.rels` 三个保留名
- [XName 类（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/api/system.xml.linq.xname)：XML 名字由命名空间和本地名组成
- [Vex](https://github.com/dotnet9/Vex)：文中提取器、TextConvResolver 与三级回落的仓库
