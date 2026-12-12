---
title: "34/37 · 让像素说话：原型对照门禁"
slug: vex-design-prototype-pixel-parity
description: "HTML 原型和 Avalonia 实现怎么对齐？两端同尺寸截图、逐像素比对、13 个布局锚点结构断言；通道容差怎么定、哪些差异属于字体栅格类低收益项，以及 94.01% 到 97.94% 的实跑口径。"
date: 2026-12-12 18:00:00
lastmod: 2026-12-12 18:00:00
cover: 2026/12/vex-design-prototype-pixel-parity-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - C#
  - Avalonia
  - UI 测试
  - 视觉回归
draft: false
---

![封面](vex-design-prototype-pixel-parity-cover.svg)

Vex 的界面先有一套 HTML/CSS 原型，再用 Avalonia 实现。同一份文档、同一套配色，浏览器里一张截图，桌面端一张截图。

![第 1 拍](vex-design-prototype-pixel-parity-i01.png)

两张图摆在一起，肉眼看着「差不多」——但差不多是多少？得让像素自己报数。Vex 搭了一套原型对照门禁：两端同场景截图，逐像素比较，再配一层结构断言，不达门槛不放行。

**先把像素比对讲明白。** 思路很朴素：同名截图两两对齐，逐点算 RGB 各通道差值的最大者，小于阈值算命中；命中数除以总点数就是得分，不命中的点顺手画进一张差异热图。

![第 2 拍](vex-design-prototype-pixel-parity-i02.png)

难的不是算，是定阈值。阈值太小，字体边缘的抗锯齿就能把分打穿；太大，真错位又被放过。Vex 评分器的通道容差定在 40，这个值是 1117 轮校准的结果——最初的结构差主导时代只有 24。

```csharp
// scripts/ui-verification/VisualParityScore.cs
// 容差校准（1117 轮）：24 定于结构差主导时代；结构对齐后，密集中文正文的字形光栅化差异
// （Chromium vs Avalonia-Skia 同字体栈仍有的抗锯齿/字距平台差）成为剩余主项。
// 40 的口径 = 测结构（布局/色块/几何错位必超）不测字形边缘；结构正确性另由 harness 五模式功能断言保障。
private const int ChannelTolerance = 40;

// 字体容差：2x2 均值降采样后再比较，抑制两侧抗锯齿差异；结构与色块差异仍然计入。
int matched = 0, total = (width / 2) * (height / 2);
var delta = Math.Max(Math.Max(Math.Abs(a.Red - b.Red), Math.Abs(a.Green - b.Green)), Math.Abs(a.Blue - b.Blue));
if (delta <= ChannelTolerance)
{
    matched++;
}
```

![数字卡](vex-design-prototype-pixel-parity-i03.png)

「测结构、不测字形」靠两件事兜底：比较前先做 2×2 均值降采样，把两侧抗锯齿的细毛抹平；字形边缘的正确性另交给功能断言。门禁只抓错位、色块、几何偏移这类真问题。

分数线同样硬：十场景每一个都要 ≥98%，一个不达标就 FAIL、直接抛异常。2026-10-28 的实跑基线均值 94.01%，最低的三栏场景 90.65%，最高的演示场景 97.41%。

![数字卡](vex-design-prototype-pixel-parity-i04.png)

到 11 月 2 日的验收轮，十场景均值爬到 97.94%，用户实机接受。注意它仍没碰 98% 的门槛线——验收文档明说「部分场景仍低于 98%」，分数与门槛各自如实，谁也不冒充谁。

**同框是整个工作流里最费手的部分。** 原型跑在浏览器、实现跑在离屏环境，截图前要先对齐：同语言 zh-CN、同明暗、同配色、同排版，注入同一份样例文档，滚动归零、失焦去焦点环，连启动 toast 都得等它自然过期。

![第 5 拍](vex-design-prototype-pixel-parity-i05.png)

最拧巴的是演示场景：原型的演示层是铺满视口的 fixed 全屏层，整视口截图是 1488×948，跟原生的 1440×900 对不上，裁窗口卡片又会切掉标题栏。提交 0f4a91f4 的解法是用 CDP 把视口直接仿真成原生客户区：

