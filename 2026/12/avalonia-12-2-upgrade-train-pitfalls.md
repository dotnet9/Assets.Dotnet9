---
title: "29/37 · 依赖升级三坑：从玄学到崩溃"
slug: avalonia-12-2-upgrade-train-pitfalls
description: "一次依赖升级连踩三个互不相干的坑：网络全通唯独 restore 报 127.0.0.1 拒绝连接、精确版本被 NU1603 飘升顶替成影子包、传递依赖的地板版混装出 TypeLoadException。9 张插画讲完排除法全程与根治命令。"
date: 2026-12-12 15:30:00
lastmod: 2026-12-12 15:30:00
cover: 2026/12/avalonia-12-2-upgrade-train-pitfalls-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Avalonia
tags:
  - NuGet
  - Avalonia
  - MSBuild
  - C#
  - 桌面应用
draft: false
---

![封面](avalonia-12-2-upgrade-train-pitfalls-cover.svg)

11 月 25 日下午，我们给 Vex 发一趟依赖升级列车：Avalonia 12.1.6 换 12.2.0，自研组件库换 12.2.0.1。

![第 1 拍](avalonia-12-2-upgrade-train-pitfalls-i01.png)

随车小件不少：Svg.Skia 5.2.3→5.2.4、Mermaider 0.17→0.18，PdfPig 换了新的 alpha 构建。结果一站三坑，坑坑互不相干。

这篇按现场顺序把三坑各讲一遍：报错长什么样、排除法怎么走进死胡同、最后靠什么出来。

![第 2 拍](avalonia-12-2-upgrade-train-pitfalls-i02.png)

**坑一：全网都通，只有 restore 不通。** `dotnet restore` 当场翻车，报错没头没尾：「127.0.0.1:55802 拒绝连接」。127.0.0.1 是本机回环——NuGet 在往本机一个端口上的代理发请求。

可代理早就关了。同一台机器，curl、PowerShell、python 拉 nuget.org 全部秒回，唯独 restore 走不出去。

![核查卡](avalonia-12-2-upgrade-train-pitfalls-i03.png)

排查清单挨个走，条条死胡同：代理环境变量是空的；系统代理也是关的；防火墙、换源、清缓存全试过，无效。玄学浓度持续上升。

死胡同的原因后来才想通：排查起的全是新进程，读的是「现在」的环境；restore 的脏活是外包的——MSBuild 会起常驻 worker 节点，复用的是几小时前的旧会话。

![第 4 拍](avalonia-12-2-upgrade-train-pitfalls-i04.png)

旧节点带着代理环境启动，一直活着没退：体内定格在「代理还开着」的时刻，按旧地址 127.0.0.1:55802 走代理——代理没了，拒绝连接。根治只要一条命令：

```text
dotnet build-server shutdown
```

它关掉 dotnet 起的全部构建服务器（加 `--msbuild` 可只杀 MSBuild 节点），下次 restore 重新起进程、读到当前环境，玄学退散。常驻进程的「环境快照」会过期——排查网络问题，先问干活的是新进程，还是几小时前的老进程？

![第 5 拍](avalonia-12-2-upgrade-train-pitfalls-i05.png)

**坑二：精确版本，也会被顶掉。** 自研候选包 12.2.0.1 只在本地源，还原时一条 NU1603 警告飘过，nuget.org 上旧 12.2.x 影子包把它顶掉——影子包是废线老代码，和源码里的新资源对不上，XAML 编译当场炸。

第一层机关在仓库自己的 NuGet.Config：`<clear />` 加只留 nuget.org，是 10 月两次「本地源误提交、CI 还原 NU1301」事故后定的规矩。clear 一执行，全局配置里的本地源一起被清，12.2.0.1 就不可达了：

```xml
<packageSources>
  <clear />
  <add key="nuget.org" value="https://api.nuget.org/v3/index.json" protocolVersion="3" />
  <!-- 本地联调源（temp_nugets）不进仓库：CI 无此目录会 NU1301。候选包联调请用本地专用配置文件显式指定源。 -->
</packageSources>
```

![对照卡](avalonia-12-2-upgrade-train-pitfalls-i06.png)

第二层在版本号语义：`Version="12.2.0.1"` 是「不低于」的下界，不是精确锁档。源里找不到下界，NuGet 不报错，发条 NU1603 警告，改用更高的版本顶上——废线 12.2.51、12.2.52 第三段是 51、52，SemVer 排序天然压过新线 12.2.0.x 的 0。

