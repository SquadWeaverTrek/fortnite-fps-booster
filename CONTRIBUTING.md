# Contributing to FPS Booster for Fortnite

Thanks for helping. The most useful contributions are bug reports and benchmark results from real hardware.

## Ways to contribute

| You are | You can |
|---|---|
| A player | Report bugs, share before/after benchmarks, vote on ideas in [Discussions](https://github.com/SquadWeaverTrek/fortnite-fps-booster/discussions) |
| A translator | Add or improve a locale in `locales/` and translate `README.<lang>.md` |
| A developer | Fix a [`good first issue`](https://github.com/SquadWeaverTrek/fortnite-fps-booster/labels/good%20first%20issue), improve the estimates, add GPU profiles |
| A designer | Improve the UI. Sources live in [``](design notes) |

## The one hard rule

The app may only change **Fortnite's own settings files, launch options and Windows options**.
Pull requests that inject code, read or write game memory, attach to the game process or modify game files will be closed. This keeps the app out of the way of Easy Anti-Cheat and BattlEye and keeps it honest: everything it does, a player could do by hand.

Every new change the app makes must be saved in a restore point first.

## Development setup

```bash
git clone https://github.com/SquadWeaverTrek/fortnite-fps-booster.git
cd fortnite-fps-booster
# toolchain: Rust stable, Node 20+, pnpm
pnpm install
pnpm tauri dev
```

## Pull request checklist

- [ ] One logical change per PR, linked to an issue (`Closes #123`)
- [ ] `pnpm lint` and `cargo test` pass
- [ ] If the change affects FPS, paste a before/after benchmark with your hardware
- [ ] UI changes include re-rendered screenshots (`python render.py .`, see `design notes`)
- [ ] User-facing changes are listed in `CHANGELOG.md` under **Unreleased**

## Benchmark reports

Please include: GPU, CPU, RAM, monitor refresh rate, resolution, driver version, rendering mode before and after, and the three numbers from the Benchmark screen (average FPS, 1% low, frame time).

## Code of conduct

Be kind and specific. No harassment, no promotion of cheats.
