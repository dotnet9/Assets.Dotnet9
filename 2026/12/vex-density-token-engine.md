---
title: "15/37 · 界面要紧凑还是宽松？一个开关全换"
slug: vex-density-token-engine
description: "点一下「紧凑」，全应用 278 处引用一次广播同步换装。9 张插画讲完 Avalonia 资源系统：DynamicResource 是直播不是拍照、SetItems 把 112 次赋值合并成一次广播、资源槽是类型化的储物柜，以及三个我们亲手踩出来的坑。"
date: 2026-12-08 06:10:00
lastmod: 2026-12-08 06:44:00
cover: 2026/12/vex-density-token-engine-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Avalonia
tags:
  - Avalonia
  - C#
  - UI
draft: false
---

我们有一个桌面应用，外观菜单里有个不起眼的三档开关：紧凑、正常、宽松。

点一下「紧凑」，整个软件跟着换了气质：标题变小、按钮变矮、间距收紧——全应用 278 处引用同时换装。没有重启，没有闪烁，也没有控件排队逐个变。

![第 1 拍](vex-density-token-engine-d01.png)

这次全应用换装的背后，是 112 个资源键和恰好一次广播。这篇文章把它讲透：资源系统怎么运作、CSS 变量怎么翻译成 C#、广播为什么要恰好一次，以及三个我们亲手踩出来的坑。

