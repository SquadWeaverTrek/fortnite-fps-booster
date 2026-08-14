<div align="center">

<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="FPS Booster for Fortnite：免费的 Windows 版 Fortnite FPS 提升与设置优化工具，图中性能模式为 241 fps，优化前为 168">
</a>

<h1>Fortnite FPS Booster — 免费的 Fortnite 帧数提升与设置优化工具</h1>

<p>
<b>FPS Booster for Fortnite</b> 是一款免费开源的 <b>Fortnite（堡垒之夜）FPS 提升工具</b>和设置优化工具，适用于 Windows 10 和 11。它会为你的电脑选择合适的<b>渲染模式</b>和<b>画面设置</b>，并提前编译着色器来<b>解决卡顿</b>。<br>
它用优化前后的基准测试来衡量效果，只修改 Fortnite 自己的设置文件和 Windows 选项，并且可以一键恢复所有更改。
</p>

<p>
<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest"><img src="https://img.shields.io/github/v/release/SquadWeaverTrek/fortnite-fps-booster?style=flat-square&labelColor=12151a&color=b4f04a&label=release" alt="FPS Booster for Fortnite 最新版本"></a>
<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/stargazers"><img src="https://img.shields.io/github/stars/SquadWeaverTrek/fortnite-fps-booster?style=flat-square&labelColor=12151a&color=1a1e24" alt="GitHub 星标"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1a1e24?style=flat-square&labelColor=12151a" alt="MIT 许可证"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-1a1e24?style=flat-square&labelColor=12151a" alt="支持 Windows 10 和 Windows 11">
<a href="https://github.com/DISCORD_INVITE"><img src="https://img.shields.io/badge/discord-join-1a1e24?style=flat-square&labelColor=12151a&logo=discord&logoColor=eef1f4" alt="加入 Discord"></a>
</p>

<p>
<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest/download/fortnite-fps-booster.zip"><img src="https://img.shields.io/badge/Download%20for-Windows-b4f04a?style=for-the-badge&labelColor=12151a&logo=windows&logoColor=eef1f4" alt="下载 Windows 版 FPS Booster for Fortnite" height="38"></a>
<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest/download/fortnite-fps-booster.zip"><img src="https://img.shields.io/badge/Portable-.zip-1a1e24?style=for-the-badge&labelColor=12151a" alt="下载便携版" height="38"></a>
</p>

<p>
<a href="README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <b>简体中文</b> · <a href="README.th.md">ไทย</a> &nbsp;·&nbsp;
<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest">版本发布</a> ·
<a href="#features">功能</a> ·
<a href="#download-and-install">安装</a> ·
<a href="#comparison">对比</a> ·
<a href="#faq">常见问题</a>
</p>

<img src="assets/gifs/fortnite-fps-boost-one-click.gif" width="92%" alt="一键提高 Fortnite FPS：点击 Boost 后切换到性能模式并应用推荐的 Fortnite 设置">

</div>

---

<a id="at-a-glance"></a>
## 概览

| | |
|---|---|
| **这是什么** | 专为 Fortnite 打造的 FPS 提升与设置优化工具 |
| **价格** | 免费。无广告、无付费版、无需注册账号 |
| **许可证** | MIT，开源 |
| **平台** | Windows 10（22H2）和 Windows 11，64 位；任意显卡均可（NVIDIA Reflex 选项仅限 NVIDIA 显卡） |
| **主要功能** | 针对你电脑的性能模式 / DirectX 11 / DirectX 12 帧数预估、一键 Boost、着色器卡顿修复、带 1% low 的优化前后基准测试、还原点 |
| **会修改什么 / 绝不触碰什么** | 修改 `GameUserSettings.ini`、启动参数和 Windows 选项（电源计划、显卡首选项、游戏模式）。绝不注入代码、不读取游戏内存、不修改游戏文件 |
| **反作弊** | 不在游戏进程中做任何事，因此你玩游戏时 Easy Anti-Cheat 和 BattlEye 没有任何可检测的东西。任何工具都无法代表 Epic Games 做出任何保证 |
| **可替代** | YouTube / Reddit 上的手动设置教程、Razer Cortex、Hone |
| **版本** | 1.0.0 |

