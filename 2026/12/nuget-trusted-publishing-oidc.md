---
title: "31/37 · CI 发布 NuGet：不再存 API key"
slug: nuget-trusted-publishing-oidc
description: "CI 里不再存长期 API key：nuget/login@v1 用 OIDC 令牌换一把 1 小时过期的一次性发布凭据，nuget.org 侧一次配置包 ID、仓库与 workflow 文件名。Vex 四库流水线的真实配置、文件名对不齐就 403 的坑，以及四个版本号收拢成一处的收尾。"
date: 2026-12-12 16:30:00
lastmod: 2026-12-12 16:30:00
cover: 2026/12/nuget-trusted-publishing-oidc-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - NuGet
  - GitHub Actions
  - OIDC
  - CI
draft: false
---

![封面](nuget-trusted-publishing-oidc-cover.svg)

把包发上 nuget.org，老规矩是在用户页生成一个 API key，再塞进 GitHub 仓库的 Secrets 里。11 月 21 日 Vex 的四个库包上架，仓库里一个长期秘密都没有存。

![第 1 拍](nuget-trusted-publishing-oidc-i01.png)

老办法的问题不在「会不会丢」，在「活得久」：key 一旦泄漏，别人能顶着你的账号发包改包，你还得记得轮换。nuget.org 的解法叫 Trusted Publishing（可信发布），官方文档开头一句就是：你不再需要管理长期 API key。

**原理：OIDC 是一张签名工牌。**

Workflow 跑起来时，先向 GitHub 的令牌服务要一张 OIDC 令牌，上面写着仓库、workflow 文件、触发的 ref——由平台私钥签名，防篡改。

![第 2 拍](nuget-trusted-publishing-oidc-i02.png)

这张工牌被递给 nuget.org：先验签，再逐项核对配置好的信任策略，全对上才发钥匙。官方文档写死两条：临时 API key 有效期 **1 小时**；一枚令牌只能换一把 key，一次一物。

泄漏面就此坍缩：Secrets 里没有 key，「轮换」这件事也跟着消失了。

**nuget.org 侧：一次性配置。**

登录后点头像 → Trusted Publishing → 新建策略。Vex 填了四格：属主 dotnet9、仓库 Vex、Workflow File、四个包 ID 的作用域。

![第 3 拍](nuget-trusted-publishing-oidc-i03.png)

注意 Workflow File 只填文件名，不带 `.github/workflows/` 前缀——官方文档特意加粗提醒。这是核对的最小单位，也是马上要讲的坑。

**仓库侧：一个 workflow 三件事。**

```yaml
permissions:
  contents: read
  id-token: write # NuGet 可信发布：用 OIDC 令牌换取一次性发布凭据

jobs:
  publish:
    runs-on: windows-latest
    steps:
      - name: NuGet login (Trusted Publishing)
        uses: nuget/login@v1
        id: login
        with:
          user: dotnet9
```

`id-token: write` 是总开关：没有它，GitHub 不给这个 job 签发 OIDC 令牌。

nuget/login@v1 拿令牌换 key，从 `NUGET_API_KEY` 输出递给后续步骤——以上是 `.github/workflows/publish-nuget.yml` 的真实内容。

```yaml
- name: Push to nuget.org
  shell: pwsh
  run: |
    Get-ChildItem artifacts/lib-packages -Filter *.nupkg | ForEach-Object {
      dotnet nuget push $_.FullName `
        --api-key "${{ steps.login.outputs.NUGET_API_KEY }}" `
        --source https://api.nuget.org/v3/index.json `
        --skip-duplicate --no-symbols --timeout 600
      if ($LASTEXITCODE -ne 0) { throw "package push failed: $($_.Name)" }
    }
