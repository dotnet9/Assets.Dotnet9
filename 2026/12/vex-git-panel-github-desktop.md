---
title: "10/37 · 1 个按钮 4 种命运：复刻 Git 面板"
slug: vex-git-panel-github-desktop
description: "GitHub Desktop 的同步按钮只有一个，却随仓库状态在发布、推送、拉取、获取四种命运间切换——UI 是仓库状态的纯函数。Vex 用 LibGit2Sharp 把这套契约搬进 Avalonia：四态状态机、七态文件徽章、网络 IO 全后台，NativeAOT 下 Diff 崩溃改托管 Myers diff。"
date: 2026-12-02 06:02:00
lastmod: 2026-12-02 06:39:00
cover: 2026/12/vex-git-panel-github-desktop-cover.png
albums:
  - "Vex 系列"
categories:
  - .NET
  - Vex
tags:
  - Avalonia
  - Git
  - LibGit2Sharp
  - C#
  - GitHub Desktop
  - NativeAOT
draft: false
---

![封面](vex-git-panel-github-desktop-cover.svg)
给 Markdown 编辑器配一套 Git 面板，最容易走歪的路是「照着命令行做 UI」——把 `git status`、`git push` 各做成一个按钮，用户自己判断该点哪个。[GitHub Desktop](https://github.com/desktop/desktop) 给出了另一种范式：**UI 是仓库状态的纯函数**。同步按钮永远只有一个，它随仓库状态自己决定自己是推送、拉取、获取还是发布；分支下拉永远只有一份清单，它按「默认/最近/其他」自己分组。用户面对的从来不是 Git 的命令集，而是当前状态下的唯一下一步。


Vex 的 Git 面板照着这套交互契约逐项复刻——不是抄皮肤，是抄「状态→界面」的映射表。这篇讲它的三层结构怎么组织：仓库状态怎么建模成可计算快照，同步按钮的四种命运怎么判定，文件树徽章的七态与前导状态槽怎么聚合，以及 LibGit2Sharp 在 NativeAOT 下的两处暗礁怎么绕。

## 基础：工作副本是一份可计算的快照

先讲基础。Git 在任何一个时刻，工作副本的状态都可以归纳成三组可计算的量：

- **领先/落后**（ahead/behind）：本地分支与它的上游分支各差几个提交。本地有 2 个没推的提交、远程有 1 个没拉的提交，就是 ahead 2 / behind 1；
- **变更集**（working tree status）：哪些文件修改了、暂存了、删除了、未跟踪；
- **身份**：当前分支名、远程配置、仓库根在哪。

这三组量有一个共同点：**它们是纯函数**——给定同一个仓库目录，任何时刻算出来都一样，不依赖调用历史。Vex 把它们收进一条快照记录：

```csharp
internal sealed record GitSnapshot(
    bool HasRepo, string Branch, int Ahead, int Behind,
    string? RemoteRawUrl,
    IReadOnlyList<ChangeEntry> Changes,
    IReadOnlyList<CommitInfo> History);
```

取数的底层是 [LibGit2Sharp](https://github.com/libgit2/libgit2sharp)——libgit2 的 C# 绑定，全程不启动 `git` 子进程。领先/落后读 `Head.TrackingDetails`，变更集走 `RetrieveStatus`：

```csharp
public (string Branch, int? AheadBy, int? BehindBy) BranchState()
{
    var repo = Repo();
    var head = repo.Head;
    var tracking = head.TrackingDetails;
    return (head.FriendlyName, tracking?.AheadBy ?? 0, tracking?.BehindBy ?? 0);
}
```

有个容易漏的边界：**从未推送过的分支没有 upstream**，`TrackingDetails` 是 null——按 0 处理，让同步按钮落进「推送」态而不是报错。

快照怎么保持新鲜？两条路线：定时轮询，或事件驱动。轮询简单但稳态开销恒在；Vex 选了**事件驱动、无轮询**——四个来源触发重算：工作区文件快照发布、文件监控事件、文档落盘、以及 Git 操作本身。最后一路最容易被漏掉：提交、推送这类操作**不改变工作区内容**，文件监控根本收不到事件，所以面板每次 Git 操作收尾时显式广播一条 `WorkspaceGitMutatedCommand`，让文件树徽章跟着刷新。

```csharp
internal sealed record GitSnapshot(...)
// 刷新用 _refreshEpoch 丢弃并发旧结果：连续两次刷新，后发的 epoch 更大，
// 先完成的旧快照回来自动作废——UI 永远只认最新一次计算。
```

这条「快照 + 事件触发 + epoch 丢弃」的组合，后面每个界面件都建立在它上面。

## 同步按钮的四种命运

GitHub Desktop 的 push-pull 按钮只占一个位置，语义随状态变。Vex 把这套语义收成一个枚举加一条判定链：

```csharp
/// <summary>同步按钮语义（GitHub Desktop push-pull-button 状态机）。</summary>
public enum GitSyncKind { Push, Pull, Fetch, Publish }
```

```csharp
public GitSyncKind SyncKind
{
    get
    {
        if (!HasRemote) return GitSyncKind.Publish;   // 无远程 → 发布仓库
        if (Ahead > 0)  return GitSyncKind.Push;      // 领先 → 推送
        if (Behind > 0) return GitSyncKind.Pull;      // 落后 → 拉取
        return GitSyncKind.Fetch;                      // 同步 → 获取
    }
}
```

判定链的顺序就是优先级：

```mermaid
flowchart TD
    K["同步按钮 @ 点击"] --> Q0{"配置了远程？"}
    Q0 -->|"否"| N0["发布仓库<br>选远程 + 首次推送"]
    Q0 -->|"是"| Q1{"Ahead > 0？"}
    Q1 -->|"是"| N1["推送"]
    Q1 -->|"否"| Q2{"Behind > 0？"}
    Q2 -->|"是"| N2["拉取"]
    Q2 -->|"否"| N3["获取"]
```

两个值得停一下的设计决策，都是从 GitHub Desktop 的行为里对照出来的：

**dirty 不参与同步态判定。** 工作区有没有未提交的变更，只影响变更清单页签，不影响按钮语义——「本地改了东西但没提交」时按钮照常显示推送（推的是已提交的历史）。新手常把 dirty 揉进判定，结果按钮在「该推」的时刻变成禁用，用户反而不知道该先做什么。

**按钮永不禁用。** 只要开着仓库且当前不在忙碌中，按钮永远可点。`CanSync => HasRepo && !_isBusy`——语义存疑时按一下「获取」总不会错，这比把按钮灰掉更符合「界面上永远有下一步」的契约。

按钮旁的配套信息同样由快照派生：`↑n` / `↓n` 角标直接绑定 Ahead/Behind，副文本显示上次拉取时间（从未拉取、未配置远程各有文案）。状态一变，整组 UI 跟着变——因为它们全是同一个快照的投影。

## busy 根修：一个属性管全部按钮的可用性

复刻过程中抓到一个典型的状态滞留 bug：**提交完成后推送按钮点不了**，要再动一下别的地方才恢复。逐项排查发现各按钮的可用性各自维护——提交操作只通知了「自己的」按钮重算，其他按钮的 `CanXxx` 全部滞留在旧值。

根修是把「忙碌」升级为唯一的状态源：

```csharp
public bool IsBusy
{
    get => _isBusy;
    set { _isBusy = value; /* 统一刷新 CanPush/CanPull/CanCommit/CanSync/CanManageBranch */ }
}
```

所有操作的可用性都是 `IsBusy` 的纯函数，任何一项变化就整体重算。这条教训可以泛化：**按钮可用性不要各管各的，收敛到最少的状态源上，让 UI 显式订阅它**——五个按钮各自 Raise 自己的通知，等于把同一份状态抄了五份，抄写总有漏。

## 分支下拉：三组分组与一份操作矩阵

分支下拉是复刻里细节最密的一块。GitHub Desktop 的清单不按字母序平铺，而是三组：

- **默认**：推断 `main`/`master`，都不是就取第一个分支；
- **最近**：会话内存里维护的检出历史（不持久化，最多 5 条），每次检出/新建插到队首；
- **其他**：剩余分支按最后提交时间倒序。

```mermaid
flowchart TD
    B["分支下拉 @ 打开"] --> F["筛选框：包含匹配<br>OrdinalIgnoreCase"]
    F --> G1["默认：main / master 推断"]
    F --> G2["最近：会话检出史，最多 5 条"]
    F --> G3["其他：按最后提交时间倒序"]
```

筛选框不另起数据源——对同一份清单做包含匹配（忽略大小写），组头行（`IsGroupHeader` 的行记录）随组保留。操作集对齐 GitHub Desktop：切换、新建（建完即检出）、重命名、删除（当前分支拒绝删除，其余走确认弹层）、合并到当前分支（源分支由弹层选择，冲突上抛、up-to-date 返回说明文案）。每个操作在服务层各有一个方法，VM 层只做弹层编排和结果回刷——**面板 VM 不碰 LibGit2Sharp**，Git 的领域逻辑全部收在 `Vex.Git` 一层里。

## 文件树徽章：七态与前导状态槽

文件树的 Git 徽章借的是 Visual Studio 的经典语言——**状态挂在名字前面的一格**，不看角标也能扫出文件状态。Vex 把它收成七个态：

```csharp
public enum WorkspaceGitStatus
{
    None, TrackedClean, New, Untracked,
    Modified, Renamed, Deleted, Conflicted,
}
```

两个语义特别说明：

- **TrackedClean（受管且干净）= 灰锁**：文件被 Git 管着、且当前无变更。这态存在的意义是「和未跟踪区分开」——没有它，用户分不清「这个文件 Git 不管」和「这个文件 Git 管着但没改」；
- **Untracked = 前导槽留空**：未跟踪文件在树里显示一个空槽位，位置占着、图标不放——「这里缺一个状态」本身就是状态。

文件夹节点挂什么？**聚合**：自底向上取后代中最强的变更态。强度有优先级表——Conflicted > Deleted > Modified > Renamed > New，TrackedClean 和 Untracked 不参与聚合（挂锁和空槽不该把「有变更」的信号稀释掉）。实现上是一棵差量聚合树：

```csharp
// 文件按路径查字典赋值；文件夹自底向上按后代最强变更态聚合。
// 返回发生变化的节点数——重复应用同一份快照返回 0，调用方据此决定刷不刷 UI。
```

「重复应用返回 0」是个实用的工程性质：刷新触发源有四个，很多触发其实是同一份状态的重复广播，返回值就是天然的去重信号，省掉一整轮无意义的树重建。

图标层用 [GitHub octicons](https://github.com/primer/octicons) 的几何数据，前导槽与面板描边两处消费同一份七态、取不同的图形——树内前导槽给「红勾=修改、绿+=新增、灰锁=受管」，面板行内标志另有一套对应图形。一处枚举，两种投影。

## 行级增删统计：NativeAOT 的第一处暗礁

变更行右侧的「+3 −1」行级统计，第一版直接用了 LibGit2Sharp 的 `Diff.Compare`——单机调试一切正常，**NativeAOT 发布版当场崩**：无栈 NRE 直接 fail-fast，事件查看器里连托管调用栈都没有。

排查结论写在托管 diff 实现的文件头：

```csharp
/// 纯托管行级 diff：LibGit2Sharp 的 Diff.Compare（生成 patch 的管线）在 NativeAOT 下会抛
/// 无栈 NRE 直接 fail-fast（TreeChanges/树枚举/blob 读取等值调用 API 均正常，仅 Diff 崩），
/// 因此行级差异全部走这里的 Myers 算法实现。
```

有意思的是崩的只有 Diff 这一条管线——`TreeChanges`、blob 读取都正常。所以替代方案的取数不变：HEAD 的 blob 行、工作区的文件行都从正常 API 拿，**只有「两份行列表怎么比」这一步自己写**——[Myers diff](https://en.wikipedia.org/wiki/Diff_algorithm) 的托管实现，外加两条纪律：

- **中段 ≤300 行才走 LCS 动态规划**（O(n·m) 在 UI 线程对大文件是秒级卡顿），超限退化为「中段全删全加」——统计数字略失真，换绝不卡顿；
- 二进制扩展名与超过 1MB 的文件直接跳过，统计显示占位而非假数字。

这段经历沉淀成一条 AOT 时代的选型心法：**绑定库的「冷门管线」是 AOT 风险最高的地方**——它们依赖运行时代码生成或反射的深水区，测试矩阵很难覆盖。核心值调用（读状态、读对象）通常没事，出事的多在「帮你把结果组装成呈现形态」的那部分。这部分自己写，量不大，可测，AOT 下行为完全透明。

## 线程纪律：网络 IO 一律后台

第二处暗礁不在 AOT，在线程。推送、拉取、获取都是网络传输，耗时从百毫秒到分钟级——第一版有几次直接在 UI 线程上调，整个界面冻结到传输结束。修复把三类网络操作统一收进后台：

```csharp
// 网络 IO 放后台线程：推送传输可达秒级～分钟级，阻塞 UI 线程会冻结界面。
await Task.Run(() => _service.Push(pat));
```

完成后的回填走一个可注入的 `UiDispatch`——生产环境是 Avalonia 的 UI 线程调度器，测试替身直接同步执行，VM 单测因此不需要 UI 线程。配合快照层的 `_refreshEpoch`（并发刷新只认最新一次）和 LibGit2Sharp **仓库句柄常驻复用**（句柄的创建/释放风暴本身就是 AOT 下无栈崩溃的另一来源），三件事合起来构成面板的线程纪律：

1. **IO 与计算全后台**，UI 线程只做取数前的触发和取数后的回填；
2. **回填统一调度器**，可注入，测试里换成直执行；
3. **并发结果带纪元**，旧快照自动作废。

busy 根修（前文）是这条纪律的 UI 侧配套——后台在忙时，全部按钮统一进入不可用，不存在「推送进行中还能点拉取」的中间态。

## 向上发现仓库根：子目录工作区的一次补课

用户打开的工作区可能是仓库的**子目录**——比如打开 `repo/docs/` 写文档。最初徽章服务用「目录本身是不是仓库」做判定，子目录工作区整树无徽章；要点一下 Git 菜单（触发面板初始化）才显示。修复把判定换成 LibGit2Sharp 的 `Repository.Discover`——从打开的目录**向上逐级探测 `.git`**，找到后反推工作树根：

```csharp
/// <summary>向上发现仓库的工作树根：打开的目录可能是仓库的子目录。
/// 注意只用 Discover（纯目录探测）——并发采集期间建/释原生 Repository 句柄有
/// 崩溃先例，此处绝不建句柄。</summary>
public static string? FindRepositoryRoot(string? path)
```

三条边界各自明确表态返回 null：探测到驱动器根仍找不到 `.git`（非仓库）；gitdir 尾段不是标准 `.git`（链接 worktree 等形态不支持）；仓库根恰好位于驱动器根（无父目录可作工作树）。**「只探测、不建句柄」**是这里最重要的纪律——发现根只是路径计算，任何时候都不要为了「顺便看看状态」在探测路径上创建原生句柄。深层子目录的文件状态按绝对路径与仓库比对自然生效，回归测试用「工作区在仓库内」的快照合法性守住了这条路径。

## 落到 C#：几个能搬走的细节

### 状态语义做成计算属性

`SyncKind` 是个只读属性，判定链五行的短路返回。把它做成方法还是属性、做成枚举还是四个布尔，差别在下游怎么消费：**一个枚举 + switch 分发**，四态的图标、副文本、执行动作各写一处映射，互不纠缠。四个 `IsPush/IsPull/IsFetch/IsPublish` 布尔看起来更省事，实际上四者可能同时为假或语义重叠，枚举的互斥性由类型系统免费保证。

### 快照 + 纪元，替代「刷新锁」

并发刷新的处理不是加锁串行化，而是让每次刷新带自增纪元，回填时纪元不一致即丢弃。锁保证「不并发」，纪元保证「不回退」——UI 场景里后者才是用户感知的（过时快照闪一下又消失，比慢半拍更伤体验）。

### 可用性收敛到最少状态源

五个按钮的 `CanXxx` 全部是 `IsBusy` 的投影，一处变化整体重算。状态源越少，滞留 bug 的面越小——「某按钮忘了通知」这类 bug 在收敛后结构性消失。

### 绑定库的呈现管线自己写

LibGit2Sharp 崩的只有 `Diff.Compare`（把差异组装成 patch 的呈现管线），读状态的值调用全部正常。选型时把绑定库拆成「核心值调用」与「呈现组装」两半评估 AOT 风险，后者的兜底方案（Myers diff 不过三百行）远比整库替换便宜。

## 参考

- [GitHub Desktop](https://github.com/desktop/desktop)：交互契约的对齐来源，push-pull-button 的状态机与分支下拉分组的行为基准
- [LibGit2Sharp](https://github.com/libgit2/libgit2sharp)：libgit2 的 .NET 绑定，`TrackingDetails`/`RetrieveStatus`/`Repository.Discover` 的 API 出自其文档
- [GitHub octicons](https://github.com/primer/octicons)：文件树徽章的图形来源
- [Myers diff 算法](https://en.wikipedia.org/wiki/Diff_algorithm)：托管行级 diff 的算法出处
