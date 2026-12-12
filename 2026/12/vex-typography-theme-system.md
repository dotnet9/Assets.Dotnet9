---
title: "16/37 · 13 套排版：居中还是居左"
slug: vex-typography-theme-system
description: "13 套文章排版共用一条数据链：设计写成数据，数据算成资源，资源绑到控件。9 张插画讲清 ArticleTypography 的结构、资源怎么分发、标题对齐怎么随主题切换，以及两个我们亲手踩出来的坑。"
date: 2026-12-12 09:00:00
lastmod: 2026-12-12 09:00:00
cover: 2026/12/vex-typography-theme-system-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Avalonia
tags:
  - Avalonia
  - C#
  - 主题
  - 资源字典
  - Markdown
draft: false
---

![封面](vex-typography-theme-system-cover.svg)

我们有一个 .NET 桌面应用，外观菜单里摆着 13 套文章排版：鼠尾草、简约、书卷、刊物……点一套，正文的字号、行高、边框、颜色一起换。

![第 1 拍](vex-typography-theme-system-i01.png)

13 套里标题居中的只有两套：鼠尾草的 H1、H2，刊物的 H1 到 H4，其余一律居左。这个决定不在哪个 `if` 里，在数据里。

**整条链路三步：设计写成数据，数据算成资源，资源绑到控件。** 先看数据，一套排版就是一条不可变的 `record`：

```csharp
// src/CodeWF.Avalonia.Markdown.Lite/Themes/ArticleTypography.cs
public sealed record ArticleHeadingStyle(double Size, int Weight, string Alignment, string Border, string Padding,
    double Tint, string Foreground, double Radius, string Font, double LineHeight, string Margin)
{
    // ……
}
```

![第 2 拍](vex-typography-theme-system-i02.png)

`ArticleHeadingStyle` 管一级标题，11 项：字号、字重、对齐、边框、内距、底色、前景、圆角、字体、行高、外边距。

外层 `ArticleTypography` 再挂正文字号、行距、明暗颜色、引用和导出 CSS，阅读、卡片、导出读同一条记录。它不是手抄的：原型里的 CSS 规则由脚本翻译成 C#。

![第 3 拍](vex-typography-theme-system-i03.png)

翻译很机械：每条 CSS 声明拆成键和值，`em` 按该级字号折成像素，`text-align` 只有 `center` 才写成 `Center`。原型门禁断言底表 6 套、定稿 13 套。

**数据算成资源。** 控件和数据之间隔着一本资源字典，`DynamicResource` 盯着它，值一变引用处自动更新（[Avalonia 文档](https://docs.avaloniaui.net/docs/app-development/resources)）。每套排版在运行时现算一本：

```csharp
// src/CodeWF.Avalonia.Markdown.Lite/Themes/ArticleTypography.cs
for (var i = 0; i < Headings.Length; i++)
{
    var h = Headings[i]; var prefix = "CodeWFMarkdownHeading" + (i + 1);
    // ……
    resources[prefix + "TextAlignment"] = Enum.Parse<TextAlignment>(h.Alignment);
    // ……
}
```

![数字卡](vex-typography-theme-system-i04.png)

一套排版 120 个键：顶层 64 个管布局，明暗两本颜色字典各 28 个。对齐占 6 个，和字号、边框同级。

**资源绑到控件。** 键名是前缀 `CodeWFMarkdownHeading` 加级别号，渲染器不认识「鼠尾草」，只认这个前缀。

![第 5 拍](vex-typography-theme-system-i05.png)

分发链是：主题 Key 进注册表，注册表存的是工厂，调用工厂得到字典，字典合并进阅读视图的资源。换主题就是换一本字典，渲染器一行不用动。

工厂按名字存，后注册的覆盖先注册的，这就给分层留了口子：

![第 6 拍](vex-typography-theme-system-i06.png)

最底层是 12 个手写的 XAML 字典，13 套数据目录随后覆盖同名的 12 个，补上鼠尾草。桌面端再注册一遍润色版，用户自定义排版用 `with` 从简约派生，也走这个入口。

回到标题对齐：阅读视图一直走绑定，缺口在即时编辑器，标题输入框始终左对齐。V2.2.0.0 补上了它，编辑器读的是数据：

```csharp
// src/CodeWF.Avalonia.Markdown/Editor/Controls/Wysiwyg/MarkdownBlockView.cs
private void ApplyHeadingAlignment()
{
    // ……
    if (CodeWF.Avalonia.Markdown.Themes.ArticleTypographyResolver.Find(_options.TypographyTheme)
        is not { } article || Model.HeadingLevel > article.Headings.Length) return;
    if (Enum.TryParse<TextAlignment>(article.Headings[Model.HeadingLevel - 1].Alignment, out var alignment))
    {
        _editor.TextAlignment = alignment;
        _richText.TextAlignment = alignment;
    }
}
```

![第 7 拍](vex-typography-theme-system-i07.png)

**坑一：补丁打在资源层，读数据的那条路绕过去了。** 桌面端润色版里有一条：简约、文档、鼠尾草三套的 H1、H2，对齐资源改回左对齐。

于是同一个鼠尾草，阅读视图读资源得到左对齐，编辑框读数据得到居中。这是按代码推演的结论，真机上我们没有逐像素核对。

![第 8 拍](vex-typography-theme-system-i08.png)

**坑二：从资源抄值，漏抄了一组键。** 复制到公众号时，导出样式要把资源里的颜色抄成 CSS，清单里没有逐级标题色，那一栏直接填了正文色。

带色主题复制出去，标题全部退化成正文灰，没有任何报错。11 月 29 日的修复是加一张逐级的 `HeadingColors`，缺键时退回强调色：

![第 9 拍](vex-typography-theme-system-i09.png)

那次提交新增 6 条回归，3 条钉标题色：橙心的二级标题必须是 `#844641`。这类 bug 很安静，只有断言抓得住。

**写在最后。** 三条能搬走的：

一、设计决定写成数据，代码从数据生成。居中还是居左是一列字段，加一套排版是加一行，渲染器不动。

二、数据算成资源，控件绑资源键。换主题就是换字典；注册表按名字覆盖，后注册的工厂赢。

三、列清楚谁读数据、谁读资源。补丁打在哪一层，决定它能不能传到每一个消费者。

这套排版系统在开源的 Vex 里落地。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [Avalonia 资源文档](https://docs.avaloniaui.net/docs/app-development/resources)：DynamicResource 随资源变化自动更新，对应「数据算成资源」那一步
- [Avalonia 资源字典文档](https://docs.avaloniaui.net/docs/app-development/resource-dictionary)：合并字典与 ThemeDictionaries，对应分发链
- [C# record 参考](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)：位置属性与 `with` 表达式，对应「一套排版一条 record」