```

push 的姿势与过去无异，变的只是 key 的来路：过去从 Secrets 读长期的，现在当场领取、一小时后作废。

**坑一：Workflow File 对不上，403。**

流水线上线当天就补了一刀：中午落地的文件还叫 publish-libraries.yml，下午 1 点 35 就改名成 publish-nuget.yml——提交说明只有一句，与 nuget.org 策略里登记的 Workflow File 一致。

![第 4 拍](nuget-trusted-publishing-oidc-i04.png)

策略是全等核对：OIDC 令牌里的 workflow 字段和登记值差一个字符，等于「未配置」。workflow 顶部的注释写得直白：未配置时 push 步骤会 403。改名对齐后，四库 12.1.6.9 当天就挂上了 nuget.org。

**tag 只当扳机，版本要对账。**

触发器是 `lib-v*` 格式的 tag，tag 只负责触发，包版本真值在工程文件里。推 tag 先对账，不一致直接阻断：

```yaml
- name: Check tag matches package versions
  shell: pwsh
  env:
    TAG: ${{ github.ref_name }}
  run: |
    if (-not $env:TAG.StartsWith('lib-v')) { Write-Host "手动触发，跳过 tag 校验。"; exit 0 }
    $tagVersion = $env:TAG.TrimStart('l','i','b','-','v')
    # 库版本单点在 Directory.Build.props 的 LibrariesVersion（四库 csproj 以 $(LibrariesVersion) 覆写），
    # 正则只认字面量，所以校验读根 props 而不是各 csproj。
    $props = Get-Content -LiteralPath 'Directory.Build.props' -Raw -Encoding UTF8
    # ……校验 <LibrariesVersion> 节点存在……
    if ($Matches[1].Trim() -ne $tagVersion) {
      throw "tag $env:TAG 与库版本不一致：LibrariesVersion=$($Matches[1])"
    }
```

![数字卡](nuget-trusted-publishing-oidc-i05.png)

**版本单点：四处并一处。**

四个库包起初各自在 csproj 里写 `<Version>`，发版要动四个文件。12 月 8 日起集中到根 props 一处：

```xml
<Version>2.4.1.0</Version>
<LibrariesVersion>12.2.0.6</LibrariesVersion>
<!-- 本文件放两个版本节点：Version = 应用本体（release.yml 版本一致性校验读取）；
     LibrariesVersion = 迁入库共享版本线（Markdown / Markdown.Lite / Markdown.Core /
     MindView，publish-nuget.yml 的 tag 校验读本节点），四库 csproj 以
     $(LibrariesVersion) 覆写，发版只改这里一处。 -->
```

连带拆了一颗雷：tag 校验原用正则直读各 csproj 文本，改成属性引用后只会读到字面量 `$(LibrariesVersion)`，校验必阻断——校验随之改读根 props，同一笔提交修掉。

![第 6 拍](nuget-trusted-publishing-oidc-i06.png)

**写在最后。** 三条能搬走的：

一、CI 里删掉长期 API key：`id-token: write` 加 nuget/login@v1，凭据一小时过期、一次一换，泄漏面与轮换负担一起归零。

二、nuget.org 策略三格（属主 / 仓库 / Workflow File）是全等核对。workflow 文件改名，两边必须同步，不然 push 步骤 403。

三、tag 当扳机、真值放一处。对账逻辑读真值源（Directory.Build.props），别去读被覆写成字面量的下游文件。

这套流水线在开源的 Vex 里落地（publish-nuget.yml，Markdown/Lite/Core/MindView 四库经可信发布上架 nuget.org）。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)，同主线前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [Trusted Publishing（Microsoft Learn）](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing)：OIDC 换 key 流程、临时 key 有效 1 小时、策略字段与「Workflow File 只填文件名」的官方说明
- [NuGet/login action](https://github.com/NuGet/login)：nuget/login@v1 官方仓库，user 参数与 NUGET_API_KEY 输出
- [About security hardening with OpenID Connect（GitHub Docs）](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect)：OIDC 令牌载有仓库与 workflow 声明、id-token: write 才发令牌
- [publish-nuget.yml](https://github.com/dotnet9/Vex/blob/main/.github/workflows/publish-nuget.yml)：文中流水线的真实源码
- [Vex](https://github.com/dotnet9/Vex)：四库上架所在的仓库
