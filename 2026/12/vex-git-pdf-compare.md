---
title: "19/37 · PDF 对比：看起来有字，未必抽得出"
slug: vex-git-pdf-compare
description: "10 张插画讲清：PDF 的字存在哪、文本层和扫描件差在哪、交叉引用表为什么逼解析器要可 Seek 的流，以及扩展名黑名单加 NUL 嗅探的两级二进制判定。"
date: 2026-12-12 10:30:00
lastmod: 2026-12-12 10:30:00
cover: 2026/12/vex-git-pdf-compare-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - Git
  - C#
  - PDF
  - PdfPig
  - textconv
draft: false
---

![封面](vex-git-pdf-compare-cover.svg)

我们有个 .NET 桌面应用 Vex，自带 Git 面板。修改列表里点开一份 PDF，差异区只有一行：「二进制文件，不展示文本对比」。

![数字卡](vex-git-pdf-compare-i01.png)

这行占位在代码里待了 23 天：PDF 从 11 月 16 日 Git 基座的第一笔提交起，就躺在二进制黑名单里，和图片、压缩包作伴，到 12 月 9 日才出来。

出来之后再点开一份改过字的 PDF，差异区是一行减号、一行加号。中间只发生了一件事：先把 PDF 里的字抽出来，再交给 diff。关键改动是两处：给 Git 库引了 PdfPig，加一段按页抽文本。

![第 2 拍](vex-git-pdf-compare-i02.png)

字存在哪？测试里的 `TestDocumentFactory.cs` 手写了一份最小 PDF，结构一目了然：五个对象、一张交叉引用表、一个尾部。

```csharp
var streamBody = Encoding.ASCII.GetBytes($"BT /F1 12 Tf 20 100 Td ({text}) Tj ET");
// …
var objects = new List<byte[]>
{
    Encoding.ASCII.GetBytes("<< /Type /Catalog /Pages 2 0 R >>"),
    Encoding.ASCII.GetBytes("<< /Type /Pages /Kids [3 0 R] /Count 1 >>"),
    Encoding.ASCII.GetBytes("<< /Type /Page /Parent 2 0 R /MediaBox [0 0 200 200] /Resources << /Font << /F1 5 0 R >> >> /Contents 4 0 R >>"),
    streamObject,
    Encoding.ASCII.GetBytes("<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica >>"),
};
// …
Write(Encoding.ASCII.GetBytes($"trailer\n<< /Size {objects.Count + 1} /Root 1 0 R >>\nstartxref\n{xrefOffset}\n%%EOF\n"));
```

文字在四号对象的内容流里：`BT` 开始一段文字，`/F1 12 Tf` 选字体和字号，`20 100 Td` 挪好落笔点，`(Hello PDF) Tj` 把字画上去。PDF 的字是带坐标画出来的，不是一行行存出来的。

![第 3 拍](vex-git-pdf-compare-i03.png)

所以「看起来有字」和「抽得出字」是两回事。字得在文本层里，是带坐标的文字对象；扫描件整页是一张图，图里没有字，扫得再清晰也抽不出来。

没有文本层的 PDF 抽出来是空串。两侧都空，管线交回占位，面板上写的是「文档解析失败，无法展示内容对比」。严格说这不是解析失败，是没字可抽；文件损坏、加密没给密码，也落在同一行。

![第 4 拍](vex-git-pdf-compare-i04.png)

再讲一个基础：PDF 的解析器为什么非要可 Seek 的流。答案在文件尾——它先读末尾的 `startxref`，跳到交叉引用表，再按表里的偏移跳到任意对象。表里一行一个对象，记的是字节偏移。

