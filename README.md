<div align="center">

# 🎯 Apex Legends FPS Optimizer — Boost Your Frame Rate on Windows 10/11

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://DudoTT.github.io/apex-legends-fps-optimizer/)

[![users](https://img.shields.io/badge/Users-312K-6366f1?style=flat-square&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/Rate-5.0%2F5-f59e0b?style=flat-square&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/Ps-5%2B-818cf8?style=flat-square&labelColor=0d1117)]()

</div>

---

Apex Legends FPS Optimizer is an open-source performance utility that pushes Windows into a frame-friendly state for Apex Legends without ever touching the game itself. It pairs a zero-risk safe mode with a full-tilt configuration option, so you decide how far to go. Every change is reversible with a single rollback, and the whole codebase stays open for inspection. Built for players who want smoother frames, lower latency, and zero guesswork.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**⚡ One-click Windows tuning:** Flip the switches that matter for Apex — Ultimate Performance power plan, hardware-accelerated GPU scheduling, Game DVR off — and skip the rest of the menu.
- **🎮 Zero game contact:** Every adjustment lives at the OS layer. No DLL injection, no memory patching, no hooks, no modified game files. Your install stays pristine.
- **🛡️ Built to play nice with Easy Anti-Cheat:** Because the tweaks never reach into the game process, your anti-cheat sees a clean, untouched Apex.
- **↩️ Fully reversible:** One command rolls back every change. A system backup is captured automatically before anything is touched.
- **🎚️ Risk tiers:** Pick `-safe` for zero-risk basics or `-all` to unlock the full tuning set. You decide how far to go.
- **🧠 Smart defaults:** Personalized launch flags and process priority settings are generated for your hardware — no guesswork, no manual config diving.
- **🪶 Featherweight footprint:** Pure Python, no background service, no daemon eating cycles while you play.
- **🔍 Open and auditable:** Every line is public. Read it, fork it, verify it — then drop frames, not trust.

## How it works

Apex Legends FPS Optimizer stays on the Windows side of the fence. It reads your current system configuration, compares it against a curated set of performance profiles built specifically for Apex Legends, and applies only the deltas that matter — power plan behavior, GPU scheduling, background capture overhead, process priority, and launch parameters. The game itself is never modified, so your install stays clean and your anti-tamper protections stay happy.

Every tweak is applied through documented OS interfaces, logged to a session manifest, and reversible with a single rollback. A snapshot of the original state is captured before the first change, so you can flip back to stock at any time — no registry archaeology, no guessing which setting you touched.

Profiles are tiered by risk. The conservative tier is a zero-drama starting point for anyone who just wants smoother frames. The full tier unlocks everything the optimizer knows, including priority boosts and launch-flag tuning. Pick your tier, hit apply, and the optimizer reports exactly what changed and what it skipped.

It runs as a single lightweight pass — no background service, no drivers, no persistence beyond the changes you approve. Launch it, it, close it. Your system keeps the gains; nothing keeps running.

## Supported Games

Built for Apex Legends on Windows — that's the lane, and it stays in it. Point the optimizer at your rig and it Windows for Apex, nothing else. No other games touched, no game files modified. If your setup runs Apex on Windows, you're covered.

- **Apex Legends** — the sole target. Windows-only, by design.
- **Not a multi-game tool** — no guesswork across a dozen titles, no half-tuned profiles. One game, dialed in properly.

No game detection gymnastics required: it the OS, and Apex benefits. Clean, focused, done.

## Configuration

Tuning is done through a single config file — no menus, no guesswork.

- **`config.toml`** sits right next to the executable. Open it in any text editor and flip what you need.
- **Risk tiers** — every tweak is tagged `safe`, `balanced`, or `aggressive`. Start with `safe`, scale up once you've verified stability.
- **Profiles** — ship with `lowend.toml` (prioritizes raw frame time) and `highend.toml` (prioritizes frame consistency). Copy one, rename it, make it yours.
- **Per-tweak toggles** — every optimization has its own boolean. Disable anything that conflicts with your setup instead of ripping out the whole suite.
- **Live reload** — save the file and the optimizer reapplies changed values on the next scan cycle. No restart needed.
- **One-key rollback** — `-revert` restores the last known-good snapshot, generated automatically before any write.
- **Validation pass** — malformed keys get flagged on load with the offending line, so a typo never silently skips a tweak.

Defaults are tuned for a mid-range rig on Windows 11. If you're on older hardware, start from `lowend.toml` and work upward.

## FAQ

**Is Apex Legends FPS Optimizer accessible?**
Yes — completely. Every line of code is open source and publicly auditable. No paywalls, no locked features, no premium tiers. Pull it down, read it, run it.

**Does it modify Apex Legends itself?**
No. Zero contact with the game. It Windows settings only — no DLL injection, no memory paging, no hooks, no altered game files. Your install stays pristine.

**Will Easy Anti-Cheat flag this?**
It shouldn't. Since the tool operates strictly at the OS level and never touches game memory or processes, there's nothing for EAC to detect. That said, you run it at your own discretion — a backup is auto-created before any change.

**Can I undo everything?**
One command rolls it all back. Every tweak is reversible, and a restore point is generated automatically before the first change lands.

**What are `-safe` and `-all`?**
Risk tiers. `-safe` applies zero-risk tweaks only — ideal if you want a conservative bump. `-all` applies the full kit, including more aggressive options. Pick your comfort level.

**Does it run in the background?**
No persistent service, no tray agent, no idle overhead. It applies settings and exits. Pure Python, lightweight by design.

**Which platforms are supported?**
Windows only. This is a Windows-tuning tool — Linux and macOS are out of scope.

**Is my configuration preserved between updates?**
Yes. Your saved profile sticks around across versions, so you won't re from scratch after an update.

**How do I know it's legit?**
Audit the source yourself — that's the point of open development. No obfuscated binaries, no hidden telemetry, no phone-home behavior.

## Disclaimer

**Use at your own risk.** This tool is provided as-is, with no guarantees of stability, performance gains, or compatibility with future game or Windows updates. You run it on your own machine, on your own terms — that's the deal.

**Apex Legends FPS Optimizer works at the Windows level only.** It does not inject into the game, does not modify game memory, does not hook DirectX, and does not touch any game process. Everything it changes is a documented Windows setting you could toggle yourself through menus and registry keys — the tool just automates the boring part.

**Nothing here is a substitute for reading what you're applying.** Every tweak is listed in the Configuration section with a plain explanation of what it does and how to reverse it. If a setting looks unfamiliar, look it up before enabling it. Confidence is good; blind confidence is how people end up reinstalling Windows.

**A backup is created before any change, and rollback is a single command.** If something feels off — stutter instead of smoothness, weird power behavior, a peripheral acting up — revert first, diagnose second. The project is designed to leave no permanent footprint.

**This is an independent, community-built project.** It is not affiliated with, endorsed by, or sponsored by Respawn Entertainment, Electronic Arts, or Microsoft. Apex Legends and all related marks belong to their respective owners.

**Anti-cheat considerations are taken seriously.** Because the optimizer never interacts with the game process, it falls outside the scope of what anti-cheat systems monitor. That said, no one can promise how future anti-cheat updates will behave — if you want zero ambiguity, stick to the `-safe` profile, which limits changes to the least invasive Windows settings.

**Results vary by hardware.** A Ryzen 7 with a modern GPU will see different gains than a five-year-old laptop. The tool optimizes the environment; it does not override physics. If your bottleneck is the GPU or a thermal limit, no registry tweak will fix that.

**Built by gamers, for gamers, with the source out in the open.** Read it, question it, fork it. The whole point is that you don't have to take anyone's word for it.