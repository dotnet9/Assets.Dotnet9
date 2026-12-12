---
title: "24/37 · 令牌别明文落盘，配置别抢着写"
slug: mcp-token-dpapi-config-mutex
description: "6 张插画讲清桌面应用的两件小事：访问令牌怎么用 DPAPI 加密落盘、旧明文怎么自动迁移；多进程读-改-写配置怎么用一把命名互斥体防丢键。"
date: 2026-12-12 13:00:00
lastmod: 2026-12-12 13:00:00
cover: 2026/12/mcp-token-dpapi-config-mutex-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - C#
  - DPAPI
  - 安全
  - 桌面应用
draft: false
---

![封面](mcp-token-dpapi-config-mutex-cover.svg)

我们的桌面应用内置了一个 MCP Server，门口站着的是一串访问令牌。它曾经以明文躺在配置文件里，和主题、字号这些偏好挤在一起。

![第 1 拍](mcp-token-dpapi-config-mutex-i01.png)

令牌由 32 字节随机数生成，落成 64 个十六进制字符，请求头带对了才放行。配置文件现在一共 99 个键，只有它一个要当机密看。

**先讲基础：桌面应用的密钥该放哪。** 三档：明文落盘最省事；DPAPI 让操作系统替你保管密钥；系统凭据库更正规，但每个平台一套接法。Vex 选了中间一档。

![第 2 拍](mcp-token-dpapi-config-mutex-i02.png)

DPAPI 的官方定位很干脆：用当前用户账户或计算机的信息加密，你不用自己生成和保管密钥。边界也写得很清楚——通常只有同一个登录凭据、而且通常得在同一台电脑上才解得开。

换句话说，文件被拷到别的机器、别的账户，就是一串废字节。但同一个账户下运行的程序照样能解：它防的是「文件出门」，不防「同屋的人」。

![第 3 拍](mcp-token-dpapi-config-mutex-i03.png)

Vex 把加解密收在存取的两个函数里，业务代码拿到的永远是明文。这叫在存储边界上做加解密，写盘走的是这一段：

```csharp
private static string? SaveSecret(string? plain)
{
    if (string.IsNullOrEmpty(plain)) return plain;
    if (plain.StartsWith(SecretPrefix, StringComparison.Ordinal)) return plain; // 已是密文（多实例合并回写）
    var bytes = System.Text.Encoding.UTF8.GetBytes(plain);
    var protectedBytes = OperatingSystem.IsWindows()
        ? System.Security.Cryptography.ProtectedData.Protect(bytes, null, System.Security.Cryptography.DataProtectionScope.CurrentUser)
        : bytes;
    return SecretPrefix + Convert.ToBase64String(protectedBytes);
}
```

落盘的形态是 `dpapi:` 前缀加 Base64。`Protect` 的第二个参数传 `null`，不加额外熵，只认账户。

![核查卡](mcp-token-dpapi-config-mutex-i04.png)

前缀是自描述的：读的时候看开头，有前缀就解密，没前缀就当旧明文原样返回。于是不用写迁移脚本，旧明文在下一次保存时自动变成密文。

两个诚实的细节。非 Windows 没有 DPAPI，兜底只是 Base64，那不是加密，边界退回文件权限，和 `git-credential-store` 同一种取舍。前缀还成了保留字：用户手输的令牌若以 `dpapi:` 开头会被当成密文，解不开就返回空。

![第 4 拍](mcp-token-dpapi-config-mutex-i05.png)

**第二件：`lock` 管不到别的进程。** 配置是读-改-写——读整份文件，改一个键，再整份写回。两个进程交错着写，后写的会把先写的键盖掉。

这事在 Vex 里分两步走。10 月 3 日先改成「以磁盘最新配置为基准合并」，丢的不再是一整份过期快照；11 月 21 日再加命名互斥体，把读和写之间的窗口也关上。

```csharp
Mutex? crossProcess = null;
try
{
    crossProcess = ConfigMutex;
    if (!crossProcess.WaitOne(TimeSpan.FromSeconds(2)))
    {
        crossProcess = null; // 超时不阻塞 UI：退化为进程内锁路径
    }
}
catch (AbandonedMutexException ex)
{
    CodeWF.Toolkit.Logging.Logger.Warn($"[AppSettingsStore] {ex}", ex);
    // 上个持有者异常退出：互斥体已归我们所有，继续正常流程。
}
```

```csharp
try
{
    var latest = Load();
    _settings = update(latest);
    Save(_settings);
    return _settings;
}
finally
{
    crossProcess?.ReleaseMutex();
}
```

![核查卡](mcp-token-dpapi-config-mutex-i06.png)

三个细节值得抄。互斥体叫 `Local\Vex.AppSettings.Write`，`Local\` 前缀让它只在当前登录会话可见，配置本来就按用户目录存。等 2 秒拿不到锁就降级，界面不会卡死。

最反直觉的是第三条。上一个持有者崩溃没释放，下一个拿到锁的线程会收到 `AbandonedMutexException`；官方示例的注释写得很明白——无论异常抛没抛，当前线程都已经拥有它，必须释放。

**写在最后。** 三条能搬走的：

一、密钥落盘先问边界。DPAPI 防的是「文件离开这台机器、这个账户」，同账户下的程序照样能解；它只在 Windows 有，别处的 Base64 只是编码。

二、给存储格式加前缀，旧数据的迁移可以懒到下一次写入，代价是前缀成了保留字。

三、`lock` 只管本进程，跨进程的读-改-写要命名互斥体。等待要有上限；拿到被遗弃的锁，也要记得释放。

交个底：仓库的测试里没有直接覆盖这两段逻辑的用例，配置持久化另有 4 个 [Fact] 守着往返与损坏回落。

两处改动在 2026 年 11 月 21 日合入，更新日志登记在 V2.2.0.0。配置文件随后在 11 月 26 日迁到用户数据目录的 `settings.json`，互斥保持不变。

你的桌面应用把令牌放在哪、配置文件又怎么防并发？评论区聊聊。

它们都在开源的 Vex 里落地。Vex 是开源的（MIT），[官网](https://vex.codewf.com)可以下载，[源码在 GitHub](https://github.com/dotnet9/Vex)。同系列前情：[《流式 Markdown 渲染 177× 提速》](https://codewf.com/2026/11/vex-streaming-markdown-frozen-prefix-remend)、[《让 .NET 11 NativeAOT 跑在 Windows 7 x64 上》](https://codewf.com/2026/11/vex-win7-nativeaot-compat)。

**参考**

- [ProtectedData 类（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.protecteddata)：仅 Windows 支持，其他平台抛 PlatformNotSupportedException——非 Windows 兜底的由来
- [如何使用数据保护（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/standard/security/how-to-use-data-protection)：DPAPI 让你不必自己生成和保管密钥
- [CryptProtectData（Microsoft Learn）](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata)：通常只有同一登录凭据、同一台电脑才能解密——边界在哪
- [Mutex 类（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/api/system.threading.mutex)：命名互斥体跨进程可见，`Local\` 与 `Global\` 前缀的含义
- [AbandonedMutexException（Microsoft Learn）](https://learn.microsoft.com/en-us/dotnet/api/system.threading.abandonedmutexexception)：官方示例注释——无论异常是否抛出，当前线程都拥有互斥体，必须释放
- [git-credential-store（Git 文档）](https://git-scm.com/docs/git-credential-store)：密码未加密落盘，只靠文件系统权限保护
- [Vex](https://github.com/dotnet9/Vex)：文中实现所在的仓库
