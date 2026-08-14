# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 1.0.x | Yes |
| < 1.0 | No |

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use [GitHub private vulnerability reporting](https://github.com/SquadWeaverTrek/fortnite-fps-booster/security/advisories/new).

We aim to acknowledge reports within **48 hours** and ship a fix for confirmed critical issues within **7 days**.

## Official downloads only

FPS Booster for Fortnite is distributed **only** through [GitHub Releases](https://github.com/SquadWeaverTrek/fortnite-fps-booster/releases), winget and Scoop.
Every release is published with SHA-256 checksums. "FPS boosters" re-uploaded to other sites, YouTube descriptions or Discord servers are a common way to spread malware.

## What the app can touch

By design the app only reads and writes:

- `%LOCALAPPDATA%\FortniteGame\Saved\Config\WindowsClient\GameUserSettings.ini`
- Fortnite launch options
- Windows options: power plan, per-app GPU preference, Game Mode, background recording, hardware-accelerated GPU scheduling
- Its own folder: `%APPDATA%\FPS Booster` and `%LOCALAPPDATA%\FPS Booster\backups`

It reads the Fortnite log file for shader progress and uses PresentMon (Windows event tracing) for frame times. It never attaches to the game process or reads game memory. If you find a code path that does anything outside this list, please report it as a vulnerability.

## Privacy

No telemetry. Crash reports are off by default and only sent if you turn them on. Update checks contact GitHub Releases only.
