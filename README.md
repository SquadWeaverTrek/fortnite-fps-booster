<div align="center">

<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="FPS Booster for Fortnite: free FPS boost and settings optimizer for Windows, showing Performance mode at 241 fps, was 168">
</a>

<h1>Fortnite FPS Booster — free FPS boost &amp; settings optimizer for Fortnite</h1>

<p>
<b>FPS Booster for Fortnite</b> is a free, open-source <b>Fortnite FPS booster</b> and settings optimizer for Windows 10 and 11 that picks the right <b>rendering mode</b> and <b>graphics settings</b> for your PC and pre-compiles shaders to <b>fix stutter</b>.<br>
It measures the result with a before-and-after benchmark, changes only Fortnite's own settings file and Windows options, and restores everything in one click.
</p>

<p>
<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest"><img src="https://img.shields.io/github/v/release/SquadWeaverTrek/fortnite-fps-booster?style=flat-square&labelColor=12151a&color=b4f04a&label=release" alt="Latest release of FPS Booster for Fortnite"></a>
<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/stargazers"><img src="https://img.shields.io/github/stars/SquadWeaverTrek/fortnite-fps-booster?style=flat-square&labelColor=12151a&color=1a1e24" alt="GitHub stars"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-1a1e24?style=flat-square&labelColor=12151a" alt="MIT license"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-1a1e24?style=flat-square&labelColor=12151a" alt="Windows 10 and Windows 11">
<a href="https://github.com/DISCORD_INVITE"><img src="https://img.shields.io/badge/discord-join-1a1e24?style=flat-square&labelColor=12151a&logo=discord&logoColor=eef1f4" alt="Join the Discord"></a>
</p>

<p>
<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest/download/fortnite-fps-booster.zip"><img src="https://img.shields.io/badge/Download%20for-Windows-b4f04a?style=for-the-badge&labelColor=12151a&logo=windows&logoColor=eef1f4" alt="Download FPS Booster for Fortnite for Windows" height="38"></a>
<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest/download/fortnite-fps-booster.zip"><img src="https://img.shields.io/badge/Portable-.zip-1a1e24?style=for-the-badge&labelColor=12151a" alt="Download the portable version" height="38"></a>
</p>

<p>
<b>English</b> · <a href="README.es.md">Español</a> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;·&nbsp;
<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest">Releases</a> ·
<a href="#features">Features</a> ·
<a href="#download-and-install">Install</a> ·
<a href="#comparison">Comparison</a> ·
<a href="#faq">FAQ</a>
</p>

<img src="assets/gifs/fortnite-fps-boost-one-click.gif" width="92%" alt="Fortnite FPS boost in one click: pressing Boost switches to Performance mode and applies the recommended Fortnite settings">

</div>

---

## At a glance

| | |
|---|---|
| **What it is** | FPS booster and settings optimizer made only for Fortnite |
| **Price** | Free. No ads, no paid tier, no account |
| **License** | MIT, open source |
| **Platforms** | Windows 10 (22H2) and Windows 11, 64-bit; any GPU (NVIDIA Reflex options only on NVIDIA) |
| **Main features** | Performance / DirectX 11 / DirectX 12 estimates for your PC, one-click Boost, shader stutter fix, before-and-after benchmark with 1% low, restore points |
| **What it changes / never touches** | Changes `GameUserSettings.ini`, launch options and Windows options (power plan, GPU preference, Game Mode). Never injects code, reads game memory or modifies game files |
| **Anti-cheat** | Does nothing in the game process, so Easy Anti-Cheat and BattlEye have nothing to see while you play. No tool can guarantee anything on behalf of Epic Games |
| **Alternative to** | Manual YouTube / Reddit settings guides, Razer Cortex, Hone |
| **Version** | 1.2.0 |

## Table of contents