```js
// design/tests/capture-parity.cjs（提交 0f4a91f4）
// deck 是 position:fixed 铺满浏览器视口的全屏层，用内缩 24px 的窗口卡片裁它会切掉标题栏。
// 改用 CDP 把视口仿真成原生客户区的 1440x900（setViewportSize 在无头窗口上会被拒绝），
// inset:0 的 deck 随之与原生同框同尺寸，再整视口截图。
const cdp = await page.context().newCDPSession(page);
await cdp.send('Emulation.setDeviceMetricsOverride', {width:1440, height:900, deviceScaleFactor:1, mobile:false});
```

这一场当时的对照分是 97.2%。像素之外还有第二层：布局锚点结构断言。两端各出一份 layout-anchors.json，13 个控件锚点逐个比几何，每边容差 ±2px，总匹配率 ≥98% 才过。

```js
// design/tests/layout-score.cjs
const tolerance = 2;
// …
const dx = Math.abs(nativeRect.x - protoRect.x);
const dy = Math.abs(nativeRect.y - protoRect.y);
const dw = Math.abs(nativeRect.w - protoRect.w);
const dh = Math.abs(nativeRect.h - protoRect.h);
// …
if (rate < 98) { console.error('FAIL: layout anchor parity below 98%'); process.exit(1); }
```

![核查卡](vex-design-prototype-pixel-parity-i06.png)

锚点问的是「控件在不在它该在的位置」，形态不同的控件另有豁免：段落结构控件两端形态不同（原型 select、原生按钮加浮层），只比位置；宽度随文案走的触发器只比右缘。还有一层零回归断言：改动 CSS 前后各跑一次快照比对，多重集一致即证明零视觉回归。

**哪些差异值得追？** 94.01% 那轮剩下的缺口，验收文档点得很清楚：集中在字体栅格，以及分栏预览的分节边距——原型分栏 h2 上边距 26px、阅读 30px，实现共用一套 Markdown 排版资源，硬拉齐会牵动阅读和导图。这类记入低收益项，在案，不硬追。

![核查卡](vex-design-prototype-pixel-parity-i07.png)

低收益不等于可以乱写。10 月 28 日有过一次专门的口径纠偏（提交 e007ad7a）：旧文档把 1.7.x 时代的数字当现值抄，还写了应用里根本不存在的「58px 工作栏」。修法是全部改回当日实跑证据——没有实跑证据的数字，一个都不写。

**写在最后。** 三条能搬走的：一、像素门禁的价值在口径，测什么、容忍什么要钉进常量和注释，Vex 把「测结构不测字形」写死在 40 这个数字上；二、双端截图对齐是体力活也是技术活，语言、配色、滚动、焦点、toast 全要管，全屏层用 CDP 视口仿真最省事；三、分数必须绑定实跑，旧数字冒充新测量比没有数字更糟。

这套门禁在开源的 Vex 里落地（scripts/ui-verification 与 design/tests 两套脚本）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [VisualParityScore.cs](https://github.com/dotnet9/Vex/blob/main/scripts/ui-verification/VisualParityScore.cs)：逐场景像素比对、40 容差的 1117 轮校准注释与 98% 门槛
- [VisualParityCapture.cs](https://github.com/dotnet9/Vex/blob/main/scripts/ui-verification/VisualParityCapture.cs)：原生侧 1440×900 十场景截图器，同语言、配色、文档与滚动归零
- [capture-parity.cjs](https://github.com/dotnet9/Vex/blob/main/design/tests/capture-parity.cjs)：原型侧截图与演示场景的视口同框处理
- [layout-score.cjs](https://github.com/dotnet9/Vex/blob/main/design/tests/layout-score.cjs)：13 锚点 ±2px、总匹配率 ≥98% 的结构断言
- [验收与已知限制](https://github.com/dotnet9/Vex/blob/main/docs/%E9%AA%8C%E6%94%B6%E4%B8%8E%E5%B7%B2%E7%9F%A5%E9%99%90%E5%88%B6.md)：94.01% 逐场景基线、97.94% 验收口径与字体栅格类低收益清单
- [Vex](https://github.com/dotnet9/Vex)：文中门禁落地的仓库
