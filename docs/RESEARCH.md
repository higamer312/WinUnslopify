# Windows Laptop Setup Assistant — Research Brief

**Date:** 30 December 2026
**Working name:** WinUnslopify (public name still to be chosen)
**Status:** Research only. No product code or design has been started.
**Follow-up report:** [PRODUCT_REPORT.md](PRODUCT_REPORT.md) — the seamless download plan, code-signing path, product scope and 8–9-week push plan.

Numbers such as GitHub stars and downloads are snapshots from late December 2026. They move quickly. Performance figures come from third-party tests unless stated otherwise.

---

## 1. Bottom line

- **Yes, this can be built and released publicly.** There is no general legal ban on a free, open-source Windows setup tool. The real barriers are trust, safety, code signing and testing on real laptops.
- **The optimization space is crowded.** [WinUtil](https://github.com/ChrisTitusTech/winutil) (~69k stars), [Win11Debloat](https://github.com/Raphire/Win11Debloat) (~67k), [Winhance](https://github.com/memstechtips/Winhance) (~16k stars; [2.6M+ downloads](https://winhance.net/)), [Wintoys](https://bogdan-patraucean.github.io/about/wintoys/), [Win11Op](https://github.com/Corn-Systems/win11op), [Sophia Script](https://github.com/farag2/Sophia-Script-for-Windows) and [privacy.sexy](https://github.com/undergroundwires/privacy.sexy) already cover debloating and tweaking. [UniGetUI](https://github.com/Devolutions/UniGetUI) and WinGet already cover app installation well.
- **Profiles are no longer a differentiator.** Winhance has configuration files and named profiles, Wintoys 3.0 has JSON profiles (paid add-on), Win11Op has `.w11profile` files, and Endstate has shareable manifests.
- **"Guided setup for non-technical people" is already being tried.** [AgenStart](https://github.com/EagleFox31/AgenStart) does "understand the PC, pick goals, approve a plan, install apps with WinGet". [Endstate](https://github.com/substrate-systems/endstate) restores apps and settings from one file. Neither does battery/hardware tuning or local AI setup, but they narrow the gap.
- **The remaining gap is real but narrow:** a genuinely non-technical, whole-laptop "first day" wizard that makes very few safe changes, explains them in plain words, handles battery health honestly, and optionally sets up private AI, OpenCode and Prism based on what the laptop can actually run.
- **Do not out-feature the incumbents.** They win on tweak count and community size. We should win on simplicity, honesty, reversibility and a small curated set of actions that a beginner can understand.
- **Local AI is worth offering, with hardware gates.** [Ollama](https://docs.ollama.com/windows) installs per user without admin and is practical for chat on 8 GB+ RAM (16 GB recommended). Local OpenCode needs a 64k context window. Our current estimate from third-party tests is that it is practical mainly on laptops with roughly 16 GB+ of video memory. Most laptop owners should use OpenCode with a cloud model instead.
- **Prism is confirmed:** [FortoGraphy/prism-download-manager](https://github.com/FortoGraphy/prism-download-manager), MIT, Tauri 2 + React + Rust. It is impressive and very young (created October 2026), has unsigned installers and an unproven maintenance record. It is a good catalog app and a design lesson, not a mature dependency.
- **Manufacturer "startup engines" should start as hand-offs, not automation.** Detect the brand, show the exact battery-health setting, open the official app, and explain it. Add automated charge limits only for specific models we can test. Hints from [G-Helper](https://github.com/seerge/g-helper) and [Lenovo Legion Toolkit](https://github.com/LenovoLegionToolkit-Team/LenovoLegionToolkit) show the automation is possible, but it is model-specific, partly GPL-licensed, and needs ongoing maintenance.
- **Recommended build:** a C# .NET 10 + WPF app with an unelevated interface and a small allowlisted elevated worker. Invited testers get a self-contained single EXE; public releases use a signed Velopack one-click installer. WinGet for installs; JSON recipes; local logs; explicit undo. Start with a low-risk "Setup Wizard" (v0.1), then add reversible tweaks and profiles (v0.2), verified manufacturer recipes (v0.3), and a read-only update and security checkup (v0.4). See [PRODUCT_REPORT.md](PRODUCT_REPORT.md) for the download, signing and roadmap details.
- **Next step is validation, not coding:** run the interviews, mockup tests, three-laptop checks and go/no-go gates in Section 8. If they pass, build the v0.1 Setup Wizard. If they fail, rework the idea or test a cheaper profile pack first.

---

## 2. Corrections and updates to the earlier notes

| Earlier assumption | What the research found |
|---|---|
| Winhance at `Kaminetbr/Winhance` | Current repo is `memstechtips/Winhance`; ~16k stars, 2.6M+ downloads, C# / WinUI 3. |
| Winhance is open source | It is **source-available** under PolyForm Shield 1.0.0. You may use it and consult with it, but you may not fork or rebrand it as a competing product. It is not OSI-approved open source. |
| Only WinUtil and Winhance matter | Win11Debloat is another giant: ~67k stars, MIT, PowerShell, 162 removable apps and 97 tweaks, with backups and undo. |
| Shareable profiles would be new | Winhance has config files and named profiles; Wintoys 3.0 has JSON profiles (paid Wintoys+); Win11Op has `.w11profile` files; Endstate has manifests. |
| Win11Op has reversible changes and shareable profiles | Confirmed. v1.7.0 (MIT, C# WinForms, self-contained) has per-tweak backups, `--undo`, `--dry-run`, `--require-restore-point`, and tweak profiles. It is now a serious reference for undo design. |
| Nobody does guided, beginner-friendly setup | AgenStart (proprietary, C# / Avalonia, v0.4.0) does hardware inventory, profiles, explainable app recommendations and approved WinGet installs. It does not do Windows tuning, battery, local AI or OpenCode. |
| OpenCode is `sst/opencode`, V1 config | OpenCode is now **V2** under `anomalyco/opencode` (MIT). Official docs list WinGet, npm and a desktop app. Ollama models are auto-discovered. Local models need a 64k context window. |
| Prism was only a UI reference | Prism is a real MIT project (`FortoGraphy/prism-download-manager`) with 32-connection downloads, resume, browser capture, video, torrents, Hugging Face downloads, MCP/CLI and a polished Tauri UI. Its WinGet package was added on 30 December 2026. |
| Jan is Apache-2.0 (or AGPL-3.0) | The repository `LICENSE` says Apache-2.0; some WinGet metadata lists AGPL-3.0. Check the exact release before bundling it. |

---

## 3. The market: who already does this

### 3.1 Landscape

| Project | What it is | Stack / license | Scale and status | Why it matters to us |
|---|---|---|---|---|
| **Winhance** | Broad Windows debloat, optimize, customize, app install, unattended setup and ISO builder | C# / WinUI 3; PolyForm Shield 1.0.0 (source-available) | ~16k stars; [2.6M+ downloads](https://winhance.net/); v26.12.20 (20 Dec 2026) | The closest "one-stop Windows configuration suite". Shows the value of explanation, backup and portable builds. Also shows how big and scary a full tweak tool becomes. |
| **WinUtil** (Chris Titus Tech) | PowerShell script with WPF window: apps, tweaks, repairs, update control, ISO creator, presets | PowerShell + WPF; MIT | ~69k stars; very active; large contributor base | The community giant. One-line launch, broad feature set and a large audience. Also shows the limits: admin terminal required, dense UI, regressions in the Tweaks tab. |
| **Win11Debloat** | PowerShell debloat/tweak script with GUI-style wizard, presets, backups, undo and config import/export | PowerShell; MIT | ~67k stars; [4.7M launcher downloads](https://win11debloat.dev/) | Proves that "conservative defaults + easy undo + one-line start" is what people want. Still a script, not a guided laptop setup. |
| **Win11Op** (Win11 Optimizer) | C# WinForms optimizer with live state detection, per-tweak backups, profiles, CLI dry-run and laptop-specific battery tweaks | C# / WinForms, .NET 10, self-contained; MIT | v1.7.0; created April 2026; 77 commits | Best example of undo/journal design and a hardware-aware preset (the Recommended preset drops tweaks that cost battery life on laptops). Still aimed at power users and includes aggressive tweaks. |
| **Wintoys** | Polished Microsoft Store app: uninstaller, services, optimizations, health, tweaks, AI components | WinUI 3; closed source; free + one-time paid Wintoys+ | v3.0 (Nov 2026) | The mainstream UX benchmark. Labels risky services, explains options, ships signed through the Store. Profiles are behind the paid add-on. |
| **PC Setup Utility** | USB-ready script for IT techs: remove Dell/HP/Lenovo bloatware, install standard apps, repair WinGet | PowerShell; MIT | v2.0 (Oct 2026) | Shows the value of dry-run, plain-text lists and narrow scope. Also shows how deep OEM bloatware lists go. |
| **G-Helper** | ASUS laptop control: performance modes, GPU modes, fan curves, charge limit, lights, BIOS/driver links | C# single EXE; GPL-3.0 | ~16.7k stars; [350k+ active users; 11.3M+ downloads](https://g-helper.com/) | The best model for a manufacturer module: a tiny app that asks the laptop's own firmware, instead of adding services. ASUS-only and firmware-dependent. |
| **Lenovo Legion Toolkit (LLT)** | Lenovo Legion/Legion Go/LOQ/IdeaPad Gaming/ThinkBook control: power modes, GPU modes, battery conservation, actions, CLI | C#; GPL-3.0 | Active; generations 2021–2026; 4,800+ commits | Shows that manufacturer control can be clean, fast, telemetry-free and automatable. Conservation mode is fixed (60% or 80%), not a slider. |
| **UniGetUI** | GUI over WinGet, Scoop, Chocolatey, Store and many other package managers; bulk install, updates, backups, CLI/IPC, portable | Compiled ahead of time (NativeAOT); MIT; maintained by Devolutions | Mature, very active | The app-installation problem is already solved. We should call WinGet (or UniGetUI-style UX) rather than rebuild a package manager. |
| **Endstate** | Capture installed apps and settings into one manifest; restore on a fresh PC; dry-run, verify and rollback | Go; Apache-2.0; CLI + separate free OSS desktop app; optional paid cloud | 576 commits; stable; Windows via WinGet, Linux/macOS via Nix | Closest thing to shareable setup profiles. Built for developers and power users; no hardware tuning, battery features or AI setup. |
| **AgenStart** | "Your Windows setup, reviewed before installation": hardware inventory, usage profiles, explainable app picks, approval, WinGet installs, reports | C# / .NET 10 + Avalonia; proprietary (all rights reserved) | v0.4.0 (22 Sep 2026); 503 commits; unsigned | **The closest direct competitor to the "guided setup" idea.** Only covers app recommendations and installation. Validates the flow and the language, and warns us that the pure app-setup wedge is being taken. |
| **Sophia Script** | 150+ PowerShell functions for fine-tuning Windows, with a restore function for every tweak | PowerShell; MIT | Active; available via WinGet, Scoop, Chocolatey | Shows the value of using documented methods and paired restore functions. CLI-first, for power users. |
| **privacy.sexy** | Web/desktop generator that builds a readable privacy/security script from selected tweaks | AGPL-3.0 | Active | Best transparency pattern: the user sees the exact script before running it. Too technical for our audience; AGPL means we should not copy code. |
| **AtlasOS / Tiny11** | Modified Windows images/playbooks for lower overhead | Mixed; community projects | Active | Not our model. They require reinstall and trade security/update/compatibility for speed, with no simple undo. |
| **Microsoft PC Manager** | Official free Store app: cleanup, boost, startup links, pop-up control, health check | Closed source; Microsoft | [4.6/5 on Microsoft Store](https://apps.microsoft.com/detail/9pm860492szd) | Microsoft already owns "simple cleanup" on Windows. We must be clearly different: onboarding, hardware-specific setup and honest local AI. |

### 3.2 Why the best projects are good

1. **Narrow promise, deep execution.** G-Helper does not try to be a Windows optimizer. It gives ASUS owners most of the same controls as Armoury Crate in one small EXE, with far less overhead. UniGetUI does package management in one place. People recommend tools that are clearly the best at one job.
2. **Reversibility with proof.** Win11Op saves every registry value, power setting, DNS server and firewall rule before changing it. Win11Debloat keeps `.reg` backups and can undo most changes. Winhance shows the exact key behind each toggle. Users trust tools that let them go back.
3. **Low-friction start.** One PowerShell line (WinUtil, Win11Debloat), a single EXE (G-Helper), a Store install (Wintoys) or a portable build (Winhance, UniGetUI). No account and no long setup.
4. **Plain language inside a technical tool.** Wintoys labels services as safe or risky and explains what stops working. Winhance and Win11Op show what each setting does. The successful tools try to make the user feel safe, even when the user is technical.
5. **Reusable setups.** Win11Op profiles, Winhance config files, Wintoys profiles and Endstate manifests all answer the same real pain: "I do not want to do this again on the next PC."
6. **Trust signals.** Open code, active issue responses, GitHub Actions builds and no ads or upsells. G-Helper and LLT are recommended over OEM bloat precisely because they are small, quiet and transparent.
7. **Honest hardware control beats fake optimization.** G-Helper calls ASUS firmware endpoints. LLT maps its modes to Windows Power Modes. They do not promise magic. Many "tweaks" have small or unproven effects; one third-party test of Win11Debloat found 85 of 95 tested tweaks changed something, which does not prove any performance or battery gain.

### 3.3 What is already taken

- **Raw tweak lists and debloat scripts.** Very crowded. WinUtil, Win11Debloat, Winhance, Win11Op, Sophia Script and privacy.sexy cover this, with huge communities.
- **App catalogs and bulk installation.** WinGet, UniGetUI, Winhance (203 programs), WinUtil and AgenStart.
- **Profiles and unattended setup.** Winhance (Unattend + WIMUtil), Win11Op profiles, Wintoys profiles, Endstate, UniGetUI export/import.
- **OEM-specific hardware control.** G-Helper for ASUS, LLT for Lenovo, Dell Power Manager / Command Power Manager, HP Power Manager, MSI Center. Each is deep and model-specific.
- **Beginner-friendly app selection.** AgenStart already does "inspect PC, pick goals, explain recommendations, approve, install".

### 3.4 Where the gap still is

- **One guided flow for the whole first-day setup, not just apps.** Detection → plain-language plan → safe actions → verification → undo, with no terminal and no raw settings by default.
- **Battery health and charging guidance across brands, done honestly.** A beginner-friendly app that reads the battery report, explains health, adjusts safe Windows power settings, and hands off the 80% charge limit to the correct OEM app. Nobody in the list above does this as a beginner-first flow.
- **Optional AI and developer starter kits with real hardware checks.** Install Ollama, a private chat UI, OpenCode and Prism only when the machine can run them, and show the size and limits before downloading.
- **A "de-slopification" stance with no paid tiers.** No ads, no telemetry, no fake boost score, no affiliate links, no paid profiles, no upsell. Wintoys' profiles are paid; Winhance's license blocks competing forks; WinUtil accepts a lot of trust with a one-line admin script.
- **A clear stance on Windows AI slop:** turn off unwanted suggestions and AI features where safe; add local AI only when the user asks for it. Put the user in control of both directions.

---

## 4. New ideas we investigated

### 4.1 Local AI and Ollama

**Verdict:** Feasible and worth offering, but as an optional, hardware-gated step. It should not be the default for every laptop.

**Ollama facts (December 2026)** ([Windows docs](https://docs.ollama.com/windows), [FAQ](https://docs.ollama.com/faq)):

- Windows 10 22H2 or newer; Windows 10 is out of security support since 14 October 2025, so target Windows 11.
- Installer runs per user and does **not** require administrator rights. Budget at least 4 GB for the app before any model.
- WinGet ID: `Ollama.Ollama`.
- Models live in `C:\Users\<name>\.ollama\models` by default. `OLLAMA_MODELS` moves them; the uninstaller may not remove models after that.
- It registers itself to start at login and serves an unauthenticated local API on `localhost:11434`. Keep it off the LAN.
- Software is MIT. Model weights have separate licenses.
- Local prompts stay local, but Ollama also offers cloud models that send data to Ollama's servers. Filter these out for a strict local profile.

**Easiest chat front-ends:**

| App | License | Notes |
|---|---|---|
| **Jan** | Apache-2.0 per repo LICENSE (some package metadata says AGPL-3.0; verify before bundling) | Easiest chat-only experience: install, it downloads a default model, chat. Hub labels models as fits / may be slow / won't fit. Web search is on by default and uses an outside service; disable it for offline use. |
| **Open WebUI Desktop** | AGPL-3.0 (desktop app); server edition has a branding clause since v0.6.6 | Native desktop app, no Docker or terminal; WinGet ID `OpenWebUI.OpenWebUI`. Good if we already use Ollama. Branding and license need review before bundling. |
| **AnythingLLM Desktop** | MIT core; optional paid Pro | Good document search and question answering; more onboarding steps than Jan or Open WebUI Desktop. |
| **LM Studio** | Proprietary freeware | Very polished, but not open source. Do not bundle without a legal review. |

**Hardware tiers (planning estimates; model sizes come from Ollama library pages and speeds from third-party measurements, not guarantees):**

| Laptop | Recommended for chat | Download | Realistic result |
|---|---|---|---|
| 8 GB RAM, no dGPU | Qwen3.5 2B | ~2.7–3.1 GB | Works on CPU, roughly 5–15 tokens/s on ordinary CPUs. Good for short drafts and summaries; weak at reasoning and coding. |
| 16 GB RAM, integrated GPU | Qwen3.5 4B | ~3.3–4.0 GB | The practical default for most modern laptops. Chat and light writing; slower on CPU-only or single-channel memory. |
| 16 GB RAM + 6–8 GB VRAM | Qwen3.5 4B, or Qwen3 8B / Qwen3.5 9B for short chats | ~4–7.6 GB | Comfortable 4B; 8–9B is the upper limit at 8 GB VRAM. Do not default to 12–14B. |
| 32 GB RAM + 12 GB VRAM | Gemma 4 12B | ~7.7–8.0 GB | Solid local writing assistant. |
| 16 GB VRAM | gpt-oss:20b | ~14 GB | Stronger general model, but little headroom at 64k context. |
| 24 GB VRAM | Qwen3.8 27B | ~18–19 GB | Good local coding class; still below the best cloud models. |

- Add room for context, Windows, the display and the app. A model that "fits" by download size can spill to CPU and get very slow.
- Disk is the quiet blocker: plan at least 15 GB free for a 4B-class setup and 25–40 GB for larger tiers. Default storage is the C: drive.
- Older CPUs without AVX2 may not run some front-ends. Check CPU features before offering local AI.

**OpenCode makes local AI much heavier.** Ollama's OpenCode guide says OpenCode needs a 64k+ context window. Ollama's default context is only about 4k below 24 GiB of VRAM, 32k from 24–48 GiB, and 256k above that. Third-party tests show a 2.5–4 GB model can take far more memory at 64k, and a 20B model can need about 15 GB at that window. Most student laptops cannot run a local coding agent well. Do not offer it on 8 GB machines, and do not make it the default on CPU-only machines.

**Practical recommendation:**

- Detect RAM, VRAM, free disk, CPU features and Windows version.
- Show one "Private AI chat" card only when the machine has at least 8 GB RAM (16 GB preferred) and enough disk. Show the model, download size and expected speed. Make it optional.
- Preferred stack if we also support OpenCode: **Ollama + Open WebUI Desktop** (one model store, one runtime). If the machine is only doing chat and Open WebUI proves rough, **Jan** is the lower-support fallback. Do not install both by default. Open WebUI Desktop is still young (v0.1.x in late 2026), so test it before making it the default.
- Pull a pinned model tag, not `latest`. Set context to 64k only for the OpenCode profile; do not raise it for every user.
- Filter out `:cloud` models and disable web search in the offline profile.
- Offer a clean uninstall: remove the app, optionally remove models and chat data, check the startup entry and port.

### 4.2 OpenCode

**What it is:** An open-source AI coding agent (MIT) that can read files, edit code and run commands. Now at V2 ([repo](https://github.com/anomalyco/opencode), with releases through v2.7.0 on 29 December 2026). It has a terminal UI, a **desktop app**, a web client and an SDK ([docs](https://opencode.ai/docs/)). It works with many cloud providers and local models.

**Windows install:**

- Official desktop installer for Windows x64 and ARM64 (the simplest route for non-technical users).
- WinGet: `winget install --id Anomaly.OpenCode --exact` (listed in current official docs; WinGet reviews can lag releases).
- npm: `npm install -g @opencode/cli` (needs Node.js).
- Standalone CLI ZIP binaries. The curl installer needs Bash, not PowerShell.
- x64 CPUs need SSE4.2 and POPCNT; "baseline" builds cover CPUs without AVX2.

**Local Ollama integration:**

- OpenCode 2 auto-discovers Ollama at `http://127.0.0.1:11434`. No API key or provider block is normally needed ([Ollama guide](https://docs.ollama.com/integrations/opencode)).
- Minimal config: `{"$schema":"https://opencode.ai/config.json","model":"ollama/qwen3:8b"}`.
- The model must support tool calling, and Ollama must serve 64k+ context. Set `OLLAMA_CONTEXT_LENGTH=64000` (or the equivalent) before relying on local tools, and verify with `ollama ps` that it is not split onto the CPU.
- Older V1 examples (`"provider"`, `"npm"`, `"options"`) are still common online. Do not copy them into a V2 setup.

**Reality check:**

- OpenCode Desktop + a cloud/free model is easy to install and works on ordinary laptops.
- Ollama + OpenCode is an **advanced** option. Our estimate from the 64k requirement and third-party tests: practical on 16 GB VRAM with `gpt-oss:20b` at 64k (tight), comfortable on 24 GB+ VRAM. On 8–16 GB RAM with integrated graphics, it is slow and often fails tool calls; do not present it as the normal path.
- Coding agents can edit files and run commands. Start them in a project folder, use approvals, and warn users before first use.

**Recommendation:** Offer OpenCode as an optional "Coding starter" card. Default to the desktop app. Offer local Ollama only when the hardware check passes, with a clear "experimental / needs 16 GB+ VRAM" label. Other laptops get "OpenCode with a cloud model" or "skip".

### 4.3 Prism Download Manager

**Identity:** [FortoGraphy/prism-download-manager](https://github.com/FortoGraphy/prism-download-manager), branded Prism Download Manager. MIT for its own code; bundled yt-dlp and ffmpeg keep their own licenses.

**Why it is notable:**

- Tauri 2 shell, React UI, Rust engine (tokio, rustls). Small memory footprint compared with Electron.
- Up to 32 parallel connections, dynamic splitting, per-host connection learning, crash-safe resume with size/ETag/Last-Modified checks.
- Browser capture (Chrome, Edge, Brave, Opera, Vivaldi, Helium, Firefox), yt-dlp video/audio, BitTorrent and magnet links, queues/scheduler, site grabber.
- Hugging Face model downloads with SHA-256 verification, an optional local MCP server and CLI for AI agents, and "Prism Send" over local Wi-Fi.
- No ads, no account, no telemetry. Polished modern UI.

**Caveats:**

- Very young: repo created 15 October 2026; around 4,700 stars by mid-December 2026 (third-party snapshot); v1.4.5 on 29 December 2026. One named author (Jan Sechovec / FortoGraphy); long-term maintenance is unproven.
- Installers are **not code-signed**, so SmartScreen warnings are expected.
- A security advisory (fixed in v1.2.8) involved site cookies/HTTP credentials being retained across a redirect.
- Benchmarks are self-published and not independent. The "up to 15× faster" claim applies only to servers that throttle each connection.
- No Windows ARM build. The WinGet package `FortoGraphy.Prism` was added on 30 December 2026, so users may need `winget source update` first.

**What to learn from it:**

- A very small project can ship a polished, cross-platform app in under three months.
- A clear identity (free IDM alternative, local-first, no ads/account) plus a broad but coherent feature set gets attention.
- Agent-friendly features (CLI, MCP, model downloads) are a real differentiator in 2026.
- Polish without signing and security maturity creates trust problems. We should plan code signing and a security process from the start.

**Use in our app:** Include Prism as an optional item in the "Downloads" category (with the same "free and open source" label as other catalog apps). Do not make it a core dependency. Check Windows ARM compatibility before showing it.

---

## 5. Manufacturer engines and battery

### 5.1 What is realistic

There is no universal Windows API for "stop charging at 80%". Each brand implements it differently, and often only on some models. The same is true for fan curves and thermal modes.

A good framework is a four-level capability ladder:

| Level | Scope | Examples | When |
|---|---|---|---|
| **Tier 0 — Universal Windows** | Battery report, Windows power mode, Energy Saver, screen/sleep timers, startup list, installed apps, WinGet installs | `powercfg /batteryreport`, Windows Settings, WinGet | v0.1 |
| **Tier 1 — OEM hand-off** | Detect brand, name the right official app and setting, open it, explain it step by step | Lenovo Vantage, MyASUS, Dell Power Manager, HP Support Assistant, Surface app, AcerSense, MSI Center | v0.1 |
| **Tier 2 — Verified model recipes** | Automate a small number of actions we tested on hardware we own, with backup/undo | e.g. open LLT CLI feature if LLT is already installed; Dell Command PowerShell Provider on supported business models | v0.3, after testing |
| **Tier 3 — Deep hardware control** | Fan curves, GPU modes, power limits, RGB, undervolting | G-Helper, LLT, OEM tools | Not our v1; partner or link out |

### 5.2 Brand notes

| Brand | Charge limit and tools | Automation notes | Our route |
|---|---|---|---|
| **Lenovo** | Vantage has adjustable thresholds on some ThinkPads; Conservation Mode on Legion/Yoga/LOQ keeps the battery around 75–80% (LLT says 60% on 2021 and earlier, 80% on 2022+). LLT supports Legion, Legion Go, LOQ, IdeaPad Gaming, ThinkBook and Lenovo Slim. | LLT has `llt.exe` CLI (feature get/set) and does not need admin for CLI, but the app must run in the background and CLI must be enabled. Threshold is fixed by firmware. | **Link** to Vantage. **Partner** with LLT if it is already installed. Build a Tier 2 recipe only if we have a test laptop. |
| **ASUS** | MyASUS Battery Care is typically 80%; G-Helper offers charge limit, performance modes, GPU modes and fan curves. | G-Helper is a small remote control that asks ASUS firmware through the same interface as Armoury Crate. No official charge-limit CLI was verified. | **Link** to MyASUS. Mention G-Helper as an optional expert tool; do not bundle it. **No build** in v1. |
| **Dell** | Dell Power Manager / Dell Command Power Manager: Standard, ExpressCharge, Primarily AC, Adaptive, Custom (start/stop thresholds). | Dell Command PowerShell Provider exposes battery settings on supported business models. Consumer models vary. | **Build** a Tier 2 recipe for supported business models after a real-device test. **Link** consumers. |
| **HP** | Business notebooks: HP Battery Health Manager (BIOS-level; "Maximize my battery health" limits to 80%; "Let HP manage" is adaptive) and HP Power Manager. Consumer models are more limited. | Business BIOS/WMI/BIOS Configuration Utility (BCU) routes exist; consumer automation is not well documented. | **Link** to HP tools and BIOS guide. **Build** later only with a business test device. |
| **Microsoft Surface** | Smart Charging turns on automatically and limits to 80% after long AC use or heat. Battery Limit Mode caps at 50% (UEFI). Surface app exposes charging mode on selected models. | Smart Charging is automatic; little to automate. UEFI changes are for IT deployments. | **Link** to the Surface app. **No build.** |
| **Acer** | Optimized Battery Charging / Battery Charge Limit caps at 80% on many models via AcerSense, Care Center or ControlCenter. | Model and software generation vary. No official automation API verified. | **Link** to AcerSense or Care Center. **No build.** |
| **MSI** | MSI Center Battery Master: Balanced stops at 80%; Best for Battery charges 50–60%; AI Charger; custom limit on some models. | No verified automation API. | **Link** to MSI Center. **No build.** |

**Maintenance:** each Tier 2 recipe depends on an OEM app, firmware and Windows build. Plan to retest it after each Windows feature update (a few hours per recipe) and after each OEM app or BIOS update (1–2 days, estimate). Do not add a Tier 2 recipe without a test device we can keep.

### 5.3 What our app should do in v0.1

1. Run `powercfg /batteryreport` (works without admin in most cases; write the file to our app folder) and read design capacity, full charge capacity and cycle count where available. Show a plain estimate: "Your battery holds about 84% of its original capacity." Note that cycle count may be blank on some laptops.
2. Show safe Windows power settings: recommended power mode, screen/sleep timeouts on battery, Energy Saver threshold. Show current → new values, and let the user skip.
3. Detect the manufacturer and show an "Improve battery longevity" card:
   - Text: "Your Lenovo laptop can usually stop charging at about 80% in Lenovo Vantage. We will open the app and show you where."
   - Button: open the OEM app if installed, or link to the official page.
   - If we detect G-Helper or LLT is already installed, say so and offer to open it. Do not bundle or silently install them in v0.1.
4. Do **not** claim a guaranteed battery-life increase. Do **not** touch BIOS/UEFI, firmware, fan curves or battery drivers.

### 5.4 Build, borrow or wait?

Before building a new app, test the demand in cheaper ways.

| Option | Effort | What it proves | Main risk | Verdict |
|---|---|---|---|---|
| **Guide + landing page + clickable mockup** | 2–4 days | Whether non-technical users want this at all | Low; interest may not turn into use | Do first |
| **Profile pack for an existing tool** (Win11Op `.w11profile`, Endstate manifest, curated app list) | 3–5 days | Whether curated Student / Family / Developer setups are useful; reaches existing users | Limited by the host tool's UI and features; check its license | Do as a cheap demand test |
| **Thin WinGet app picker** | 1–2 weeks | App-selection demand only | Medium; AgenStart, UniGetUI and Winhance already cover it | Do not build alone |
| **New Setup Wizard v0.1** (recommended product) | 3–5 weeks after research | Whole guided setup, battery hand-off and AI cards | Medium–high: signing, support, real-hardware testing | Build only after the Section 8 gates pass |
| **Full optimizer or OEM engine** | Months | Deep tweaks and hardware control | High: security, QA, crowded market | Do not start here |

**Recommendation:** run the interviews and mockup first. If we want a quick artifact in parallel, make a Student profile pack for Win11Op or Endstate. Start the new app only if the gates pass.

---

## 6. What we should build

### 6.1 Product definition

> **A free, open-source, local-first setup wizard that turns a new Windows 11 laptop into a clean, safe, personalised computer in about 15 minutes — without a terminal.**

It is not a "Windows optimizer". It is the onboarding experience Microsoft does not provide, with a small set of safe, reversible actions and honest hand-offs.

**Principles (from the earlier notes, plus what the research adds):**

- Free, open source, no ads, no account, no telemetry by default, no subscriptions, no paid profiles.
- No registry cleaners, no fake scores, no "boost" button, no performance or battery guarantees.
- Never disable Defender, Windows Update, admin prompts (UAC), SmartScreen, firewall, virtualization-based security (VBS) or Secure Boot.
- No changes without a plain-language explanation and explicit approval.
- No remote scripts or downloaded code in profiles. Profiles contain only allowlisted recipe IDs and app IDs.
- No AI features turned on unless the user asks. No removal of AI features unless the user asks.
- Portable-friendly, easy to remove, and changes stay after the app is deleted.
- Show the receipts: source code, recipe definitions, logs, verification, undo.

### 6.2 The less technically demanding version: "Setup Wizard" v0.1

This is the version we should build first. It is much smaller and safer than a full optimizer, and it fits the "help non-technical people" goal.

**Four screens:**

1. **Your laptop.** Read-only scan. Show manufacturer and model, CPU, GPU and VRAM, RAM, storage and free space, Windows build, battery health, and the number of startup apps and installed apps. Say what is read and why. Do not read serial numbers, MAC addresses, browser history or files. Do not upload anything.
2. **What do you use it for?** Multi-select cards: Study, Work, Creative, Coding, Gaming, Everyday. Then pick priorities: Battery life, Balanced, Performance, Quiet, Privacy, Simplicity. Keep it to two short questions.
3. **Your plan.** A list of cards grouped by job. Each card has:
   - a plain title ("Make your battery last longer between classes"),
   - one sentence on why it is recommended for this laptop,
   - what will change, how big the download is, and whether it can be undone,
   - a checkbox, preselected only when it is safe and clearly useful,
   - a collapsed "Technical details" section for curious users.
   Suggested groups in v0.1:
   - **Battery:** battery health summary, power mode and timeouts, open the OEM battery app.
   - **Apps:** a small curated catalog (25–40 apps, not 200) with categories: Browser, PDF, Office, Media, Files, Downloads (Prism), Learning, Coding, Passwords, Creative, Gaming. Show license, free/paid/open-source status, and why a student or parent might want it. Skip anything already installed. Install through WinGet.
   - **Private AI:** optional, hardware-gated Ollama chat stack (see 4.1). Show model, size and speed expectation.
   - **Coding starter:** optional OpenCode desktop app; local Ollama model only on qualified hardware.
   - **Cleanup:** list startup apps with a button to open Windows Startup Settings; show preinstalled apps with explanations and links — no silent bulk removal in v0.1.
4. **Apply and finish.** One "Apply my plan" button. Prompt for admin only when an action needs it, and explain why. Show per-item progress, failures and verification. Then show a finish page with: what changed, what failed, how to undo, a link to the battery report, and "Restart Explorer" if needed. No automatic reboot.

**What v0.1 does not do:**

- No raw registry tweak list, no service disabling, no removal of built-in Microsoft Store app packages (AppX) for all users, no third-party OEM tool installation, no BIOS/firmware, no fan or GPU control, no registry cleaning, no "performance score", no local coding agent on low-end hardware, no community profile marketplace.

**Why this is "less technically demanding":**

- No terminal, no script to paste, no admin PowerShell.
- The default plan is small and preselected. The user can skip everything.
- Every card is phrased as a result ("starts faster", "less data shared"), not a registry key.
- Where we cannot do something safely, we open the official Windows or OEM screen instead of guessing.
- The app is a single download with a clear finish. It does not stay running in the background.

### 6.3 Later versions

- **v0.2 — Safe tweaks and profiles.** Add a small allowlist of reversible tweaks: advertising ID off, tips/suggestions off, Start recommendations off, Recall/Copilot off where present, visual effects, startup toggles with backup, battery saver tweaks. Use a Win11Op-style journal. Add JSON profile export/import with a strict schema: recipe IDs and app IDs only; no commands, URLs or scripts. Import shows a diff and skips unknown IDs.
- **v0.3 — Verified manufacturer recipes.** Add Tier 2 recipes only for models we tested, with read-back verification and undo. Health explainers (sleep and drain, battery trend, SSD summary) are described in [PRODUCT_REPORT.md](PRODUCT_REPORT.md) Section 3.3.
- **v0.4 — Update and security checkup, plus community profiles.** Add a read-only update and security checklist with deep links. After built-in profiles (Student, Developer, Family, Creative, Gaming) are stable, allow community profiles by pull request with review, version pinning and a clear "not verified on your exact model" warning. [PRODUCT_REPORT.md](PRODUCT_REPORT.md) is the newer source for roadmap versions and release order.
- **Not planned:** registry cleaner, Defender/Update/UAC/firewall toggles, BIOS updates, fan control, ISO builder, unattended Windows installation, benchmark scores.

### 6.4 Profiles

Use a small JSON format, stored in the repo and generated by the app. Profiles describe choices, not code.

```json
{
  "schema": 1,
  "name": "College Student Essentials",
  "for": "Windows 11",
  "apps": ["Mozilla.Firefox", "FortoGraphy.Prism", "VideoLAN.VLC"],
  "recipes": ["battery.timeouts.balanced", "power.mode.balanced"],
  "options": { "privateAi": "recommended" }
}
```

Rules: only allowlisted IDs; pinned app IDs; no remote executable content; ignore unknown items with a plain message; show what will change before applying; record the catalog version. If we later sign official profiles, verify signatures. For v0.1, use built-in profiles only.

### 6.5 Architecture and stack

**Recommendation:** C# .NET 10 (LTS) + WPF. The app binary is a self-contained single EXE. Invited testers get it directly; public releases wrap it in a signed Velopack one-click installer (see [PRODUCT_REPORT.md](PRODUCT_REPORT.md) Section 2.4). Start with Intel/AMD (x64); add ARM64 later.

| Option | Verdict |
|---|---|
| **C# .NET 10 + WPF** | Recommended. Full access to Win32/CIM/WinGet, mature, easy to split into unelevated UI and elevated worker, no MSIX (Windows app package format) needed, single-file publish, Fluent theme available. WPF is used by LLT; WinForms is used by G-Helper and Win11Op. |
| C# + WinUI 3 | Best native Windows 11 look (Winhance and Wintoys use it), but packaged MSIX (Windows app package format) and elevation are awkward, and unpackaged self-contained builds add moving parts. Choose only if matching the exact Windows look is a top priority. |
| Tauri 2 + React/Rust | Prism shows it can be fast and polished. Good if the team is web-first, but we would maintain Rust + JS and still write Windows helpers. Portable mode is not officially supported. |
| PowerShell + WPF | Fastest prototype, but execution policy, MOTW (the Mark of the Web flag on downloaded files), signing and UI testability make it a weak public GUI. Good for an internal helper or CLI, not the main product. |
| Python | Fastest CLI prototype, but PyInstaller one-file + admin is a bad combination and AV false positives are common. Avoid for the main app. |

**Runtime shape:**

- Main UI runs `asInvoker`. No blanket admin.
- `--worker` mode is the only elevated path, started when needed. It accepts an allowlisted operation ID and arguments, not arbitrary commands.
- Recipes live in versioned JSON in the repo. The code that performs each recipe is compiled in C#. Profiles only reference recipe IDs.
- Services: WinGet for installs; CIM/WMI (Windows hardware query interfaces) for hardware; `powercfg` for power and battery report; Settings deep links for things Windows already does well (startup apps, Windows Update, battery saver); `reg export` and explicit inverse writes only for allowlisted values.
- Before a run: `winget export` backup; attempt `Checkpoint-Computer` and report failure (System Protection may be off; Windows allows one restore point per 24 hours; virtualization-based security (VBS) and 60-day limits exist; do not treat restore points as per-run undo); record prior values.
- Journal and logs in `%LOCALAPPDATA%\<App>\runs\<timestamp>\`: plan, before/after values, command output, exit codes, verification results, undo status. No secrets. No cloud.
- Updates: GitHub Releases with signed builds. Public v0.1 uses Velopack for one-click install and signed in-app updates; no background service. Add to WinGet once the public installer is stable. Avoid Microsoft Store for v1 because required elevation is likely to be rejected.
- Do not build on Dev Home (discontinued May 2025) or use WinGet Configuration as the rollback engine. WinGet Configuration is useful for curated package/settings setup and `test` dry-runs, but it has no transactional rollback and had a DSC (Desired State Configuration) 3.3 compatibility break in December 2026.

### 6.6 Rough effort

These are planning ranges for one developer working regularly with AI help, not commitments.

| Stage | Rough effort |
|---|---|
| User interviews + 3-laptop AI/OpenCode tests + mockups | 1–2 weeks |
| v0.1 Setup Wizard (scan, plan, app install, battery report, AI card, report) | 3–5 weeks |
| Code signing setup, GitHub Actions, VM + hardware testing, docs | 1–2 weeks |
| v0.2 safe reversible tweaks + profiles | 2–4 weeks |
| v0.4 update and security checkup + reviewed community profiles | 4–8 weeks (estimate) |
| Tier 2 manufacturer recipe for one owned model | 2–4 weeks per model (first recipe) |
| Ongoing QA for each Tier 2 recipe | A few hours per Windows feature update; 1–2 days when the OEM app or BIOS changes (estimate) |
| Public beta with signed builds and support docs | 4–8 weeks after v0.1 |

The earlier estimate of 1–2 months to a polished public beta still looks reasonable for v0.1. Multi-manufacturer deep support remains a 3–6+ month effort.

---

## 7. Trust, safety, and legal

### 7.1 Safety rules

**Never automate:**

- Registry cleaning or "invalid entry" deletion. Microsoft's support policy says registry cleaners are unsupported and can damage Windows.
- Defender, firewall, UAC, Smart App Control, virtualization-based security (VBS) / memory integrity, Secure Boot, tamper protection or security services.
- Windows Update pause/disable/service changes. At most, open Windows Update and show status.
- BIOS/UEFI/firmware flashing or BitLocker changes.
- Bulk removal of built-in Microsoft Store app packages (AppX) for all users, including Microsoft Store, Edge or WebView2. Microsoft says some removals are irreversible and Store removal is unsupported.

**Always do:**

- Plain-language plan first, apply second. Show exact changes, size, risk and undo path.
- Least privilege. UI unelevated; allowlisted elevated worker only.
- Per-run journal and explicit inverse operations. Back up the exact registry key, power setting, startup entry or package list before changing it.
- Verification by reading state back; "the command exited 0" is not success.
- Handle failure honestly: offline, cancelled UAC, package not found, pending reboot, protected resource.
- Test undo on disposable VMs and real laptops.
- Keep app installs to WinGet with normal hash checks. Never use `--ignore-security-hash` and do not auto-accept agreements silently.
- No telemetry. If we ever add optional diagnostics, it must be opt-in, local-first and easy to inspect.

### 7.2 Licenses and legal

- **Our license:** MIT is a good fit for the app and catalog, subject to dependency review. Include third-party notices.
- **Do not copy code from:**
  - Winhance — PolyForm Shield 1.0.0; competing forks/rebrands are prohibited.
  - G-Helper and LLT — GPL-3.0. Linking or reusing code can impose GPL obligations on our app. Study behavior; write independent modules.
  - privacy.sexy — AGPL-3.0.
  - AgenStart — proprietary; no permission to copy or reuse.
  - AtlasOS/Tiny11 — not our model; avoid code and branding.
- **Permissive references we can reuse with attribution:** WinUtil, Win11Debloat, Win11Op, PC Setup Utility, UniGetUI, Sophia Script, Prism, OpenCode, Ollama (MIT); Endstate (Apache-2.0); Jan (Apache-2.0 per repo LICENSE; verify package metadata). Still check every dependency and model license.
- **Trademarks:** Do not use Microsoft or OEM logos or imply endorsement. Say "works with Lenovo, ASUS, Dell, HP..." only as a factual compatibility statement. Do not call the app "Microsoft Windows Optimizer".
- **Installer sources:** Use WinGet and official publisher pages. Do not redistribute proprietary OEM utilities, installers without permission, or modified Windows images. Do not bypass licensing or security checks.
- **Model weights:** Each model has its own license (for example Apache-2.0 for Qwen3.5 and Gemma 4; Meta community license for Llama). Pin exact tags and recheck before recommending or redistributing.

### 7.3 Code signing and releases

- **SmartScreen is the first real user test.** A new unsigned installer will show "Windows protected your PC". That is a major conversion and trust problem for a non-technical audience.
- **Options:**
  - **SignPath Foundation:** free for qualifying open-source projects, but discretionary. Requires an OSI-approved open-source license for all parts, an active project already released in the form to be signed, documented policies, and manual approval for each release. The certificate is issued to SignPath Foundation, and executable downloads need a verifiable reputation.
  - **Azure Artifact Signing (formerly Trusted Signing):** Basic plan about $9.99/month for 5,000 signatures. Identity validation takes days. Organizations in the USA, Canada, EU and UK; individual developers only in the USA and Canada. Verify in the Azure portal.
  - **OV certificate:** typically $150–300/year plus identity validation and a hardware token or cloud key storage.
  - **EV certificate:** $400+/year. Since 2024, EV no longer gives an instant SmartScreen bypass.
- **Plan:** choose one publisher identity before the first public release. Keep the beta invitation-only while a free SignPath Foundation application is pending; if approved, SignPath Foundation is the publisher for public releases. Otherwise start public releases with Azure Artifact Signing or an OV certificate and keep that identity. Do not switch identities after public launch, because reputation does not carry across certificates. Expect SmartScreen warnings at first. The full sequence is in [PRODUCT_REPORT.md](PRODUCT_REPORT.md) Section 2.5.
- **Verifiable releases:** enable GitHub immutable releases and build provenance attestations (`actions/attest`). Publish SHA-256 checksums too, but remember they only prove integrity if the release itself is trusted.
- **Build in public:** GitHub Actions from the tagged source, no untracked binaries, branch protection, dependency review, a SECURITY.md and a clear threat model. An admin utility is a high-value target.

---

## 8. What to test before writing production code

Each experiment has a pass gate. If a gate fails, fix the wording or scope first. Do not write production code around a failed assumption.

| # | Experiment | What to measure | Pass gate | If it fails |
|---|---|---|---|---|
| 1 | **User interviews** (5–10 non-technical people: student, parent, switcher) | Do they understand the promise? Which cards matter? What scares them? | At least 4 of 5 explain 3 core cards in their own words; at least 3 of 5 say they would use it | Rework positioning and wording; consider stopping or narrowing |
| 2 | **Landing page and clickable mockup** | Task completion, trust, confusion; compare "Make your battery last longer" with "Configure AC/DC power settings" | At least 4 of 5 finish a plan without help in 10 minutes or less; no one expects magic speed-ups | Simplify the plan; remove cards that confuse |
| 3 | **Three real laptops:** the Lenovo Yoga we already set up, an ASUS/Dell if available, and a laptop with a dGPU | Local AI tokens/s, RAM/VRAM and disk use; whether OpenCode with 64k context is usable; Ollama + Open WebUI Desktop vs Jan | App installs and undo pass on all 3; at least one local chat setup gives useful answers at acceptable speed (our target: 8+ tokens/s and answers a student would use) | Hide local AI on tiers that fail; hide local OpenCode; keep the cloud path |
| 4 | **OEM battery hand-offs** | Is the named app and setting present and accurate on each laptop? Can we open it reliably? | Correct app and setting instructions on every tested laptop; no invented features | Fix the text; keep Tier 1 only; no automation without a test device |
| 5 | **WinGet on clean Windows 11 Home and Pro VMs** | Install, skip-if-installed, failure and uninstall paths; new IDs `FortoGraphy.Prism`, `Anomaly.OpenCode`, `Ollama.Ollama`, `OpenWebUI.OpenWebUI`; ARM64 | 100% of the default catalog installs or skips correctly; failures show a reason; rollback list is accurate | Cut or replace failing packages |
| 6 | **Undo and restore** | System Protection on/off, 24-hour restore-point limit, reg export/import, power setting rollback, app cleanup | Every reversible action can be undone on a fresh VM and on the Yoga; a failed restore point is reported, not hidden | Cut any action without a reliable inverse |
| 7 | **Signing path** | SignPath eligibility, or Azure Artifact Signing/OV country, identity and cost | One signing route confirmed and funded before any public release | Invitation-only beta only; do not announce public downloads |
| 8 | **Name and trademark check** | Public name, domain, GitHub org, confusingly similar tools | No blocking conflict; name, domain and handle reserved | Choose another name |

**Stop rule:** if gates 1 and 2 fail after two rounds, do not build the app. Test a profile pack or guide instead. "WinUnslopify" can stay as the repo name, but it is long and negative for a mainstream audience.

---

## 9. Open decisions

- **Scope of the first release:** recommended: the v0.1 Setup Wizard only, and only if the Section 8 gates pass. No raw tweak engine.
- **Local AI default:** Ollama + Open WebUI Desktop (one runtime, OpenCode-ready) or Jan (simpler chat-only). Test both on real laptops before choosing.
- **Target hardware:** which 2–3 physical laptops can we use for testing? Without at least one ASUS/Dell/HP machine, keep manufacturer recipes at Tier 1.
- **Code signing route and budget:** choose one publisher identity before public launch. Free route: invitation-only beta while applying to SignPath Foundation. Paid route: Azure Artifact Signing or an OV certificate from the first public release. See [PRODUCT_REPORT.md](PRODUCT_REPORT.md) Section 2.5.
- **Public name:** keep "WinUnslopify" or choose a shorter product name.
- **Windows 10:** recommend targeting Windows 11 only and showing a clear warning to Windows 10 users, because security support ended in October 2025.

---

## 10. Sources

**Competitors and market**

- **Winhance** — [repo](https://github.com/memstechtips/Winhance) · [license](https://github.com/memstechtips/Winhance/blob/main/LICENSE.txt) · [site and downloads](https://winhance.net/) · [v26.12.20 release](https://github.com/memstechtips/Winhance/releases/tag/v26.12.20) · [feature coverage, GIGAZINE (4 Dec 2026)](https://gigazine.net/gsc_news/en/20261204-winhance) · [star snapshot](https://gitstars.io/repo/github/memstechtips/Winhance)
- **WinUtil** — [repo](https://github.com/ChrisTitusTech/winutil) · [docs](https://winutil.christitus.com/) · [known issues](https://winutil.christitus.com/knownissues) · [Tweaks tab regression report](https://github.com/ChrisTitusTech/winutil/issues/5288) · [star snapshot](https://gitstars.io/repo/github/ChrisTitusTech/winutil)
- **Win11Debloat** — [repo](https://github.com/Raphire/Win11Debloat) · [site](https://win11debloat.raphi.re/) · [third-party test notes and launcher downloads](https://win11debloat.dev/) · [star snapshot](https://gitstars.io/repo/github/Raphire/Win11Debloat)
- **Win11Op** — [repo and README](https://github.com/Corn-Systems/win11op)
- **Wintoys** — [v3.0 developer post](https://bogdan-patraucean.github.io/about/wintoys/blogs/wintoys-3.0.html) · [Neowin (Nov 2026)](https://www.neowin.net/news/near-5-star-rated-windows-11-customization-app-wintoys-now-lets-you-save-massive-ram/) · [UpdateStar review](https://news.updatestar.com/post/wintoys-3-0-review-profiles-policy-sync-and-leaner-windows)
- **PC Setup Utility** — [repo and README](https://github.com/davidlamma/pc-setup-utility)
- **G-Helper** — [repo](https://github.com/seerge/g-helper) · [site and usage numbers](https://g-helper.com/) · [how it works](https://g-helper.com/how-g-helper-works) · [star snapshot](https://gitstars.io/repo/github/seerge/g-helper)
- **Lenovo Legion Toolkit** — [repo and README](https://github.com/LenovoLegionToolkit-Team/LenovoLegionToolkit)
- **UniGetUI** — [repo and README](https://github.com/Devolutions/UniGetUI)
- **Endstate** — [repo and README](https://github.com/substrate-systems/endstate)
- **AgenStart** — [repo and README](https://github.com/EagleFox31/AgenStart)
- **Sophia Script** — [repo and README](https://github.com/farag2/Sophia-Script-for-Windows)
- **privacy.sexy** — [repo](https://github.com/undergroundwires/privacy.sexy)
- **AtlasOS and Tiny11** — [Atlas security FAQ](https://docs.atlasos.net/faq/general-faq/atlas-and-security) · [Atlas analysis](https://blog.gridinsoft.com/atlasos-safety) · [Tiny11 analysis](https://blog.gridinsoft.com/tiny11-safety)
- **Microsoft PC Manager** — [product page](https://pcmanager.microsoft.com/en-us) · [Microsoft Store listing](https://apps.microsoft.com/detail/9pm860492szd)

**Local AI and OpenCode**

- **Ollama** — [Windows docs](https://docs.ollama.com/windows) · [FAQ](https://docs.ollama.com/faq) · [GPU support](https://docs.ollama.com/gpu) · [context length](https://docs.ollama.com/context-length) · [OpenCode guide](https://docs.ollama.com/integrations/opencode) · [license](https://github.com/ollama/ollama/blob/main/LICENSE) · [model library](https://ollama.com/library)
- **Local AI speed examples (third-party)** — [small model on a laptop CPU](https://www.secondtalent.com/resources/run-small-language-model-on-laptop-without-gpu) · [Iris Xe and Vega iGPU tests](https://www.bigiron.cc/guides/old-business-laptop-igpus-for-local-llms-iris-xe-and-vega-via-vulkan) · [Qwen3.5 4B benchmark](https://llm-bench.io/models/qwen3-5-4b) · [RTX 4050 laptop benchmark](https://khadim.tech/llm-benchmarks/gpus/rtx-4050-laptop)
- **Jan** — [quickstart](https://docs.jan.ai/desktop/quickstart) · [Windows install](https://docs.jan.ai/desktop/install/windows) · [repo license](https://github.com/janhq/jan/blob/main/LICENSE)
- **Open WebUI** — [license](https://docs.openwebui.com/license) · [desktop releases](https://github.com/open-webui/desktop/releases/latest) · [WinGet package metadata](https://github.com/microsoft/winget-pkgs/blob/master/manifests/o/OpenWebUI/OpenWebUI/0.0.15/OpenWebUI.OpenWebUI.locale.en-US.yaml)
- **LM Studio** — [system requirements](https://lmstudio.ai/docs/app/system-requirements) · [terms](https://lmstudio.ai/terms)
- **OpenCode** — [repo](https://github.com/anomalyco/opencode) · [docs and install](https://opencode.ai/docs/) · [models](https://opencode.ai/docs/models) · [providers](https://opencode.ai/docs/providers)
- **OpenCode + local context (third-party)** — [OllamaLab](https://ollamalab.com/posts/opencode-local-ollama-model) · [Everpod](https://everpod.ai/guides/opencode-ollama) · [Aventail](https://aventail.co.uk/guides/opencode-ollama)

**Prism**

- [Repo and README](https://github.com/FortoGraphy/prism-download-manager) · [site](https://prismdl.site/) · [v1.4.5 release](https://github.com/FortoGraphy/prism-download-manager/releases/tag/v1.4.5) · [star snapshot, DevTrends (15 Dec 2026)](https://devtrends.ru/rust/fortography-prism-download-manager)
- [WinGet package commit (30 Dec 2026)](https://github.com/microsoft/winget-pkgs/commit/42e864c5cc718c5ee5da9b113da03565ebb116a0) · [security advisory](https://github.com/FortoGraphy/prism-download-manager/security/advisories/GHSA-gxhj-w822-gjmv)

**Manufacturers and battery**

- **Microsoft battery report and care** — [powercfg options](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options) · [caring for your battery](https://support.microsoft.com/en-us/windows/experience/power-battery/caring-for-your-battery-in-windows)
- **Lenovo** — [battery guidance](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/solutions/ht509084) · [Legion Toolkit](https://github.com/LenovoLegionToolkit-Team/LenovoLegionToolkit)
- **ASUS** — [G-Helper: how it works](https://g-helper.com/how-g-helper-works) · [G-Helper repo](https://github.com/seerge/g-helper)
- **Dell** — [battery settings guide](https://www.dell.com/support/kbdoc/en-us/000123091/how-to-improve-the-performance-of-a-dell-laptop-battery) · [Dell Command PowerShell Provider battery settings](https://www.dell.com/support/manuals/en-ws/dell-command-powershell-provider-v1.0/dcpp_ug-v1/using-the-advancebatterychargeconfiguration-feature)
- **HP** — [Battery Health Manager](https://support.hp.com/us-en/document/ish_4449597-3519507-16) · [HP Power Manager](https://support.hp.com/us-en/document/ish_5180936-5180983-16)
- **Microsoft Surface** — [Smart Charging](https://support.microsoft.com/en-us/surface/battery/smart-charging-on-surface) · [Battery Limit](https://learn.microsoft.com/en-us/surface/battery-limit) · [caring for your Surface battery](https://support.microsoft.com/en-us/surface/battery/caring-for-your-surface-battery)
- **Acer** — [Battery Charge Limit](https://community.acer.com/en/kb/articles/19027-battery-charge-limit-function-on-acer-notebooks) · [Optimized Battery Charging in AcerSense](https://community.acer.com/en/en/kb/articles/17933-how-to-manage-optimized-battery-charging-in-acersense)
- **MSI** — [laptop battery and Battery Master](https://www.msi.com/support/technical_details/NB_Laptop_Battery)

**Build, signing, safety**

- **WinGet** — [configure](https://learn.microsoft.com/en-us/windows/package-manager/winget/configure) · [export](https://learn.microsoft.com/en-us/windows/package-manager/winget/export) · [import](https://learn.microsoft.com/en-us/windows/package-manager/winget/import) · [install options](https://learn.microsoft.com/en-us/windows/package-manager/winget/install)
- **Dev Home discontinued** — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/dev-home)
- **Restore points** — [Checkpoint-Computer](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/checkpoint-computer) · [System Protection](https://support.microsoft.com/en-us/windows/experience/backup-recovery/system-protection) · [Restoring the System (VBS limits)](https://learn.microsoft.com/en-us/windows/win32/sr/restoring-the-system)
- **AppX removal guidance** — [Microsoft Learn](https://learn.microsoft.com/en-us/troubleshoot/windows-client/shell-experience/modern-inbox-store-apps-troubleshooting-guidance)
- **Registry cleaner policy** — [Microsoft Support](https://support.microsoft.com/en-us/topic/microsoft-support-policy-for-the-use-of-registry-cleaning-utilities-0485f4df-9520-3691-2461-7b0fd54e8b3a)
- **Defender tamper protection** — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/tamper-protection)
- **UAC and administrator guidance** — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/secbp/running-with-administrator-privileges)
- **Windows 10 end of support** — [Microsoft Support](https://support.microsoft.com/en-us/windows/deployment/updates-lifecycle/windows-10-support-has-ended-on-october-14-2025)
- **Code signing** — [options and costs](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options) · [SmartScreen reputation](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) · [SignPath terms](https://signpath.org/terms.html) · [Azure Artifact Signing SKUs](https://learn.microsoft.com/en-us/azure/artifact-signing/how-to-change-sku)
- **GitHub release integrity** — [immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases)