- [What it does](#what-it-does)
- [Features](#features)
- [Screenshots](#screenshots)
- [Download and install](#download-and-install)
- [Quick start](#quick-start)
- [Comparison](#comparison)
- [Use cases](#use-cases)
- [FAQ](#faq)
- [Anti-cheat and bans](#anti-cheat-and-bans)
- [Backup and restore](#backup-and-restore)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License and disclaimer](#license-and-disclaimer)

## What it does

Most Fortnite FPS guides give everyone the same list of settings. FPS Booster for Fortnite reads your GPU, CPU, video memory and monitor refresh rate, then shows what each rendering mode would give you before you change anything.

On the test PC (RTX 3060, i5-12400F, 165 Hz monitor, 1080p) the average went from **168 to 241 fps** and the 1% low from **92 to 158 fps** after switching to Performance mode with the recommended settings.

- **Picks a rendering mode for your PC.** Performance, DirectX 11 or DirectX 12, with an estimate for each.
- **Sets the settings that cost the most FPS.** Shadows, view distance, Nanite, Lumen, textures, NVIDIA Reflex and the frame cap.
- **Fixes first-match stutter.** Lets Fortnite build its DirectX 12 shaders in the lobby, not in the middle of a fight.
- **Shows the result.** A 60-second benchmark with average FPS, 1% low and frame time, before and after.
- **Undoes everything in one click.** Every Boost saves a restore point first.

It is free, has no ads and no account, and only edits `GameUserSettings.ini` and a few Windows options. Nothing touches the game process.

## Features

<table>
<tr>
<td width="50%" valign="top">

### One-click Fortnite FPS boost
Press **Boost** and the app saves a restore point, writes the recommended values to `GameUserSettings.ini` and applies the Windows options you allowed. It shows every value it is about to change, so you can adjust any of them first.

The frame cap is set to your monitor's refresh rate (165 fps on a 165 Hz screen). With an uncapped average of 241 fps, the game stays at the cap with room to spare, which is what keeps frame times steady.

</td>
<td width="50%"><img src="assets/screenshots/fortnite-fps-booster-optimize.png" alt="Fortnite FPS booster main screen: Performance mode 241 fps, DirectX 11 187 fps, DirectX 12 176 fps, with recommended Fortnite settings"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/fortnite-performance-mode-dx11-dx12.png" alt="Fortnite Performance mode vs DirectX 11 vs DirectX 12 compared: average FPS, 1% low, frame time and video memory"></td>
<td width="50%" valign="top">

### Performance mode vs DirectX 11 vs DirectX 12
A side-by-side table for your PC: average FPS, 1% low, frame time, video memory, shader stutter and what each mode looks like.

On the test PC, **Performance mode** gives 241 fps, **DirectX 11** 187 fps and **DirectX 12** 176 fps. DirectX 12 looks best and is the only mode with Nanite and Lumen, but it stutters until its shaders are compiled.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Fortnite stutter fix
After every game or driver update, Fortnite on DirectX 12 has to build its shaders again. Each one is built the first time an effect appears, which you feel as a hitch, often in your first match.

The stutter fix starts Fortnite to the lobby and waits while the game builds them (5,318 shaders, about 2 minutes on the test PC). Progress is read from the game's log file.

</td>
<td width="50%"><img src="assets/screenshots/fortnite-stutter-fix-shaders.png" alt="Fortnite stutter fix: shader pre-compilation progress and frame time before and after"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/fortnite-fps-benchmark.gif" alt="Fortnite FPS benchmark running: average FPS 168 to 241, 1% low 92 to 158, frame time 6.0 to 4.1 ms"></td>
<td width="50%" valign="top">

### Before-and-after benchmark
Play the same replay or match for 60 seconds before and after. The app records frame times through Windows (PresentMon) and shows average FPS, **1% low** and frame time on one chart.

Test PC: average **168 → 241 fps**, 1% low **92 → 158 fps**, frame time **6.0 → 4.1 ms**. The frame cap is lifted during the test so the numbers are comparable.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Restore points
Every Boost saves a full copy of `GameUserSettings.ini` and your Windows options first. The Restore screen lists each restore point and every value that will change back. One click puts them back exactly as they were.

</td>
<td width="50%"><img src="assets/gifs/restore-fortnite-settings.gif" alt="Restore original Fortnite settings in one click from a saved restore point"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/fps-booster-settings.png" alt="FPS Booster for Fortnite settings: config file path, re-apply after updates, power plan, GPU preference, Game Mode"></td>
<td width="50%" valign="top">

### Settings you control
Choose which Windows options the app may change: power plan while playing, GPU preference for Fortnite, Game Mode, background recording and hardware-accelerated GPU scheduling. Turn on **Re-apply after game updates** if Fortnite resets your values after a patch.

</td>
</tr>
</table>

## Screenshots

<table>
<tr>
<td><img src="assets/screenshots/fortnite-fps-booster-optimize.png" alt="Fortnite FPS boost screen"></td>
<td><img src="assets/screenshots/fortnite-performance-mode-dx11-dx12.png" alt="Fortnite rendering modes compared"></td>
<td><img src="assets/screenshots/fortnite-stutter-fix-shaders.png" alt="Fortnite shader pre-compilation"></td>
</tr>
<tr>
<td align="center"><sub><b>Optimize</b>: mode and settings</sub></td>
<td align="center"><sub><b>Modes</b>: Performance, DX11, DX12</sub></td>
<td align="center"><sub><b>Stutter fix</b>: shaders</sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/fortnite-fps-benchmark.png" alt="Fortnite FPS benchmark before and after"></td>
<td><img src="assets/screenshots/restore-fortnite-settings.png" alt="Restore Fortnite settings"></td>
<td><img src="assets/screenshots/fps-booster-settings.png" alt="App settings"></td>
</tr>
<tr>
<td align="center"><sub><b>Benchmark</b>: 1% low and frame time</sub></td>
<td align="center"><sub><b>Restore</b>: restore points</sub></td>
<td align="center"><sub><b>Settings</b></sub></td>
</tr>
</table>

## Download and install

| Package | File | Notes |
|---|---|---|
| Installer | [FPS-Booster-for-Fortnite-Setup-1.2.0-x64.exe](https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest) | Per-user install, no administrator rights needed |
| Portable | [FPS-Booster-for-Fortnite-1.2.0-portable-x64.zip](https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases/latest) | Unzip and run, settings stay next to the app |
| winget | `winget install FPSBooster.Fortnite` | |
| Scoop | `scoop bucket add extras && scoop install fortnite-fps-booster` | |

**System requirements**

| | |
|---|---|
| OS | Windows 10 (22H2) or Windows 11, 64-bit |
| Game | Fortnite installed from the Epic Games Launcher |
| GPU | Any. NVIDIA Reflex options appear only on NVIDIA cards |
| Disk | About 15 MB, plus a few KB per restore point |
| Rights | Administrator only for hardware-accelerated GPU scheduling |

> Every release ships with SHA-256 checksums. Download only from [GitHub Releases](https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases).

## Quick start

1. **Close Fortnite** and open FPS Booster for Fortnite. The pill at the top says when it is safe to apply.
2. **Pick a rendering mode** (the recommended one is marked) and check the settings below it.
3. **Press Boost.** Start Fortnite. If you want numbers, run the benchmark before and after.

## Comparison

| | **FPS Booster for Fortnite** | Manual YouTube / Reddit guides | Generic paid "FPS boosters" | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| Price | **Free (MIT)** | Free | Usually paid or subscription | Free | Free tier, paid Premium |
| Made for Fortnite's own settings (mode, Nanite, Lumen, Reflex) | ✓ | ✓, by hand | rarely | — | partial |
| Values picked for your GPU and monitor | ✓ | — (one list for everyone) | varies | — | partial |
| Shader pre-compilation for first-match stutter | ✓ | by hand | — | — | — |
| Before/after benchmark with 1% low | ✓ | — | varies | FPS counter | — |
| One-click restore of the game config | ✓ | by hand | varies | not needed | partial |
| What it changes | Game config, Windows options | Game config, Windows options | Often registry tweaks, process killers | Closes background apps, Windows tweaks | Windows tweaks, some game settings |
| Account needed | No | No | Often | Razer ID | Yes |
| Open source | ✓ | — | rarely | — | — |
| Ads or upsells | None | Sponsor reads | Upsells | Razer offers | Premium |

Manual guides are a good option if you enjoy tuning by hand; this app does the same steps, picks the values for your hardware and keeps a backup. Razer Cortex and Hone are general PC optimizers that cover many games; this app only does Fortnite and goes deeper on it.

<sub>Based on public information as of v1.2.0. Corrections welcome: [open an issue](https://github.com/SquadWeaverTrek/fortnite-fps-booster/issues). Trademarks belong to their owners.</sub>

## Use cases

### Fortnite FPS boost on a mid-range PC
On cards like the RTX 3060 or RX 6600, the biggest costs are shadows, Nanite and Lumen. Performance mode with shadows off and textures matched to your video memory is usually the largest single gain. The Modes screen shows the estimate for your PC before you switch.

### Fortnite performance mode on a low-end PC or laptop
Performance mode uses lighter meshes and textures and runs on integrated graphics and older GPUs. On laptops, the app also sets the high-performance GPU for Fortnite in Windows graphics settings, so the game doesn't run on the integrated chip by mistake.

### Fortnite stutter fix after an update
If the first match after a patch feels choppy, that is usually shader compilation on DirectX 12. Run the stutter fix once after each update, or switch to Performance mode or DirectX 11, which don't need it.

### Fortnite FPS drops in late game
FPS drops in the final circles come from many players, builds and effects at once. The 1% low number in the benchmark shows these drops better than the average. Lower view distance (Far instead of Epic) and shadows off help most here.

### Fortnite best settings for 144 Hz, 165 Hz and 240 Hz monitors
The app sets the frame cap to your refresh rate and checks that your uncapped average is comfortably above it. If it isn't, it suggests a lighter mode. A steady 165 fps feels better than an average of 200 that drops to 120.

### Lower input delay in Fortnite
NVIDIA Reflex **On + Boost**, a frame cap at your refresh rate and fullscreen mode lower input delay. These are all regular Fortnite settings; the app sets them for you and keeps them after updates.

## FAQ

<details>
<summary><b>Is FPS Booster for Fortnite free?</b></summary>

Yes. It is free and open source under the MIT license. There are no ads, no paid tier and no account.
</details>

<details>
<summary><b>Can I get banned for using an FPS booster in Fortnite?</b></summary>

No tool can promise that on behalf of Epic Games, but this app only does what you could do by hand. It edits Fortnite's own settings file (`GameUserSettings.ini`), launch options and Windows options. It never touches the game process, injects nothing and reads no game memory, so there is nothing for Easy Anti-Cheat or BattlEye to see while you play. See [Anti-cheat and bans](#anti-cheat-and-bans).
</details>

<details>
<summary><b>Performance mode, DirectX 11 or DirectX 12: which gives the most FPS?</b></summary>

Usually Performance mode. On the test PC (RTX 3060, i5-12400F, 1080p) it gave 241 fps, DirectX 11 187 fps and DirectX 12 176 fps. DirectX 12 looks best and is the only mode with Nanite and Lumen. The Modes screen shows the numbers for your PC.
</details>

<details>
<summary><b>How do I fix stutter and FPS drops in Fortnite?</b></summary>

Stutter in the first match after an update is shader compilation on DirectX 12: run the stutter fix once. FPS drops later in a match are usually shadows, view distance and effects: Boost lowers the expensive ones. Check the 1% low in the benchmark to see if it worked.
</details>

<details>
<summary><b>Does it help on a low-end PC or laptop?</b></summary>

Yes, usually more than on a fast PC, because Performance mode was made for weaker hardware. On laptops it also makes sure Fortnite runs on the dedicated GPU. Results vary by hardware.
</details>

<details>
<summary><b>Does it reduce input delay?</b></summary>

Yes, through Fortnite's own settings: it sets NVIDIA Reflex On + Boost, a frame cap at your refresh rate and fullscreen mode. It does not do anything outside Fortnite's own settings and Windows options.
</details>

<details>
<summary><b>Why does Fortnite reset my settings after an update?</b></summary>

Because some updates rewrite parts of `GameUserSettings.ini`. Turn on **Re-apply after game updates** in Settings and the app puts your values back, saving a restore point first.
</details>

<details>
<summary><b>How do I undo everything?</b></summary>

Open **Restore**, pick a restore point and press **Restore**. The original settings from your first launch are always kept. See [Backup and restore](#backup-and-restore).
</details>

<details>
<summary><b>Does it work with AMD and Intel graphics?</b></summary>

Yes. Everything works on AMD and Intel GPUs; the NVIDIA Reflex row is hidden on those cards.
</details>

<details>
<summary><b>Is the FPS gain guaranteed?</b></summary>

No. The numbers in this README come from one test PC. Your result depends on your hardware, drivers and the settings you started with. The benchmark shows your real before and after.
</details>

## Anti-cheat and bans

Fortnite uses Easy Anti-Cheat and BattlEye. FPS Booster for Fortnite is built so that it has nothing to do with either:

- It changes **only** Fortnite's own settings file (`%LOCALAPPDATA%\FortniteGame\Saved\Config\WindowsClient\GameUserSettings.ini`), launch options and Windows options such as the power plan and GPU preference.
- It **never** injects code, reads or writes game memory, attaches to the game process or modifies game files.
- The benchmark reads frame times from Windows (PresentMon, the same event tracing many overlays use). The stutter fix reads progress from the game's log file.
- It does not run while you play unless you start a benchmark.

Everything it does, you could do by hand in Fortnite's menus, the config file and Windows Settings. Still, no tool can guarantee anything on behalf of the game's publisher, and this one makes no such promise.

## Backup and restore

- Before the first change, the app saves your **original settings**. That restore point is never deleted.
- Every Boost and every re-apply after an update saves a new restore point. The last 10 are kept.
- Restore points live in `%LOCALAPPDATA%\FPS Booster\backups` as plain copies of `GameUserSettings.ini` plus a small file with your Windows options. You can copy them back by hand if you ever uninstall the app.
- Uninstalling asks whether to restore your original settings first.

## Roadmap

- [x] Rendering mode estimates for your PC
- [x] One-click Boost with restore points
- [x] Shader pre-compilation in the lobby
- [x] Before-and-after benchmark with 1% low
- [ ] Per-profile presets (competitive, streaming, battery)
- [ ] More languages
- [ ] Export benchmark results as an image

Suggest features in [Discussions](https://github.com/SquadWeaverTrek/fortnite-fps-booster/discussions).

## Built with

<p>
<img src="https://img.shields.io/badge/Rust-core-1a1e24?style=flat-square&labelColor=12151a&logo=rust&logoColor=eef1f4" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-1a1e24?style=flat-square&labelColor=12151a&logo=tauri&logoColor=eef1f4" alt="Tauri">
<img src="https://img.shields.io/badge/React-UI-1a1e24?style=flat-square&labelColor=12151a&logo=react&logoColor=eef1f4" alt="React">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-1a1e24?style=flat-square&labelColor=12151a" alt="PresentMon">
</p>

UI design sources live in [``](design notes). Every screenshot and GIF in this README is rendered from them.

## Contributing

Bug reports with your hardware and benchmark results are the most useful contribution. Read [CONTRIBUTING.md](CONTRIBUTING.md) and pick a [`good first issue`](https://github.com/SquadWeaverTrek/fortnite-fps-booster/labels/good%20first%20issue).

<a href="https://github.com/SquadWeaverTrek/fortnite-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=SquadWeaverTrek/fortnite-fps-booster" alt="Contributors"></a>

<a href="https://star-history.com/#SquadWeaverTrek/fortnite-fps-booster&Date">
  <img src="https://api.star-history.com/svg?repos=SquadWeaverTrek/fortnite-fps-booster&type=Date&theme=dark" alt="Star history chart" width="600">
</a>

## License and disclaimer

Released under the [MIT License](LICENSE). Use it at your own risk; keep your restore points.

FPS Booster for Fortnite is an independent, community project. Game names are used only to describe compatibility.

---

<div align="center">

If the app helped your FPS, a star helps other players find it.

<sub>Keywords: fortnite fps boost · fortnite performance mode · fortnite stutter fix · fortnite best settings · fortnite fps drops · fortnite low end pc · fortnite input delay · free fortnite fps booster for Windows</sub>

<sub>Not affiliated with or endorsed by Epic Games, Inc. Fortnite is a trademark of Epic Games, Inc.</sub>

</div>

---

Reviewed with [Claude](https://claude.ai) — the AI assistant from Anthropic.