先把地基讲清楚。[Avalonia 的资源系统](https://docs.avaloniaui.net/docs/app-development/resources)是一本全局字典：键值对挂在应用级字典里，任何控件都能伸手来拿。拿的方式有两种——`StaticResource` 是拍照：装载时取一次值，定格，之后资源怎么变跟它没关系。`DynamicResource` 是直播：订阅资源键，字典一变，引用处自动重算、重绘，[官方文档](https://docs.avaloniaui.net/docs/xaml/markup-extensions)给它的定位很直白：资源在运行时变化，值就自动更新。

![第 2 拍](vex-density-token-engine-d02.png)

这套机制不是 Avalonia 发明的，[WPF 时代就有](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/advanced/dynamicresource-markup-extension)，微软文档描述它的查找发生在运行时（run-time lookup）。写过 CSS 的话一句话就懂：资源字典就是 `:root` 里的变量表，`DynamicResource` 就是 `var()`。密度切换恰好是直播型需求——换档那一刻，所有引用必须一起动。

原型是网页做的：`density.css` 里三档各一张变量表，`[data-density="compact"]` 一挂，全页换装。这本 CSS 是脚本生成的生成物，源头是一份规则文档（ruleVersion 7）——规格只有一份，原型和实现都是它的下游，谁也不会跟谁漂移。

实现侧的翻译因此很直白，三档值表一个 switch：

```csharp
var (caption, body, subtitle, title, display,
     hSm, hMd, hLg, padSm, padMd, padLg, rowH, icon) = density switch
{
    "compact" => (11.0, 12.0, 14.0, 17.0, 22.0, 24.0, 28.0, 34.0, 4.0, 8.0, 12.0, 26.0, 14.0),
    "relaxed" => (13.0, 15.0, 17.0, 21.0, 28.0, 32.0, 36.0, 44.0, 8.0, 12.0, 18.0, 36.0, 18.0),
    _         => (12.0, 14.0, 16.0, 20.0, 26.0, 28.0, 32.0, 38.0, 6.0, 10.0, 14.0, 30.0, 16.0),
};
```

顺带一个 C# 小知识点：正常档不写条件，用弃元 `_` 兜底——缺省值连字符串比较都省了，还天然挡住了未知档位。

![第 3 拍](vex-density-token-engine-d03.png)

真正的难点在派生。原型 CSS 里到处是 `calc()`，比如缩放坞的拖动条宽是 `calc(var(--control-h-md) * 1.875)`。CSS 的玩法是使用处现算；Avalonia 样式没有 calc，与其在每个使用处复写算式，不如换个思路——**写入口算好，令牌出厂即成品**：

```csharp
var resources = new ResourceDictionary();
resources["VexDensityControlHeightMd"] = hMd;       // 基础令牌
resources["VexSegmentedScale"] = hSm / 28;          // 派生：分段控件缩放系数
resources["VexZoomDockSliderWidth"] = hMd * 1.875;  // 派生：缩放坞拖动条宽
// ……这一档 112 个键全部算好，装进这本独立字典……
```

![第 4 拍](vex-density-token-engine-d04.png)

顺带一提圆角：它不吃密度。值表里每个圆角令牌乘的都是另一个系数——来自独立的「圆角档位」轴（标准 / 紧凑 / 方角，缩放系数 1 / 0.5 / 0）。形状与密度解耦，「圆角方一点、间距紧一点」可以自由组合，两根轴互不牵制。

然后是全篇最关键的一行：

```csharp
((ResourceDictionary)app.Resources).SetItems(resources);
```

为什么强调它？往全局字典里逐键赋值，每个键就是一次变更通知——112 个键就是 112 次「资源变了」，全应用的失效重排跟着来 112 轮。看一眼 [SetItems 的源码](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.Base/Controls/ResourceDictionary.cs)，答案写在结构里：先把 112 个键全部写进字典，最后在 `finally` 里只广播一次。112 次赋值，一次通知。

![第 5 拍](vex-density-token-engine-d05.png)

「恰好一次」不是愿望，是门禁。验证场景里挂了个计数器：

```csharp
var notifications = 0;
host.ResourcesChanged += (_, _) => notifications++;
// ……切一档密度……
if (notifications != 1)
    throw new InvalidOperationException(
        "A density change must broadcast application resources exactly once.");
```

门禁还钉了另一头：主题切换必须恰好 0 次——换主题只许换颜色，不许重写整本字典。两个数字，把「一次广播」从注释变成了 CI 里会咬人的红线。

接下来是三个坑，全是我们亲手踩的。

**坑一：类型没装箱，装载时炸。**

圆角令牌最初直接塞 `double`，样式装载时报 `Unable to cast Double to CornerRadius`。资源槽是类型化的储物柜：样式里的 `{DynamicResource}` 直传属性存储，不做隐式转换——你塞什么类型，它就要求什么类型。修法一行：

```csharp
resources["VexDensityCornerRadiusMd"] = new CornerRadius(8); // Thickness 同理
```

这条坑的阴险之处在于报错时机：赋值处平安无事，炸在样式装载，调用栈离案发现场十万八千里。

![第 6 拍](vex-density-token-engine-d06.png)

**坑二：取值是拍照，绑定才是直播。**

外观菜单的宽度也要随密度缩放。最初的实现读了一次资源值就用——菜单构建时拍了个照，之后切密度它纹丝不动。修法是改绑定：宽度挂 `{DynamicResource VexUiAppearanceMenuWidth}`，资源一变，绑定推着属性走。验证器钉死了这条：切档后已打开的菜单，宽度必须立即变。

规律就此定型：凡是要「跟着变」的地方，取一次值的写法注定过期，必须走绑定。

**坑三：资源沿逻辑树流动，树挂错，资源断供。**

Mermaid 图表卡片在启动时吃不到密度资源。排查发现是挂接顺序问题：旧内容没从容器上摘下来就往新结构上挂——Avalonia 不允许一个控件同时有两个视觉父级。修复一行：

```csharp
border.Child = null; // 先摘离，再挂入
```

`DynamicResource` 的解析路径是沿逻辑树逐级向上找资源字典——[官方文档](https://docs.avaloniaui.net/docs/app-development/resource-dictionary)写明了路径：从标记所在层级起，沿逻辑控件树向上搜索资源键。水管沿树铺设，控件没挂在树上，或者挂错了树，水就到不了它家。UI 框架里「样式没生效」的问题，先查树，再查样式。

![第 7 拍](vex-density-token-engine-d07.png)

最后聊聊边界：哪些东西**不该**吃密度。

盘点全仓，应用主工程里躺着 112 处硬编码字号——和 112 个令牌撞了个数，纯属巧合，一个是钥匙，一个是欠账。拆开看是两类。

一类是刻意的：正文与编辑器字号走另一条线（排版主题加用户字号设置）。界面密度管「操作空间」，排版主题管「内容本身」——用户完全可以界面调紧凑、正文保持大字号，两轴互不干扰是设计，不是遗漏。

另一类是欠账：一次性对话框（未保存提示、关于弹层、更新窗口）里写死的 14px、12.5px，不随密度缩放，属于已知技术债。盘点出来，债才看得见；看得见，才还得掉。

「哪些该吃令牌」的答案从来不是「所有 UI」，而是「界面操作空间」。边界画清楚，例外才有意义。

![第 8 拍](vex-density-token-engine-d08.png)

![第 9 拍](vex-density-token-engine-d09.png)

**写在最后。** 三条能搬走的：

一、`DynamicResource` 是直播，`StaticResource` 是拍照。要「跟着变」就必须绑定，取一次值的写法注定过期；批量换资源用 `SetItems`，112 次赋值一次广播。

二、资源槽是类型化的。`CornerRadius`、`Thickness` 装箱成正确类型再入字典；报错在样式装载、不在赋值处，别被调用栈骗了。

三、不变量交给门禁。「恰好一次通知」「主题切换零通知」这种数字约束，注释守不住，计数器断言守得住。规格用生成物，一份真值，原型与实现各自消费，谁也不跟谁漂移。

你也在资源系统上踩过坑吗——拍照直播、类型装箱，还是别的形态？评论区聊聊。

这个引擎在开源的 Vex 里落地（外观菜单里的「界面密度」三档）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [Avalonia 资源文档](https://docs.avaloniaui.net/docs/app-development/resources)：资源系统总览，DynamicResource 与 StaticResource 的取舍
- [Avalonia 标记扩展](https://docs.avaloniaui.net/docs/xaml/markup-extensions)：DynamicResource「资源变化即自动更新」的官方说明
- [ResourceDictionary 源码（GitHub）](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.Base/Controls/ResourceDictionary.cs)：SetItems 全部写完、`finally` 里只广播一次
- [WPF DynamicResource 标记扩展（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/advanced/dynamicresource-markup-extension)：这套机制的概念源头，查找即运行时查找
- [资源解析路径（Avalonia 文档）](https://docs.avaloniaui.net/docs/app-development/resource-dictionary)：沿逻辑控件树向上搜索资源键
- [CornerRadius 源码（GitHub）](https://github.com/AvaloniaUI/Avalonia/blob/master/src/Avalonia.Base/CornerRadius.cs)：类型化几何值，资源槽按类型收货
- [CSS 自定义属性（MDN）](https://developer.mozilla.org/zh-CN/docs/Web/CSS/Using_CSS_custom_properties)：var() 与 calc()，原型侧的规格层
- [Vex](https://github.com/dotnet9/Vex)：文中引擎落地的仓库