这是随机访问，不是从头读到尾。[PdfPig](https://github.com/UglyToad/PdfPig)的文档因此写着：传入的流 must support reading and seeking。流不可 Seek 时，它会先整个拷进一个 MemoryStream。

![核查卡](vex-git-pdf-compare-i05.png)

库自己会兜底，Vex 的 `DocumentTextExtractor.cs` 还是先判了一次 `CanSeek`，不可 Seek 就自己缓冲一份，再从头读：

```csharp
// ZipArchive/PdfPig 都要求可 Seek 流：不可 Seek 先缓冲（调用方多为 blob 流/文件流，体积可控）。
if (!content.CanSeek)
{
    var buffered = new MemoryStream();
    content.CopyTo(buffered);
    content.Dispose();
    content = buffered;
}
content.Seek(0, SeekOrigin.Begin);
```

其实 Git 管线里，两侧内容本来就会先整个拷进内存，到提取器手里已经是内存流。这段判断是给直接调用者留的兜底，有单测盯着。ZipArchive 读模式也是同样的脾气，.NET 自己会拷。

![第 6 拍](vex-git-pdf-compare-i06.png)

抽出来的字是什么顺序？`Page.Text` 只按内容流里的出现顺序把字符拼起来，不按版面重新断行。PdfPig 的 README 说得更直白：除非你知道自己在干什么，否则别直接用它。

对 diff 来说这恰好够用。我们要的不是好读，是稳定：同一个工具导出的两版，内容流顺序可比；换了工具导出，差异可能满屏加减号。想要阅读顺序，得上 PdfPig 的布局分析工具。

![第 7 拍](vex-git-pdf-compare-i07.png)

接进管线之后，PDF 走的是和 Word 一样的三级回落：textconv、内置提取、占位。管线怎么设计写在《Git 修改列表里的 Word 对比》里，这里只看 PDF 这一格：

```csharp
private static string? ExtractPdf(Stream content)
{
    var lines = new List<string>();
    using var document = UglyToad.PdfPig.PdfDocument.Open(content);
    foreach (var page in document.GetPages())
    {
        var text = page.Text;
        if (string.IsNullOrWhiteSpace(text)) continue;
        lines.Add(text.Replace("\r\n", "\n").Trim());
        lines.Add(string.Empty);
    }
    return lines.Count > 0 ? Normalize(lines) : string.Empty;
}
```

一页取一段文本，页与页之间空一行，没有文字的页跳过。页内不保证有换行，所以改一个字，可能整页算一行减、一行加。刚加进仓库、还没有旧版的 PDF，抽出的行全标成加号。

![第 8 拍](vex-git-pdf-compare-i08.png)

还有个容易误会的现象：大 PDF 在修改列表里没有加减号数字，点开却有完整差异。因为这是两条路径，各有各的尺子。列表那把尺在 `GitService.cs` 里，只有一行：

```csharp
if (new FileInfo(full).Length > 1024 * 1024) continue; // 大文件跳过行统计（-1 不显示计数）
```

列表这条路沿用 11 月 16 日「列表卡顿治理」定下的规则：超过 1 MB 不算行数，界面干脆不显示数字。点开对比那条路没有大小闸门，文件多大都整份解析，而且是选中时同步做的。

![第 9 拍](vex-git-pdf-compare-i09.png)

PDF 出了黑名单，还得防新的乱码。二进制判定于是分两级：先查扩展名黑名单，命中就按二进制（图片另有预览，这篇不展开）；没命中，再读文件开头找 NUL 字节。

```csharp
private static bool HasNulPrefix(Stream stream)
{
    Span<byte> buffer = stackalloc byte[8192];
    var read = stream.Read(buffer);
    return buffer[..read].IndexOf((byte)0) >= 0;
}
```

窗口是 8192 字节。git 的判法同款——[文件开头有 NUL 就算二进制](https://github.com/git/git/blob/master/xdiff-interface.c)，它源码里的常量是 8000 字节。`diff` 属性没设时 git 也先嗅探内容，它的文档也写明这个代价：UTF-16 编码的文本会被当成二进制。

![数字卡](vex-git-pdf-compare-i10.png)

PDF 相关的测试有 4 个用例：单页抽字、坏字节回 null、扩展名归类、改字后 diff 出加减号。坏字节那条喂的是带伪 PK 头的 8 个字节。用例不多，每条都对着一个口径。

我们拿一份真实 PDF 手测过一次：文件 24 MB，抽出 9610 个字符。这是一次手测，不是基准。

**写在最后。** 三条能搬走的：

一、二进制文件能不能 diff，看里面有没有可提取的文本。PDF 认的是文本层，扫描件没字，回落占位是诚实的结果。

二、靠交叉引用表随机访问的格式，解析器需要可 Seek 的流。调用方先判 `CanSeek`，不行就缓冲，别赌库的内部行为。

三、二进制判定分两级：黑名单管已知，NUL 嗅探管未知。列表统计和点开对比是两条路径，门槛各定各的。

这个功能在开源的 Vex 里落地，已随 v2.4.0.0 发布。PdfPig 不是新面孔：主程序 10 月做 PDF 导入时就在用它，这次只是给 Git 库多加一行引用，AOT 裁剪警告基线没抬高。

Vex 引的是 0.1.17 的 alpha 版，PdfPig 的 README 明说：1.0 之前，公开 API 可能说变就变。

Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [PdfPig（GitHub）](https://github.com/UglyToad/PdfPig)：`Page.Text` 是内容流顺序、别直接用的告诫；PDF 是呈现格式，文字可以按任意顺序画；1.0 之前 API 可能变
- [git 源码 xdiff-interface.c](https://github.com/git/git/blob/master/xdiff-interface.c)：`FIRST_FEW_BYTES` 定义为 8000，开头有 NUL 即判二进制
- [gitattributes 文档](https://git-scm.com/docs/gitattributes)：`diff` 属性未设时 git 先嗅探内容，UTF-16 文件被当作二进制
- [dotnet/runtime 的 ZipArchive.cs](https://github.com/dotnet/runtime/blob/main/src/libraries/System.IO.Compression/src/System/IO/Compression/ZipArchive.cs)：读模式遇到不可 Seek 的流，先拷进 MemoryStream
- [Stream.CanSeek（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/api/system.io.stream.canseek)：不支持 Seek 的流，调用 `Seek`、`Length`、`Position` 可能抛 NotSupportedException
- [Vex](https://github.com/dotnet9/Vex)：文中按页抽文本、1 MB 统计门槛与 NUL 嗅探所在的仓库