想下架废线也绕不开语义差异：nuget.org 不支持永久删包（怕弄断别人的还原），只支持 unlist。unlist 只把包从搜索和列表里藏起来，精确版本号照样能装，浮动还原也可能照样命中——挡不住影子包。

![对照卡](avalonia-12-2-upgrade-train-pitfalls-i07.png)

解法有二：packageSourceMapping 按包名钉源，或者升版本号压过废线。我们的实际解法是第三条路——仓外专用配置文件显式接回本地源，`dotnet restore --configfile` 指着它走，仓库配置一动不动（此流程后来固化成脚本进仓，供 CI 复用）：

```xml
<configuration><packageSources><clear />
<add key="candidate" value="$feedXml" />
<add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
</packageSources></configuration>
```

**坑三：传递依赖的地板版，混装出崩溃。** 第三坑最隐蔽：包都装好了，跑起来直接 TypeLoadException——CreateStreamGeometryBuilder 无实现。

![第 8 拍](avalonia-12-2-upgrade-train-pitfalls-i08.png)

顺藤摸瓜到 Svg.Skia：它的依赖声明里，Avalonia.Skia 写的是地板版「不低于 12.0.0」。解析器落地即停：主程序 Avalonia 12.2.0，Skia 适配层停在 12.0.0。

新老混装，旧适配层没有新接口的实现，类型一加载就崩。修法是把 Avalonia.Skia 钉回主版本线——中央版本管理本身不锁传递依赖，钉住（transitive pinning）开了才生效：

```xml
<PropertyGroup>
  <CentralPackageTransitivePinningEnabled>true</CentralPackageTransitivePinningEnabled>
</PropertyGroup>
<ItemGroup>
  <PackageVersion Include="Svg.Skia" Version="$(SvgSkiaVersion)" />
  <PackageVersion Include="Avalonia.Skia" Version="$(AvaloniaVersion)" />
</ItemGroup>
```

![数字卡](avalonia-12-2-upgrade-train-pitfalls-i09.png)

收尾清单过一遍：清 bin/obj 全量重建 0 错；Markdown 与测试工程同步直引 Avalonia.Skia，钉住全线生效；bin 里的 DLL 版本标记逐个核对——Controls 12.2.0.1、Avalonia 12.2.0.0、Markdown 12.2.0.1；三套测试 369+42+78 全绿。

当晚 18:29，V2.2.2.0 发布。同日早些的全量核查顺带把 AOT 裁剪警告基线 156 收到 135——那是另一篇的事。

**写在最后。** 三条能搬走的：

一、restore 报「本机随机端口拒绝连接」，先 `dotnet build-server shutdown` 再排查——常驻 MSBuild 节点的环境是几小时前的快照，网络工具全通也证明不了它通。

二、NuGet 的版本号是下界不是锁档：本地候选缺源时，NU1603 会拿更高的废线版本顶上，XAML 编译第一个发现。unlist 挡不住它，仓外配置文件或 packageSourceMapping 才挡得住。

三、混装是崩溃之母：Svg.Skia 这类适配层依赖要盯「地板版」，中央版本管理加传递钉住，把全家桶钉在同一条版本线上。

这三坑都发生在开源的 Vex 里（MIT）。[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，运行时底座的故事见前情：[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [NuGet 错误 NU1301（Microsoft Learn）](https://learn.microsoft.com/en-us/nuget/reference/errors-and-warnings/nu1301)：坑一的报错本体，「列出的源不可用」即此码
- [dotnet build-server 命令（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-build-server)：坑一的根治命令，shutdown 子命令与 `--msbuild` 选项
- [NuGet 警告 NU1603（Microsoft Learn）](https://learn.microsoft.com/en-us/nuget/reference/errors-and-warnings/nu1603)：坑二的机制，「找不到请求的下界版本，改用更高版本」
- [nuget.org 删包政策（Microsoft Learn）](https://learn.microsoft.com/en-us/nuget/nuget-org/policies/deleting-packages)：unlist 与删包的语义差异，unlisted 包浮动还原仍可命中
- [Package Source Mapping（Microsoft Learn）](https://learn.microsoft.com/en-us/nuget/consume-packages/package-source-mapping)：坑二解法之一，按包名把源钉死
- [Central Package Management（Microsoft Learn）](https://learn.microsoft.com/en-us/nuget/consume-packages/central-package-management)：坑三的钉住机制，`CentralPackageTransitivePinningEnabled` 官方说明
- [Vex](https://github.com/dotnet9/Vex)：三坑现场所在的仓库