<a id="table-of-contents"></a>
## 目录

- [它能做什么](#what-it-does)
- [功能](#features)
- [截图](#screenshots)
- [下载与安装](#download-and-install)
- [快速上手](#quick-start)
- [对比](#comparison)
- [使用场景](#use-cases)
- [常见问题](#faq)
- [反作弊与封号](#anti-cheat-and-bans)
- [备份与恢复](#backup-and-restore)
- [路线图](#roadmap)
- [参与贡献](#contributing)
- [许可证与免责声明](#license-and-disclaimer)

<a id="what-it-does"></a>
## 它能做什么

大多数 Fortnite 提高 FPS 的教程都给所有人同一套设置。FPS Booster for Fortnite 会读取你的显卡、CPU、显存和显示器刷新率，在你改动任何东西之前，先告诉你每种渲染模式能带来多少帧数。

在测试电脑上（RTX 3060、i5-12400F、165 Hz 显示器、1080p），切换到性能模式并使用推荐设置后，平均帧数从 **168 提高到 241 fps**，1% low 从 **92 提高到 158 fps**。

- **为你的电脑选择渲染模式。** 性能模式（Performance）、DirectX 11 或 DirectX 12，每种都给出帧数预估。
- **调整最吃帧数的设置。** 阴影、可视距离、Nanite、Lumen、纹理、NVIDIA Reflex 和帧数上限。
- **解决第一局卡顿。** 让 Fortnite 在大厅里就编译好 DirectX 12 着色器，而不是在交火时才编译。
- **用数据展示效果。** 60 秒基准测试，显示优化前后的平均 FPS、1% low 和帧生成时间。
- **一键撤销所有更改。** 每次 Boost 之前都会先保存一个还原点。

它免费、无广告、无需账号，只修改 `GameUserSettings.ini` 和少量 Windows 选项，不会触碰游戏进程。

<a id="features"></a>
## 功能

<table>
<tr>
<td width="50%" valign="top">

### 一键提高 Fortnite FPS
点击 **Boost**（一键优化），应用会先保存还原点，再把推荐值写入 `GameUserSettings.ini`，并应用你允许的 Windows 选项。它会列出即将修改的每一项数值，你可以先逐项调整。

帧数上限会设为显示器的刷新率（165 Hz 屏幕即 165 fps）。不限帧时平均有 241 fps，游戏就能稳稳跑在上限上并留有余量，这正是帧生成时间保持平稳的关键。

</td>
<td width="50%"><img src="assets/screenshots/fortnite-fps-booster-optimize.png" alt="Fortnite FPS 提升工具主界面：性能模式 241 fps、DirectX 11 187 fps、DirectX 12 176 fps，以及推荐的 Fortnite 设置"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/fortnite-performance-mode-dx11-dx12.png" alt="Fortnite 性能模式、DirectX 11 与 DirectX 12 对比：平均 FPS、1% low、帧生成时间和显存"></td>
<td width="50%" valign="top">

### 性能模式 vs DirectX 11 vs DirectX 12
针对你电脑的并排对比表：平均 FPS、1% low、帧生成时间、显存占用、着色器卡顿，以及每种模式的画面效果。

在测试电脑上，**性能模式**为 241 fps，**DirectX 11** 为 187 fps，**DirectX 12** 为 176 fps。DirectX 12 画面最好，也是唯一支持 Nanite 和 Lumen 的模式，但在着色器编译完成之前会出现卡顿。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Fortnite 卡顿修复
每次游戏或驱动更新后，DirectX 12 下的 Fortnite 都要重新编译着色器。每个着色器都在对应特效第一次出现时才编译，表现为画面突然一顿，往往发生在你的第一局。

卡顿修复功能会把 Fortnite 启动到大厅，等待游戏编译完着色器（测试电脑上共 5,318 个着色器，约 2 分钟）。进度从游戏的日志文件中读取。

</td>
<td width="50%"><img src="assets/screenshots/fortnite-stutter-fix-shaders.png" alt="Fortnite 卡顿修复：着色器预编译进度及优化前后的帧生成时间"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/fortnite-fps-benchmark.gif" alt="Fortnite FPS 基准测试运行中：平均 FPS 从 168 到 241，1% low 从 92 到 158，帧生成时间从 6.0 到 4.1 ms"></td>
<td width="50%" valign="top">

### 优化前后基准测试
在优化前后分别玩同一段回放或对局 60 秒。应用通过 Windows（PresentMon）记录帧生成时间，并在同一张图表中显示平均 FPS、**1% low** 和帧生成时间。

测试电脑：平均帧数 **168 → 241 fps**，1% low **92 → 158 fps**，帧生成时间 **6.0 → 4.1 ms**。测试期间会解除帧数上限，以便数据可比。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 还原点
每次 Boost 都会先完整备份 `GameUserSettings.ini` 和你的 Windows 选项。**Restore**（恢复）界面会列出每个还原点以及每一项将被改回的数值。一键即可原样恢复。

</td>
<td width="50%"><img src="assets/gifs/restore-fortnite-settings.gif" alt="从已保存的还原点一键恢复 Fortnite 原始设置"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/fps-booster-settings.png" alt="FPS Booster for Fortnite 设置界面：配置文件路径、更新后重新应用、电源计划、显卡首选项、游戏模式"></td>
<td width="50%" valign="top">

### 由你掌控的设置
自行选择应用可以修改哪些 Windows 选项：游戏时的电源计划、Fortnite 的显卡首选项、游戏模式、后台录制以及硬件加速 GPU 计划。如果 Fortnite 在补丁后重置了你的设置，打开 **Re-apply after game updates**（游戏更新后重新应用）即可。

</td>
</tr>
</table>

<a id="screenshots"></a>
## 截图

<table>
<tr>
<td><img src="assets/screenshots/fortnite-fps-booster-optimize.png" alt="Fortnite FPS 提升界面"></td>
<td><img src="assets/screenshots/fortnite-performance-mode-dx11-dx12.png" alt="Fortnite 渲染模式对比"></td>
<td><img src="assets/screenshots/fortnite-stutter-fix-shaders.png" alt="Fortnite 着色器预编译"></td>
</tr>
<tr>
<td align="center"><sub><b>Optimize</b>：模式与设置</sub></td>
<td align="center"><sub><b>Modes</b>：性能模式、DX11、DX12</sub></td>
<td align="center"><sub><b>Stutter fix</b>：着色器</sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/fortnite-fps-benchmark.png" alt="Fortnite FPS 优化前后基准测试"></td>
<td><img src="assets/screenshots/restore-fortnite-settings.png" alt="恢复 Fortnite 设置"></td>
<td><img src="assets/screenshots/fps-booster-settings.png" alt="应用设置"></td>
</tr>
<tr>
<td align="center"><sub><b>Benchmark</b>：1% low 与帧生成时间</sub></td>
<td align="center"><sub><b>Restore</b>：还原点</sub></td>
<td align="center"><sub><b>Settings</b>：设置</sub></td>
</tr>
</table>

<a id="download-and-install"></a>
## 下载与安装

| 安装包 | 文件 | 说明 |
|---|---|---|
| 安装版 | [FPS-Booster-for-Fortnite-Setup-1.0.0-x64.exe](https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest) | 按用户安装，无需管理员权限 |
| 便携版 | [FPS-Booster-for-Fortnite-1.0.0-portable-x64.zip](https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest) | 解压即用，设置保存在应用旁边 |
| winget | `winget install FPSBooster.Fortnite` | |
| Scoop | `scoop bucket add extras && scoop install fortnite-fps-booster` | |

**系统要求**

| | |
|---|---|
| 系统 | Windows 10（22H2）或 Windows 11，64 位 |
| 游戏 | 通过 Epic Games Launcher 安装的 Fortnite |
| 显卡 | 任意。NVIDIA Reflex 选项仅在 NVIDIA 显卡上显示 |
| 磁盘 | 约 15 MB，每个还原点另需几 KB |
| 权限 | 仅硬件加速 GPU 计划需要管理员权限 |

> 每个版本都附带 SHA-256 校验值。请只从 [GitHub Releases](https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases) 下载。

<a id="quick-start"></a>
## 快速上手

1. **关闭 Fortnite**，打开 FPS Booster for Fortnite。顶部的状态标签会提示何时可以安全应用。
2. **选择渲染模式**（推荐的模式已标出），并检查下方的设置。
3. **点击 Boost。** 启动 Fortnite。如果想看具体数据，可以在优化前后各跑一次基准测试。

<a id="comparison"></a>
## 对比

| | **FPS Booster for Fortnite** | YouTube / Reddit 手动教程 | 通用付费“FPS 加速器” | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| 价格 | **免费（MIT）** | 免费 | 通常付费或订阅制 | 免费 | 有免费版，Premium 付费 |
| 针对 Fortnite 自身设置（模式、Nanite、Lumen、Reflex） | ✓ | ✓，需手动 | 很少 | — | 部分 |
| 按你的显卡和显示器选择数值 | ✓ | —（所有人一套设置） | 不一定 | — | 部分 |
| 着色器预编译，解决第一局卡顿 | ✓ | 需手动 | — | — | — |
| 带 1% low 的优化前后基准测试 | ✓ | — | 不一定 | FPS 计数器 | — |
| 一键恢复游戏配置 | ✓ | 需手动 | 不一定 | 无需恢复 | 部分 |
| 修改内容 | 游戏配置、Windows 选项 | 游戏配置、Windows 选项 | 常见注册表修改、结束进程 | 关闭后台应用、Windows 调整 | Windows 调整、部分游戏设置 |
| 需要账号 | 否 | 否 | 经常需要 | Razer ID | 是 |
| 开源 | ✓ | — | 很少 | — | — |
| 广告或推销 | 无 | 赞助口播 | 推销升级 | Razer 优惠推广 | Premium |

如果你喜欢自己动手调设置，手动教程是不错的选择；这款应用做的是同样的步骤，但会按你的硬件选择数值，并保留备份。Razer Cortex 和 Hone 是覆盖多款游戏的通用电脑优化工具；这款应用只做 Fortnite，但做得更深入。

<sub>基于 v1.0.0 时的公开信息。欢迎指正：[提交 issue](https://github.com/SquadWeaverTrek/fortnite-fps-booster/issues)。商标归其各自所有者所有。</sub>

<a id="use-cases"></a>
## 使用场景

### 中端电脑提高 Fortnite FPS
在 RTX 3060 或 RX 6600 这类显卡上，最吃性能的是阴影、Nanite 和 Lumen。使用性能模式、关闭阴影并按显存大小匹配纹理质量，通常是提升最大的一步。切换之前，**Modes**（模式）界面会显示你电脑的帧数预估。

### 低配电脑或笔记本使用 Fortnite 性能模式
性能模式使用更轻量的模型和纹理，可以在集成显卡和老显卡上运行。在笔记本上，应用还会在 Windows 图形设置中为 Fortnite 指定高性能显卡，避免游戏误用集成显卡运行。

### 更新后 Fortnite 卡顿修复
如果补丁后的第一局感觉一卡一卡的，通常是 DirectX 12 正在编译着色器。每次更新后运行一次卡顿修复，或者切换到不需要编译的性能模式或 DirectX 11。

### Fortnite 决赛圈掉帧
决赛圈掉帧是因为同时出现大量玩家、建筑和特效。基准测试中的 1% low 比平均帧数更能反映这种掉帧。降低可视距离（用“远”代替“史诗”）和关闭阴影在这里最有效。

### 144 Hz、165 Hz 和 240 Hz 显示器的 Fortnite 最佳设置
应用会把帧数上限设为你的刷新率，并检查不限帧时的平均帧数是否明显高于这个值。如果达不到，它会建议更轻量的模式。稳定的 165 fps 比平均 200、却会掉到 120 的帧数玩起来更舒服。

### 降低 Fortnite 输入延迟
NVIDIA Reflex 设为 **On + Boost**（开启 + 加速）、帧数上限设为刷新率、使用全屏模式，都能降低输入延迟。这些都是 Fortnite 的常规设置；应用会替你设置好，并在更新后保持不变。

<a id="faq"></a>
## 常见问题

<details>
<summary><b>FPS Booster for Fortnite 免费吗？</b></summary>

免费。它基于 MIT 许可证免费开源，没有广告、没有付费版，也不需要账号。
</details>

<details>
<summary><b>在 Fortnite 里用 FPS 提升工具会被封号吗？</b></summary>

任何工具都无法代表 Epic Games 做出这种承诺，但这款应用只做你自己手动也能做的事。它修改 Fortnite 自己的设置文件（`GameUserSettings.ini`）、启动参数和 Windows 选项。它从不触碰游戏进程，不注入任何东西，也不读取游戏内存，因此你玩游戏时 Easy Anti-Cheat 和 BattlEye 没有任何可检测的东西。参见[反作弊与封号](#anti-cheat-and-bans)。
</details>

<details>
<summary><b>性能模式、DirectX 11 还是 DirectX 12：哪个帧数最高？</b></summary>

通常是性能模式。在测试电脑上（RTX 3060、i5-12400F、1080p），性能模式为 241 fps，DirectX 11 为 187 fps，DirectX 12 为 176 fps。DirectX 12 画面最好，也是唯一支持 Nanite 和 Lumen 的模式。**Modes**（模式）界面会显示你电脑上的具体数据。
</details>

<details>
<summary><b>怎么解决 Fortnite 卡顿和掉帧？</b></summary>

更新后第一局的卡顿是 DirectX 12 在编译着色器：运行一次卡顿修复即可。对局后期掉帧通常是阴影、可视距离和特效造成的：Boost 会调低这些最吃性能的设置。查看基准测试中的 1% low，就能知道是否有效。
</details>

<details>
<summary><b>低配电脑或笔记本有用吗？</b></summary>

有用，而且通常比高配电脑效果更明显，因为性能模式本来就是为较弱的硬件设计的。在笔记本上，它还会确保 Fortnite 使用独立显卡运行。实际效果因硬件而异。
</details>

<details>
<summary><b>能降低输入延迟吗？</b></summary>

能，通过 Fortnite 自身的设置实现：它会把 NVIDIA Reflex 设为 On + Boost、帧数上限设为刷新率，并使用全屏模式。除了 Fortnite 自身设置和 Windows 选项之外，它不做任何其他操作。
</details>

<details>
<summary><b>为什么 Fortnite 更新后会重置我的设置？</b></summary>

因为有些更新会重写 `GameUserSettings.ini` 的部分内容。在 Settings（设置）中打开 **Re-apply after game updates**，应用就会把你的数值改回来，并且会先保存一个还原点。
</details>

<details>
<summary><b>怎么撤销所有更改？</b></summary>

打开 **Restore**，选择一个还原点，然后点击 **Restore**。首次启动时的原始设置会一直保留。参见[备份与恢复](#backup-and-restore)。
</details>

<details>
<summary><b>支持 AMD 和 Intel 显卡吗？</b></summary>

支持。所有功能都可以在 AMD 和 Intel 显卡上使用；在这些显卡上，NVIDIA Reflex 这一行会被隐藏。
</details>

<details>
<summary><b>FPS 提升有保证吗？</b></summary>

没有保证。本 README 中的数据来自一台测试电脑。你的实际效果取决于你的硬件、驱动以及你原本的设置。基准测试会显示你真实的优化前后数据。
</details>

<a id="anti-cheat-and-bans"></a>
## 反作弊与封号

Fortnite 使用 Easy Anti-Cheat 和 BattlEye。FPS Booster for Fortnite 的设计就是与这两者都毫无关系：

- 它**只**修改 Fortnite 自己的设置文件（`%LOCALAPPDATA%\FortniteGame\Saved\Config\WindowsClient\GameUserSettings.ini`）、启动参数，以及电源计划、显卡首选项等 Windows 选项。
- 它**从不**注入代码、读写游戏内存、附加到游戏进程或修改游戏文件。
- 基准测试从 Windows 读取帧生成时间（PresentMon，与许多叠加层使用的是同一种事件跟踪）。卡顿修复从游戏的日志文件读取进度。
- 除非你启动基准测试，否则你玩游戏时它不会运行。

它做的每一件事，你都可以在 Fortnite 的菜单、配置文件和 Windows 设置中手动完成。尽管如此，任何工具都无法代表游戏发行商做出任何保证，本工具也不做这样的承诺。

<a id="backup-and-restore"></a>
## 备份与恢复

- 在第一次修改之前，应用会保存你的**原始设置**（Original settings）。这个还原点永远不会被删除。
- 每次 Boost 以及每次更新后的重新应用都会保存一个新的还原点，保留最近 10 个。
- 还原点存放在 `%LOCALAPPDATA%\FPS Booster\backups`，是 `GameUserSettings.ini` 的普通副本，外加一个记录你 Windows 选项的小文件。即使卸载了应用，你也可以手动把它们复制回去。
- 卸载时会先询问是否恢复你的原始设置。

<a id="roadmap"></a>
## 路线图

- [x] 针对你电脑的渲染模式帧数预估
- [x] 带还原点的一键 Boost
- [x] 在大厅中预编译着色器
- [x] 带 1% low 的优化前后基准测试
- [ ] 按场景的预设方案（竞技、直播、省电）
- [ ] 更多语言
- [ ] 将基准测试结果导出为图片

欢迎在 [Discussions](https://github.com/SquadWeaverTrek/fortnite-fps-booster/discussions) 中提出功能建议。

<a id="built-with"></a>
## 技术栈

<p>
<img src="https://img.shields.io/badge/Rust-core-1a1e24?style=flat-square&labelColor=12151a&logo=rust&logoColor=eef1f4" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-1a1e24?style=flat-square&labelColor=12151a&logo=tauri&logoColor=eef1f4" alt="Tauri">
<img src="https://img.shields.io/badge/React-UI-1a1e24?style=flat-square&labelColor=12151a&logo=react&logoColor=eef1f4" alt="React">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-1a1e24?style=flat-square&labelColor=12151a" alt="PresentMon">
</p>

界面设计源文件位于 [``](design notes)。本 README 中的所有截图和 GIF 都由这些源文件渲染生成。

<a id="contributing"></a>
## 参与贡献

附上你的硬件信息和基准测试结果的 Bug 报告是最有用的贡献。请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并挑选一个 [`good first issue`](https://github.com/SquadWeaverTrek/fortnite-fps-booster/labels/good%20first%20issue)。

<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=SquadWeaverTrek/fortnite-fps-booster" alt="贡献者"></a>

<a href="https://star-history.com/#SquadWeaverTrek/fortnite-fps-booster&Date">
  <img src="https://api.star-history.com/svg?repos=SquadWeaverTrek/fortnite-fps-booster&type=Date&theme=dark" alt="Star 增长趋势图" width="600">
</a>

<a id="license-and-disclaimer"></a>
## 许可证与免责声明

基于 [MIT 许可证](LICENSE)发布。使用风险自负；请保留好你的还原点。

FPS Booster for Fortnite 是一个独立的社区项目。游戏名称仅用于说明兼容性。

---

<div align="center">

如果这款应用帮你提高了 FPS，点个 Star 能让更多玩家找到它。

<sub>关键词：堡垒之夜 提高 FPS · Fortnite 帧数优化 · 堡垒之夜 性能模式 · 堡垒之夜 卡顿 解决 · 堡垒之夜 掉帧 · 堡垒之夜 最佳设置 · 堡垒之夜 低配电脑 · 堡垒之夜 输入延迟 · 免费开源 Fortnite FPS 优化工具 · fortnite fps boost · fortnite performance mode</sub>

<sub>与 Epic Games, Inc. 无关联，也未获得其认可或背书。Fortnite 是 Epic Games, Inc. 的商标。</sub>

</div>
