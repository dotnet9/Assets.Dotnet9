---
title: "08/37 · 复制到公众号：内容沙盒适配"
slug: vex-wechat-one-click-copy
description: "微信公众号编辑器是个激进的内容沙盒：剥掉 class 与样式表只认内联 style、正文外链不可点、不执行 JS、不认 LaTeX。Vex 把「复制到微信公众号」做成一条适配管线——外链转文末引用、mermaid 与公式离屏渲染为 PNG 内联、代码令牌级语法着色、排版主题逐级标题色穿透，全部零新依赖。附 CF_HTML 剪贴板格式实现与一个在线排版工具的逆向笔记：它的合规徽章是写死的，真正的合规靠按目标平台约束渲染。"
date: 2026-11-29 21:01:00
lastmod: 2026-12-01 06:40:00
cover: 2026/11/vex-wechat-one-click-copy-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - Avalonia
  - Markdown
  - C#
  - 微信公众号
draft: false
---

前三篇都在编辑器和渲染层里打转：[回写端](https://codewf.com/2026/11/vex-editor-dirty-block-writeback)、[解析端](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[选择](https://codewf.com/2026/11/vex-cross-block-text-selection)。这一篇跨出去一步：文章写完了，怎么一键进公众号。

场景人人都熟——在本地编辑器里排好版的 Markdown，贴进公众号后台就散架：代码块变成无着色的等宽文本、流程图只剩源码、公式变成 LaTeX 天书、外链死掉、主题配色全部丢失。市面上的在线排版工具（mdnice 一类）就是为这个缝隙存在的：网页里贴一遍 Markdown、选个主题、再复制进公众号。Vex 的做法是把这个品类装进应用内——「复制到微信公众号」一键直达，文章不出本地。

这篇讲四件事：公众号这个**内容沙盒**到底拦什么（先逆向一个在线排版工具摸清规则）、CF_HTML 剪贴板格式怎么拼、四项适配（外链转引用、mermaid 与公式转图、代码着色、标题色穿透）各自怎么落地，以及过程中值得抄和不值得抄的判断。

## 先逆向：在线排版工具是怎么活的

动手前逆向了一个在线 Markdown 公众号排版工具的全部前端源码——纯静态站点、零依赖、零后端，整个品类的工作方式一眼见底。

**它的一切设计围着同一个事实转：公众号编辑器是激进的内容沙盒。** 剥掉 `<style>` 标签、剥掉 class、剥掉 id，只保留**内联 style**；正文外链不可点击（超链接被客户端剥成纯文本）；不执行任何 JavaScript，所以 mermaid 这类靠 JS 渲染的图永远出不来；不认 LaTeX/MathML，公式只剩源码。理解了这一点，它的每个功能都能读出动机。

几个有意思的发现：

**它的「微信排版规范校验通过」徽章是写死的。** 页面状态栏里那枚绿色徽章，静态躺在 HTML 里，没有任何校验代码。但它并不算撒谎——因为转换器从源头只生成合规输出：内联样式白名单（40 个 CSS 属性，拦 `expression/javascript/url()/@import`）、URL 白名单（只放行 http/mailto 与图片 base64）、外链默认转文末脚注。**与其"导出后检查"，不如"按目标平台的约束渲染"**——违规内容根本不会被生成。这是全站最值得抄的架构思想。

**主题是基因，不是整表。** 十套排版风格每套的定义只有一行：七个色值加几个布尔"基因"（胶囊标题/填充头/虚线边……），全部 30 多个样式槽从基因派生。用户微调（字号/行距/段距/首行缩进）作为 delta 在派生后注入。主题成本从"填 30 个字段"降到"定 7 色 + 2 布尔"。

**暗色模拟暴露了平台真相。** 「模拟微信暗色」就是对白底输出整体 `filter: invert(.88) hue-rotate(180deg)`——公众号客户端的暗色模式本来就是滤镜反色，不是内容暗色化。所以导出侧永远只做白底。

**不值得学的也清楚**：手写行级解析器（嵌套列表处理很浅）——Vex 有 Markdig 加块模型，适配器该从块模型出发；双 layer 编辑器（透明 textarea 叠高亮层）——Vex 的自绘文本段远超它；静态徽章——要做就做真检查。

## 剪贴板第一课：CF_HTML 不是 HTML

公众号适配的第一关不在转换，在剪贴板。Windows 的富文本复制放的格式叫 **CF_HTML（"HTML Format"）**——不是裸 HTML，是自带格式头的包装：

```
Version:1.0
StartHTML:0000000105
EndHTML:0000000231
StartFragment:0000000181
EndFragment:0000000221
<html>…<body><!--StartFragment-->…正文…<!--EndFragment--></body></html>
```

四个偏移量都是**从头算的 UTF-8 字节偏移**（不是字符偏移——中文内容下按字符数切必然错位），`StartFragment/EndFragment` 圈出粘贴目标实际取用的区间。Vex 的实现（`MarkdownHtmlClipboard`）同时往剪贴板放三个 HTML flavor 加纯文本兜底，微信、知乎、掘金、Chromium 各取所需：

```csharp
public static DataTransfer CreateHtmlDataTransfer(string html, string? text = null)
{
    var clipboardHtml = NormalizeHtmlForClipboard(html);
    var item = new DataTransferItem();
    item.SetText(text ?? /* 纯文本兜底 */);
    item.Set(HtmlMimeFormat, clipboardHtml);                       // text/html
    item.Set(MacHtmlFormat, clipboardHtml);                        // public.html（macOS）
    item.Set(WindowsHtmlFormat, BuildWindowsClipboardHtmlBytes(clipboardHtml)); // CF_HTML
    // ...
}
```

CF_HTML 头的构造全程用 `Encoding.UTF8.GetByteCount` 计偏移，fragment 标记缺失时自动补进 body。这段是库里的存量代码，本次没动——但它是整个功能的地基，值得单独立此存照。

## 适配清单：四类元素，四种动作

管线全景一张图：块模型出发，逐块产内联样式 HTML，最后装进 CF_HTML。四类公众号不友好的元素各有一套适配动作：

```mermaid
flowchart TD
    M["Markdown 块模型"] --> H["逐块渲染内联样式 HTML"]
    H --> L["外链 http/https"] --> L1["转锚点 [n] + 文末清单"]
    H --> T["mermaid 块"] --> T1["Mermaider 离屏渲染 → PNG 2x → data URI"]
    H --> F["公式 $$ 与 $"] --> F1["CSharpMath 离屏排版 → PNG 2x → data URI"]
    H --> C["围栏代码"] --> C1["令牌级着色 span（色板随背景亮度）"]
    H --> P["段落/标题/表格"] --> P1["排版主题逐级标题色穿透"]
    L1 & T1 & F1 & C1 & P1 --> K["CF_HTML + text/html + 纯文本 → 剪贴板"]
```

| 元素 | 公众号行为 | 适配动作 | 失败回退 |
|---|---|---|---|
| 正文外链 | 超链接被剥成死文字 | 锚点 `[n]` + 文末清单（URL 去重） | 无需回退 |
| mermaid 块 | 不执行 JS，只剩源码 | Mermaider 纯 .NET 渲染 SVG → Skia 光栅 PNG | 源码展示 |
| 数学公式 | 不认 LaTeX/MathML | CSharpMath 离屏排版 → PNG | 源码展示 |
| 围栏代码 | 保留文本、丢着色 | 令牌级 `<span style="color:…">` | 纯文本 |
| 标题色 | 保留内联色 | 逐级标题色穿透（修了一处映射缺失） | 强调色兜底 |

**外链转文末引用**的动因最直接：公众号正文里 `<a>` 被客户端剥成普通文字，链接信息整个丢失。转成「链接文字保持强调样式 + 上标 `[n]` + 文末清单」后，读者至少还能看到引用来源。同一 URL 复用首个序号，锚点与相对路径不受影响。

**mermaid 与公式转 PNG** 是本次的重头。mermaid 的标准渲染方式是执行 JS，公众号没戏；但 Vex 的阅读视图本来就在渲染 mermaid——用的是 Mermaider（纯 .NET 的 mermaid 解析渲染器，出 SVG）。复制管线把这个能力抽出来复用：SVG 字符串管线（渲染 → 象限图统一化 → CSS 变量内联）从视觉加载路径提取成共享方法，然后走 SkiaSharp 光栅化——全程无 UI、无 JS，任何线程可跑：

```csharp
public static MarkdownCopyImage? TryRenderMermaid(string source)
{
    // 公众号正文是白底：固定浅色主题（无 Application 时本就回落浅色字面量）。
    var options = MermaidBlockRenderer.GetRenderOptions(source, ThemeVariant.Light);
    var svg = MermaidBlockRenderer.PrepareMermaidSvg(source);
    return svg is null ? null : RasterizeSvg(svg);
}
```

公式同理：CSharpMath 排版器（Vex 为 Avalonia 12 适配过画布的那套）+ `MarkdownMathView` 离屏量测绘制，`RenderTargetBitmap` 2x 出图。两处转换共用一条铁律：**任何失败返回 null，调用方回落源码展示**——转图是增强，绝不能因为增强失败把复制弄挂。

产出的 PNG 以 `data:image/png;base64` 内联——这条路和本地图片内联完全一致，而**公众号后台粘贴时会自动把 base64 图片转存进素材库**，这正是整个在线排版工具品类赖以生存的行为，无需图床。

**代码着色**的约束同样是内联 style：令牌级 `<span style="color:…">`。单趟正则切五类令牌（注释/字符串/关键字/数字/方法调用），色板按代码块背景的感知亮度二选一（深底亮字/浅底深字），hash 注释系语言（python/shell 等）任意位置 `#` 开注释、通用语言仅行首 `#`（覆盖 C# 预处理指令，不误伤颜色字面量），diff 语言按 `+/-/@@` 整行着色。不为精确性服务——可读性优先，不认识的语言整段按正文色输出，绝不出错。

**标题色穿透**是四项里唯一一个"修 bug"性质的：上线真机一验，排版主题的带色标题（OrangeHeart 的赤陶色标题）贴进公众号全变成了正文灰。根因在导出样式的资源映射里——`HeadingColor` 被直接映射成了正文色，主题逐级下发的标题前景资源（`CodeWFMarkdownHeading{n}Foreground`）根本没被读取。修复后导出样式携带逐级 `HeadingColors`，渲染器按标题级别取色，缺失时强调色兜底。阅读视图、HTML 导出、剪贴板复制三条路径终于共用同一份主题观感。

## 分层：库做事，宿主定策略

整套适配的落点刻意分了两层。库（`CodeWF.Avalonia.Markdown`，上 NuGet 的）承担全部转换能力，但**不替宿主做决策**——外链要不要转引用、mermaid 要不要转图，都是渲染选项（默认全关）；公众号专用的判断（哪些元素该转）留在应用层。库对 Mermaider/CSharpMath 的复用全是程序集内既有引用，零新增依赖。

应用层的选项用 `Vex.Core` 自有记录透传：

```csharp
public sealed record WechatCopyOptions(
    bool LinkToFootnote = true,
    string? FootnoteSectionTitle = null,
    bool MermaidToImage = true,
    bool MathToImage = true);
```

一层小包装换来两条纪律：**接口不依赖 UI 库**（`Vex.Core` 被纯逻辑测试工程消费，拖进 Avalonia 库分层就破了——编译器当场拦过一次）；**公众号目标的缺省计划收口在一处**（`CopyHtmlAsync` 里 `target=wechat` 自动注入全转换选项，菜单入口与 MCP 工具同一口径，知乎/掘金直通复制不受影响）。

还有一条工作方式的教训值得记：这功能的第一版做了个独立的「公众号发布助手」入口——审计面板、三个复选框、确认弹窗，一应俱全。真机用了一次就明白了：**用户要的是"复制"，不是"复习一遍再复制"**。入口收敛成已有菜单的一项直通复制，弹窗、审计面板、四语言文案二十余键全部退役。多一个弹窗多一次决策，一键的意义就在一键。

## 落到 C#：几个能搬走的细节

### 转换器的"绝不出错"契约

`TryRenderMermaid` / `TryRenderMath` 的签名是 nullable 工厂：成功给图，失败给 null。catch 只接预期异常族（IO/参数/格式），配合调用方的回退分支，形成完整闭环——**增强路径的任何故障都不改变用户的底线体验**（最差也是和改造前一样：源码展示）。这种"失败即回退"的转换器写法，比"尽量不失败"的防御式编程可靠得多：回退路径是显式写出来的、有测试钉着的。

### 从视觉路径提取纯函数

mermaid 渲染原本长在控件里（后台线程出图 + 缓存 + 主题跟随），复制管线要的只是其中"源码 → SVG 字符串"这一段。提取成 `PrepareMermaidSvg(source, options)` 后，视觉加载与剪贴板光栅化共用同一条字符串管线（象限图统一化、CSS 变量内联、sankey 标签适配的顺序敏感逻辑只写一遍）。**同一转换写两遍，新路径一定会漏一遍**——这是[上一篇](https://codewf.com/2026/11/vex-cross-block-text-selection)坐标转换 41px 错位的同一教训，换个领域再次应验。

### headless 测试的线程亲和

转换器的单测撞上 Avalonia headless 的两个坑：`RenderTargetBitmap` 只在 headless UI 线程可用（工作线程上渲染平台未初始化），公式断言必须经夹具 `platform.Run` 派发；非集合测试类与 headless 会话并发初始化会竞态（表象是全量一百多个不相干测试集体失败，根因是一个新测试类在 worker 线程构造了 `Styles`）。凡构造 Avalonia 类型的测试类，进平台集合，别赌线程。

### 按目标平台约束渲染

把"合规"从验收环节挪进生成环节：转换器只生成目标平台能存活的内容（内联 style 白名单、URL 白名单、外链默认转引用），就没有"导出后检查"的必要。在线工具那枚写死的徽章之所以经得起用，就是这个道理——**约束前移，检查退役**。

## 还剩什么

真机验证的两个收尾项：mermaid 复杂图型（时序图/甘特图）经 Mermaider 的渲染质量待更多样本；公众号把 base64 图转存素材库的行为，整个在线工具品类都依赖它，但白名单外的域名与超大图的行为边界值得持续观察。没做的：远程图片白名单提醒（非微信域名的远程图可能被清理，当前只有审计统计没有阻断）、手机壳预览（在线工具的 390px 预览壳）——都排在这个功能域的下一步。

回头看，这条管线没有引入任何新依赖，全部能力（块模型、Mermaider、CSharpMath、Skia、CF_HTML）都是库里的存量——**所谓"适配"，就是把既有能力按目标平台的约束重新编排**。逆向一个成熟的在线工具、列全沙盒的约束清单，比动手写代码重要得多；清单列全了，每一项的实现都是顺流而下。

**目标平台的约束不是障碍，是需求文档。**

## 续章（V2.2.2.2）：反向通道与损失明细

这篇发布后的下一版，管线补上了**反向通道**：在编辑器里粘贴网页内容，自动按「图片（文件/截图）→ HTML 转 Markdown（带损失清单）→ 默认文本」三级分流——正向管线把文章送进公众号，反向通道把网页内容收进编辑器，共用同一套自研转换器（同一转换写两遍的教训，这次从头就只有一份）。

损失也从"计数"升级成"分类明细"：toast 会报「样式与脚本×2、图片×1」这样的构成，缺 src 的图片此前静默丢失，现在也计入清单（新码 `dropped-image`）。归组逻辑是个纯函数：标签→类别的映射表加首现顺序排序。转换行为本身没有任何变化——**明细只是把"绝不出错"契约里那些静默回退，变成了用户看得见的账单**。

## 参考

- [CF_HTML Format（Microsoft Docs）](https://learn.microsoft.com/zh-cn/windows/win32/dataxchg/html-clipboard-format)：Windows 剪贴板 HTML 格式的偏移量规范
- [Mermaider](https://github.com/AtomUICommunity/Mermaider)：纯 .NET 的 mermaid 解析渲染器（无 JavaScript）
- [CSharpMath](https://github.com/verybadcat/CSharpMath)：LaTeX 数学排版库（Vex 使用 Avalonia 适配版）
- [《Avalonia 跨块文本选择：渲染层的选择控制器怎么做》](https://codewf.com/2026/11/vex-cross-block-text-selection)：本系列上一篇，块模型与源码偏移 key 的出处
- [《流式 Markdown 渲染 177× 提速：冻结前缀 + 尾部容错》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)：块级 diff 与"块在源码里的起始偏移是稳定 key"的前文
