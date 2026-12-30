# WinUnslopify — Easy Download and Product Direction

**Date:** 30 December 2026
**Status:** Follow-up research and product report. No product code or final design exists yet.
**Companion:** [RESEARCH.md](RESEARCH.md) — market, local AI, OpenCode, Prism, battery/OEM details, safety rules and validation gates.

Figures marked "estimate" are planning guesses. Prices and program rules change. Check the linked pages before you pay or apply.

---

## 1. Bottom line

- **Make the download one click and one file.** A private beta can be a self-contained single EXE: no installer, no .NET download, no account, and no admin prompt to open it. For the first public release, wrap the same app in a signed Velopack one-click installer. That adds a Start Menu shortcut, an uninstall entry and safe in-app updates, still with no admin to install.
- **Signing is the real barrier, not the download button.** No certificate stops the first SmartScreen warning today. Unsigned files start with zero trust for every new version. Sign every public release with the same identity. Apply for free SignPath Foundation signing after the project has a real public release and reputation. Fallbacks are Azure Artifact Signing (about $9.99/month, but individual eligibility is limited to the USA and Canada) or an OV certificate ($150–300/year). Do not buy an EV certificate for SmartScreen.
- **Do not ask for admin at launch.** The app opens read-only. It explains a short plan. It asks for admin once, when the user clicks Apply.
- **Keep trust simple and visible.** No `irm ... | iex` as the main download. No MSIX or Store package in v0.1. No telemetry. Show the hash, the source, the build record and the undo path. Add WinGet only after the public installer is stable.
- **The product is "the first day and the ongoing care of a Windows laptop."** Guided setup opens the door. Battery and power care, plain-language health checks and honest hand-offs keep the user. It is not a bigger tweak list.
- **Push the project by going deeper on laptops, not wider on tweaks.** Use the 30-day plan in Section 5. Build v0.1 only if the validation gates pass.

---

## 2. The seamless download-to-finish path

### 2.1 Target user journey

| Step | What the user does | What we give them | Rule |
|---|---|---|---|
| 0. Find | Opens the repo page or website | One clear promise and one main button: "Download for Windows 11 (64-bit)" | No account, no newsletter wall, no "choose edition" |
| 1. Download | One click | The latest release file from GitHub Releases. The page shows version, date, size and SHA-256 fingerprint | No ad pages, no third-party mirrors |
| 2. Open | Double-clicks the file | Private beta: one portable EXE. Public release: one-click Setup.exe | No .NET runtime prompt. No admin to open |
| 3. Scan | Waits a few seconds | A read-only summary: laptop model, CPU, memory, storage, battery health, Windows build | No serial numbers, MAC addresses, browser data or files. Nothing leaves the laptop |
| 4. Choose | Picks use cases and reviews cards | A short plan in plain words. Each card says what changes, how big the download is and how to undo it | Safe items only are preselected. Everything can be skipped |
| 5. Apply | Clicks "Apply my plan" | A Windows admin prompt (UAC) once, only if an action needs it, plus progress per item | Explain why admin is needed at that moment |
| 6. Finish | Reads the report | What changed, what did not, what failed, how to undo, and a link to the battery report | No automatic restart. No background service left running |
| 7. Update | Installs the next version | Private beta: a clear update link. Public release: in-app update through the signed installer | Never install an unsigned update |

**Goal:** a non-technical person can go from the landing page to a finished plan without help in 10 minutes or less. That is a test target, not a measured result yet.

### 2.2 The download page: short checklist

- **One main button.** Secondary links can go to release notes, source code and the undo guide. Do not make the user pick a file.
- **Show the facts next to the button:** version, date, size, SHA-256 fingerprint, "Windows 11 · 64-bit", "No .NET download", "No account", "No telemetry", and the license.
- **Show how to check the file.** Example command in PowerShell: `Get-FileHash .\WinUnslopify.exe -Algorithm SHA256`. Compare the result with the hash on the release page. Explain that the hash is a file fingerprint: it changes if anyone changes the file.
- **Prepare the user for SmartScreen before they see it.** SmartScreen is the Windows warning that checks whether a downloaded app is known and trusted. On the unsigned beta, tell testers: "Microsoft may show 'Windows protected your PC' because this is a new, unsigned app. Check the file name and fingerprint. Continue only if they match." On signed releases, show the publisher name. Never tell users to turn SmartScreen off.
- **Prove where it came from.** Link the source code, the GitHub Actions build run, the release notes, `SECURITY.md`, `PRIVACY.md`, the license and the undo guide. Do not replace a release file after publishing it.
- **Keep the file name stable** so the "latest" link always works: `https://github.com/<owner>/<repo>/releases/latest/download/<file-name>.exe`.
- **Keep the primary path boring.** No download bundles, no ads, no affiliate links, no "download manager" of our own. Prism is an optional app in the catalog, not part of our download.

### 2.3 Why this path is needed

- **SmartScreen uses two trust signals:** the publisher (was the file signed, and by whom?) and the file hash (have many people downloaded this exact file without problems?). A new signed file can still show a warning. An unsigned file starts from zero for every new version. Reputation only carries over when every release uses the same signing identity. It can take several weeks and hundreds of clean installs from a wide audience. There is no manual submission for consumer reputation. ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation))
- **EV certificates no longer bypass SmartScreen.** That behavior ended in 2024. EV now follows the same path as other valid certificates and is not worth its higher price for this purpose. ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options))
- **Smart App Control is stricter than SmartScreen.** This Windows 11 feature can block unknown, unsigned apps by default. Apps signed with a trusted certificate can still run when Microsoft has no safety prediction. Signature checks apply to all executable files, not only files from the internet. ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/develop/smart-app-control/overview))
- **The tools people find easy to download use one file or one Store entry.** Winhance offers one installer with a portable option. UniGetUI points to the Microsoft Store first. G-Helper is one small EXE. Lenovo Legion Toolkit uses one installer. WinUtil and Win11Debloat are useful, but they start from an admin PowerShell command, which scares normal users and cannot be a WinGet installer. ([Winhance install docs](https://winhance.net/docs/getting-started/installation.html) · [UniGetUI install docs](https://docs.devolutions.net/unigetui/reference/installation) · [G-Helper](https://github.com/seerge/g-helper) · [Legion Toolkit](https://github.com/LenovoLegionToolkit-Team/LenovoLegionToolkit) · [WinUtil start guide](https://winutil.christitus.com/guides/getting-started))

### 2.4 Technical choices

| Choice | When to use it | Why |
|---|---|---|
| **Self-contained single-file WPF EXE** (`win-x64`) | Private beta and the core app binary | One file. No .NET runtime to install. No installer and no admin to run. It is large because the runtime and WPF are inside: budget tens of MB, roughly 60–90 MB for v0.1 (estimate; measure our build). WPF cannot be trimmed or compiled ahead-of-time, so do not try. ([single-file docs](https://learn.microsoft.com/en-us/dotnet/core/deploying/single-file/overview?tabs=cli) · [WPF trimming limits](https://learn.microsoft.com/en-us/dotnet/core/deploying/trimming/incompatibilities)) |
| **Velopack one-click Setup.exe** | First public release | A one-click installer with no wizard. It installs per user to `%LocalAppData%\{packId}` without admin, adds shortcuts and an uninstall entry, and supports delta updates (only the changed parts download) and GitHub Releases. It is MIT licensed. ([installers](https://docs.velopack.io/packaging/installer) · [delta updates](https://docs.velopack.io/packaging/deltas) · [repo](https://github.com/velopack/velopack)) |
| **Inno Setup** | Only if we need custom install steps later | It is a mature installer used by Legion Toolkit and can install per user without admin. It has no built-in updater or delta updates. ([privileges setting](https://jrsoftware.org/ishelp/topic_setup_privilegesrequired.htm)) |
| **MSIX / Microsoft Store** | Not in v0.1 or v0.2 | MSIX gives the app a restricted view of Windows. Apps that need elevation for part of their work have limits in the Store, and self-signed packages are blocked. Store MSIX would remove the SmartScreen warning, but our need for admin actions makes it a poor fit now. Revisit only if the app stops needing admin. ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)) |
| **`irm ... \| iex` remote script** | No | It trains users to run remote code in an admin PowerShell. WinGet does not allow scripts as installers. SignPath requires builds from source in a verifiable way. It is the worst trust signal for beginners. ([WinGet policies](https://github.com/microsoft/winget-pkgs/blob/master/doc/Policies.md) · [SignPath terms](https://signpath.org/terms.html)) |
| **In-app auto-update** | Public, signed builds only | Never let an unsigned app replace itself. Velopack can check, download and apply signed updates. Private beta testers download each new EXE by hand and check the hash. ([Velopack signing](https://docs.velopack.io/packaging/signing)) |

**Notes for the build:**

- Skip `PublishTrimmed` and Native AOT on WPF. They are not supported and will fail. ([Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/core/deploying/trimming/incompatibilities))
- Compression in single-file builds makes the file smaller but can slow startup and use more memory. Measure both builds before choosing.
- Keep settings, logs and reports in `%LOCALAPPDATA%\<Vendor>\<App>`, not in the install folder. With Velopack, files under `current\` are replaced on each update. ([Velopack preserved files](https://docs.velopack.io/integrating/preserved-files))
- Use named update channels (`stable`, `beta`). Do not mix them. Test an upgrade, a channel switch and an uninstall before launch. ([Velopack channels](https://docs.velopack.io/packaging/channels) · [switching channels](https://docs.velopack.io/integrating/switching-channels))
- The WPF app must call Velopack's startup hook before its own code. See the [WPF sample](https://github.com/velopack/velopack/blob/develop/samples/CSharpWpf/README.md).
- Old auto-update libraries are not worth adopting: Squirrel.Windows has had no release since 2020, and NetSparkle checks for updates but still needs our own installer and has no delta updates. ([Squirrel release history](https://github.com/Squirrel/Squirrel.Windows/releases) · [NetSparkle](https://github.com/NetSparkleUpdater/NetSparkle))

### 2.5 Signing plan

| Route | Cost | Fit for WinUnslopify | Watch out |
|---|---|---|---|
| **Unsigned** | Free | Private beta only | Strong SmartScreen warning. Smart App Control may block it. Zero trust for each new version. Never auto-update. ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)) |
| **SignPath Foundation** | Free for qualifying open projects | Best first target once the project has a real public release and some reputation | Strict rules: open-source license for all parts, no proprietary components, active and already released, manual approval for every release. The certificate is issued to SignPath Foundation, so it is shown as the publisher. The project must publish a "Code signing policy" section and a privacy policy. Acceptance is discretionary. ([terms](https://signpath.org/terms.html)) |
| **Azure Artifact Signing** (formerly Trusted Signing) | Basic plan about $9.99/month (5,000 signatures) | Good paid option if we are eligible | Organizations in the USA, Canada, EU and UK. Individual developers only in the USA and Canada. It needs a paid Azure subscription and identity checks. It still builds reputation over time. ([options and prices](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options) · [SKUs](https://learn.microsoft.com/en-us/azure/artifact-signing/how-to-change-sku) · [pricing](https://azure.microsoft.com/en-us/pricing/details/artifact-signing)) |
| **OV certificate** | $150–300/year | Fallback if Azure or SignPath does not fit | Identity checks and a hardware token or cloud key storage. Same SmartScreen path as Azure. ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)) |
| **EV certificate** | $400+/year | Not recommended | It no longer bypasses SmartScreen. Paying more for that reason is wasted. ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)) |
| **Self-signed certificate** | Free | Local development and test machines only | Normal users' PCs will block the app. ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)) |

**Signing rules:**

1. **Private beta:** unsigned single EXE. Put the SHA-256 on the release page. Tell testers about the warning and the hash check. Do not auto-update.
2. **First public release:** signed builds only. Apply to SignPath Foundation when the project is eligible and has a public release. In parallel, check Azure Artifact Signing eligibility or budget for an OV certificate. Do not plan to be unsigned in public.
3. **Use one identity for every release.** Reputation does not follow a certificate change. Do not edit a file after signing it.
4. **Sign inside the release workflow.** Keep keys and signing credentials in the build system's secret store. Never put keys in the repo, a file in this workspace, or a chat message.
5. **Hash after signing.** Generate `SHA256SUMS.txt` from the exact files that users will download. The same hash goes into the WinGet manifest.

### 2.6 WinGet and release checks

WinGet is Microsoft's built-in command-line installer. It is the right later channel for a stable desktop app, not for a private beta.

- **Submit after the public installer is stable.** A WinGet manifest is a few YAML files (version, default locale, installer) with the file URL and its SHA-256. Anyone with a GitHub account can open a pull request to [microsoft/winget-pkgs](https://github.com/microsoft/winget-pkgs); there is no fee and no publisher account. ([FirstContribution](https://github.com/microsoft/winget-pkgs/blob/master/doc/FirstContribution.md) · [Authoring](https://github.com/microsoft/winget-pkgs/blob/master/doc/Authoring.md))
- **Our installer must meet WinGet rules.** Scripts are not allowed as installers. The installer must finish without the user clicking through a wizard. That fits Velopack's Setup.exe, but test it against the validation pipeline first. ([WinGet policies](https://github.com/microsoft/winget-pkgs/blob/master/doc/Policies.md) · [Validation](https://github.com/microsoft/winget-pkgs/blob/master/doc/Validation.md))
- **Automate updates from the release workflow.** Use `wingetcreate new` for the first manifest and `wingetcreate update ... --submit` for later releases. WinGet's FAQ says merged changes usually publish within one hour after merge. ([winget-create](https://github.com/microsoft/winget-create) · [update guide](https://github.com/microsoft/winget-create/blob/main/doc/update.md) · [WinGet FAQ](https://github.com/microsoft/winget-pkgs/blob/master/doc/FAQ.md))
- **The user command should be simple:** `winget install --id <Publisher>.<App> -e --source winget`. Keep license agreements out of the manifest so users do not get an extra prompt. ([winget install](https://learn.microsoft.com/en-us/windows/package-manager/winget/install))
- **Only stable versions go to WinGet.** Testers use GitHub pre-releases.
- **Hash and scan checks happen again in WinGet's validation.** They may download and run the installer, check for system changes and scan for malware. Keep the installer honest and simple.

**Release checklist for every public build:**

1. Build from a version tag in GitHub Actions. Publish the source tag and build logs.
2. Run a smoke test of the published EXE on a clean Windows 11 Home and Pro virtual machine.
3. Sign the app and installer inside the workflow. Do not sign on a personal laptop by hand.
4. Generate the SHA-256 file after signing. Attach it to the release.
5. Enable GitHub immutable releases and build provenance attestations. Attestations are signed records that the files came from this repository's workflow. ([immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases) · [attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations) · [actions/attest](https://github.com/actions/attest))
6. Write release notes in plain words: what changed, known issues, size, hash, and how to undo. Do not replace a published file; release a new version.
7. Update the WinGet manifest after the release exists. Never point a manifest at a file that might change.
8. Optional: add a VirusTotal link as extra information. It is not proof of safety.

---

## 3. What WinUnslopify should be

### 3.1 One sentence and audience

> **WinUnslopify is a free, open-source, local-first app that sets up a new Windows 11 laptop and helps its owner keep it healthy — in plain words, with undo.**

It is not a "Windows optimizer".

- **Main audience:** non-technical laptop owners — students, parents, home users and small offices.
- **Second audience:** the family "tech person" who is asked to set up or fix everyone's laptop. Profiles and reports can help them later.
- **Not the target:** enthusiasts who already use G-Helper, Legion Toolkit, WinUtil, Winhance or Win11Op. They have strong tools. We should not try to beat them at tweak count.

**Why there is room:** the market is crowded, but each strong tool covers a slice. G-Helper and Legion Toolkit are deep for one brand. Winhance, Wintoys, WinUtil, Win11Debloat and Win11Op are broad Windows tweak tools. AgenStart guides app selection. Endstate restores apps and settings for power users. Microsoft PC Manager cleans up. None gives a normal laptop owner one safe, guided path from first boot to a healthy, understood laptop with honest battery hand-offs. See [RESEARCH.md](RESEARCH.md) Sections 3 and 6.

### 3.2 Product principles

- **Read broadly, write narrowly, hand off the dangerous parts.**
- **Explain first, ask, then act.** No change happens without a plain description and the user's approval.
- **Every change has a receipt and an undo.** Read the value back to confirm it. Show failures and say what they mean.
- **No magic.** No performance scores, no boost buttons, no promised speed-ups or battery gains.
- **Local first.** No account, no telemetry, no cloud by default. Data stays in the user's Windows profile.
- **No paid tiers, ads, affiliate links or upsells.**
- **Say "not supported on this model" rather than guess.**
- **Never touch security controls:** Defender, firewall, UAC, SmartScreen, Smart App Control, memory integrity (VBS), Secure Boot, Windows Update settings or Recall policy.
- **No kernel driver.** A kernel driver is low-level software with deep access to Windows. We will not ship one. ([Microsoft Defender alert for WinRing0](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/microsoft-defender-antivirus-alert-vulnerabledriver-winnt-winring0))
- **Do not stay running in the background.** The app does its job and closes.

### 3.3 What more we want: the five pillars

| Pillar | What the user gets | First version | Rules |
|---|---|---|---|
| **1. Guided first-day setup** | Laptop scan, two simple questions, a short plan, curated apps installed through WinGet, and a finish report | v0.1 | Safe cards only. No raw registry or service settings. No bulk removal of built-in Windows apps |
| **2. Battery and power care** | Battery health in plain words, safe Windows power settings, and a guided hand-off to the right maker (OEM) app for charge limits | v0.1 hand-off; verified recipes in v0.3 | No universal charge-limit API exists. Automate only on models we own and test, with read-back and undo |
| **3. Laptop health that explains** | Battery health over time, "what used my battery while asleep?", a short storage (SSD) health summary, startup impact, and a memory-test hand-off | v0.2–v0.3 | Use documented Windows data. No kernel driver. Do not show a scary dashboard; say what matters and what to do |
| **4. Update and security checkup** | A read-only checklist with buttons: Windows Update and optional drivers, the maker's update app, drive encryption recovery key, Windows Hello, firewall, Recall state | v0.3–v0.4 | Never change, flash or turn off security features. Open the official app or Windows Settings with an explanation |
| **5. Optional starter kits** | A small curated app catalog (with Prism under Downloads), private AI chat when the laptop can run it, and a coding starter with OpenCode | v0.1 basic cards | Opt-in only. Show download size, disk use and limits. No cloud models in a strict local profile. Hide tiers that fail our hardware tests |

**Profiles (v0.2+)** tie the pillars together. A profile saves choices, app IDs and recipe IDs only. It never contains commands, URLs or scripts. A user can review it, export it, and replay it on the next laptop. Built-in profiles first; shared profiles later, with review and version pinning.

**A few examples of the product in plain words:**

- **Battery:** "Your battery holds about 84% of its original capacity. You often use the laptop on mains power. On this Lenovo model, you can set the charge limit to 80% in Lenovo Vantage. We will open the app and show you where."
- **Sleep:** "Your laptop used 18% of its battery during 7 hours of sleep. Windows records show that a browser update kept it awake for part of that time. Here are the two settings to check." (Example only; the real report comes from Windows power data.)
- **Security checkup:** "3 things need a look: Windows Update has 1 optional driver, your recovery key is not backed up, and Windows Hello is ready to set up." Each item has one button that opens the official screen.

**Why these pillars fit laptops:**

- **Battery and sleep are laptop problems.** Desktop tools and general tweak lists ignore them. `powercfg` can already produce a battery report. Windows also writes sleep and drain reports (SleepStudy), but they are written for experts. Translating them is a real gap. ([powercfg options](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options) · [SleepStudy](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/modern-standby-sleepstudy?view=windows-11) · [battery report interface](https://learn.microsoft.com/en-us/uwp/api/windows.devices.power.batteryreport))
- **Storage health is useful when it is short.** Windows storage APIs expose a few useful SSD numbers. Show only the important ones. Do not install a sensor suite. ([Get-StorageReliabilityCounter](https://learn.microsoft.com/en-us/powershell/module/storage/get-storagereliabilitycounter) · [Microsoft storage warning guide](https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/what-to-do-about-a-critical-warning-for-a-storage-device))
- **No temperature center.** Reading CPU temperatures usually needs a kernel driver. Microsoft Defender flags the common WinRing0 driver as vulnerable, and even open sensor projects have moved away from it. We skip this feature. ([Microsoft Defender alert](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/microsoft-defender-antivirus-alert-vulnerabledriver-winnt-winring0) · [LibreHardwareMonitor change](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/issues/2075))
- **Updates are a hand-off, not a feature we rebuild.** Windows Update handles Windows and many drivers. The laptop maker's tool handles firmware and BIOS. WinGet is for apps. We show what exists and open the right tool. ([Windows Update driver rules](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/understanding-windows-update-automatic-and-optional-rules-for-driver-distribution) · [UniGetUI's note that it does not update firmware](https://docs.devolutions.net/unigetui/help/troubleshooting/faq))
- **Security status is read-only.** We can explain device encryption, Windows Hello and Recall in plain words and link to the right screen. We do not flip those switches for the user. ([device encryption](https://support.microsoft.com/en-us/windows/security/encryption/device-encryption-in-windows) · [Windows Hello](https://learn.microsoft.com/en-us/windows/security/identity-protection/windows-hello) · [Recall privacy](https://support.microsoft.com/en-us/windows/privacy/privacy-and-control-over-your-recall-experience))
- **AI stays optional and honest.** Ollama chat is offered only when memory, video memory and disk space pass our check. OpenCode defaults to a cloud model. A local OpenCode setup is offered only on strong laptops (our estimate from third-party tests: roughly 16 GB or more of video memory). Prism is a catalog app, not a dependency. Details are in [RESEARCH.md](RESEARCH.md) Section 4.

### 3.4 Roadmap: how far to push

These ranges are estimates for one developer with AI help. They depend on the gates in [RESEARCH.md](RESEARCH.md) Section 8.

| Version | Focus | What "done" looks like | Rough effort |
|---|---|---|---|
| **v0.1 Setup Wizard** | Read-only scan, goals, safe plan, WinGet app picks, battery hand-off, optional AI and coding cards, finish report | At least 4 of 5 beginners finish a plan without help in 10 minutes or less. Catalog installs pass on clean Windows 11 VMs. Every action can be undone or is read-only. Private beta is a single EXE | 3–5 weeks after gates pass |
| **v0.2 Safe tweaks, profiles, signed updates** | Small allowlist of reversible tweaks with a journal, JSON profiles, signed Velopack auto-update, WinGet listing | Every tweak has a tested undo. Profile import shows a diff and ignores unknown IDs. Public builds are signed and update cleanly | 4–6 weeks |
| **v0.3 Verified battery recipes and health explainers** | Battery charge-limit recipes only for owned and tested models; sleep/drain explanation, battery trend, SSD summary | Recipes pass read-back and undo tests on real hardware. Each explainer uses documented data and does not overclaim | 4–8 weeks plus hardware test time |
| **v0.4 Update and security checkup** | Read-only update and security checklist with deep links; reviewed community profiles | Every link opens the right screen. No security setting is changed. Profiles are reviewed and pinned | 4–8 weeks |
| **v1.0 Stabilised** | Frozen support matrix, documentation, accessibility, translations where there is demand, security review, stable update channels | No open high-risk bugs. Every claim matches a tested model. Public support matrix is accurate | Later |

The order of v0.3 and v0.4 can change with test results. Do not add a battery write recipe without a test laptop.

**Longer term, only if users ask for it:** shared profiles signed by their authors, a helper mode for setting up several laptops, an offline bundle, ARM64 builds after we can test them, more languages, and more tested laptop models. These are options, not commitments.

**The long-term picture:** if v0.1 to v1.0 work, WinUnslopify can become the one app a normal person keeps for the life of a laptop. They run it on day one. They open it after a big Windows update or when the battery feels weak. That is a stronger reason to exist than a longer list of toggles. It also gives a clear way to grow: more tested models and better explanations, not more risky settings.

### 3.5 What we should NOT build

| Do not build | Why | Do instead |
|---|---|---|
| A full tweak engine or debloat race | WinUtil, Win11Debloat, Winhance, Wintoys and Win11Op have large leads and communities. Some licenses block copying or competing forks | A short allowlist of safe, reversible tweaks |
| Registry cleaner, RAM booster, "performance score" | Microsoft does not support registry cleaners. Boost scores are theatre. They damage trust | Explain the real state. Link to the right Windows screen |
| Changes to Defender, firewall, UAC, SmartScreen, VBS, Secure Boot, Windows Update or Recall policy | These protect the user. Turning them off is a security risk and a trust breach | Read-only status and a link to Settings |
| BIOS or firmware flashing, BIOS passwords, BitLocker changes | A failed flash can brick the laptop. Encryption mistakes can lose data | Hand off to the maker's updater, Windows Update or Windows Settings |
| Kernel driver or a temperature center | Driver security risk and Defender flags. It makes the app harder to sign and trust | Ship no driver. Skip CPU temperatures for now |
| Fan curves, overclocking, undervolting, vBIOS, graphics-card switching | Deep hardware control is model-specific and risky. G-Helper, Legion Toolkit and maker tools do it | Mention the expert tool if it is already installed. Do not bundle it |
| Universal battery writes through low-level firmware calls | Undocumented and model-specific. A wrong write can cause instability or damage | Verified recipes only on models we own, with read-back and undo |
| A full app store or package manager | WinGet, UniGetUI, Winhance and AgenStart already cover breadth well | A small curated catalog that calls WinGet |
| Windows 10 support | Support ended on 14 October 2025 | Show a clear warning and an upgrade link |
| `irm \| iex` as the main download, or Store/MSIX in v0.1 | Remote scripts and app-package restrictions add friction and security risk | Signed single EXE or Velopack installer, then WinGet |
| Auto-apply "AI optimizer" | It takes choice away from the user | Explain, recommend, and let the user approve |

### 3.6 Risks and open questions

| Risk | Why it matters | Response |
|---|---|---|
| SmartScreen and Smart App Control block early builds | New users may stop at the first warning | Plan signing before public release. Run a hash-check private beta. Never auto-update unsigned builds |
| SignPath is discretionary and needs a released project with reputation | The free path may be refused or delayed | Apply once eligible. Keep a paid fallback (Azure Artifact Signing or OV) in the budget |
| Maker settings vary by model and change over time | Wrong battery advice breaks trust | Test three real laptops. Keep Tier 1 hand-offs until a model is tested. Publish a support matrix |
| Scope creep | Every user asks for "one more tweak" | Hold the five pillars and the non-goals. Profiles carry IDs only |
| Support without telemetry | We will not see failures automatically | Local logs, a "save support report" button, plain error messages, good docs |
| License problems | Copying from GPL, AGPL, PolyForm or closed tools can infect or block the project | Write code independently. Review every dependency and asset license |
| Signing flow and WinGet validation of Velopack are untested by us | A launch can stall on packaging rules | Test the full build, sign, release, update and WinGet path before public launch |

**Decisions to confirm now:** the public name; the signing route and budget; which three laptops we can test; and whether the chat front-end for local AI is Open WebUI Desktop or Jan. These build on [RESEARCH.md](RESEARCH.md) Section 9.

---

## 4. How we know it is working

- **Setup success:** at least 4 of 5 non-technical testers finish a plan without help in 10 minutes or less.
- **Install reliability:** 100% of the default catalog installs or skips correctly on clean Windows 11 Home and Pro virtual machines. Every failure shows a reason.
- **Safety:** every change has a tested undo. Zero silent changes. Zero security controls touched.
- **AI honesty:** at least one local chat setup gives useful answers at 8 tokens/s or more in the three-laptop test. If a tier fails, hide it.
- **Trust:** every public release is signed, has a checksum and has a build attestation. No telemetry by default.
- **Accuracy:** the support matrix lists only models and actions we actually tested.

---

## 5. The 30-day push plan

This follows the validation gates in [RESEARCH.md](RESEARCH.md) Section 8. If gates 1 and 2 fail after two rounds, do not build the app. Test a guide or a profile pack instead.

| When | What to do | Output |
|---|---|---|
| **Days 1–3** | Pick the public name and one-line promise. Check domain, GitHub handle and obvious name conflicts. Draft the landing page, download section and privacy/security text. Make clickable mockups of the scan, goals, plan and finish screens | Name short list. Landing copy. Clickable mockup |
| **Days 4–10** | Test the wording and mockup with 5–10 non-technical people (students, parents, switchers). Ask them to build a plan without help. Fix words that confuse them | Gate 1–2 result: go or rework |
| **Days 11–17** | Test three real laptops: battery wording and maker hand-offs, plus local AI chat and OpenCode context (gates 3–4). On clean Windows 11 VMs, test the WinGet IDs we plan to use, including `Ollama.Ollama`, `Anomaly.OpenCode`, `FortoGraphy.Prism` and one chat app (gate 5). Check signing eligibility and price in parallel | Test notes. Signing route chosen. Final catalog list |
| **Days 18–25** | If the gates pass, build the thin v0.1 private prototype: scan, plan cards, WinGet runner, battery report, optional AI cards, logs and finish report. Set up the release workflow with a self-contained single EXE, checksums and attestations | Testable private build |
| **Days 26–30** | Run a private beta with testers. Start the signing application when eligible, or set up the paid route. Package the signed Velopack installer and test upgrade and uninstall. Draft the WinGet manifest and finalize the download page | Signed public launch plan. WinGet draft |

**Public launch rule:** do not open public downloads until signing is in place. A private beta with a hash-check requirement is fine. A public app that tells beginners to click "Run anyway" on an unsigned file is not.

---

## 6. What we could not verify

- The real size, startup time and memory use of our own .NET 10 WPF single-file build. These must be measured.
- An end-to-end path from Velopack packaging through SignPath signing and WinGet validation. This must be tested before public launch.
- Whether SignPath will accept this specific project. Its rules require a released, active project with verifiable reputation, and acceptance is discretionary.
- Current Azure Artifact Signing and OV prices and country rules for this project. Check the portal and a certificate seller.
- Which exact laptop models support each maker's charge limit and setting. This needs real hardware tests.
- Effort ranges. They are planning estimates, not commitments.

---

## 7. Sources

**Download, install and updates**

- [.NET single-file publishing overview](https://learn.microsoft.com/en-us/dotnet/core/deploying/single-file/overview?tabs=cli)
- [.NET trimming incompatibilities (WPF is not supported)](https://learn.microsoft.com/en-us/dotnet/core/deploying/trimming/incompatibilities)
- [Velopack installers](https://docs.velopack.io/packaging/installer)
- [Velopack delta updates](https://docs.velopack.io/packaging/deltas)
- [Velopack signing](https://docs.velopack.io/packaging/signing)
- [Velopack release channels](https://docs.velopack.io/packaging/channels)
- [Velopack switching channels](https://docs.velopack.io/integrating/switching-channels)
- [Velopack preserved files](https://docs.velopack.io/integrating/preserved-files)
- [Velopack GitHub Actions recipe](https://docs.velopack.io/distributing/github-actions)
- [Velopack WPF sample](https://github.com/velopack/velopack/blob/develop/samples/CSharpWpf/README.md)
- [Velopack repository (MIT)](https://github.com/velopack/velopack)
- [Inno Setup privileges setting](https://jrsoftware.org/ishelp/topic_setup_privilegesrequired.htm)
- [Squirrel.Windows releases](https://github.com/Squirrel/Squirrel.Windows/releases)
- [NetSparkle repository](https://github.com/NetSparkleUpdater/NetSparkle)
- [Winhance installation docs](https://winhance.net/docs/getting-started/installation.html)
- [UniGetUI installation docs](https://docs.devolutions.net/unigetui/reference/installation)
- [WinUtil getting started](https://winutil.christitus.com/guides/getting-started)
- [G-Helper repository](https://github.com/seerge/g-helper)
- [Lenovo Legion Toolkit repository](https://github.com/LenovoLegionToolkit-Team/LenovoLegionToolkit)

**Signing and SmartScreen**

- [SmartScreen reputation for developers](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)
- [Smart App Control overview](https://learn.microsoft.com/en-us/windows/apps/develop/smart-app-control/overview)
- [Code signing options and costs](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)
- [SignPath Foundation conditions for open-source projects](https://signpath.org/terms.html)
- [SignPath Foundation](https://signpath.org/)
- [Azure Artifact Signing SKUs](https://learn.microsoft.com/en-us/azure/artifact-signing/how-to-change-sku)
- [Azure Artifact Signing pricing](https://azure.microsoft.com/en-us/pricing/details/artifact-signing)
- [Azure Artifact Signing FAQ](https://learn.microsoft.com/en-us/azure/artifact-signing/faq)

**WinGet and GitHub releases**

- [WinGet community repository policies](https://github.com/microsoft/winget-pkgs/blob/master/doc/Policies.md)
- [WinGet first contribution](https://github.com/microsoft/winget-pkgs/blob/master/doc/FirstContribution.md)
- [WinGet manifest authoring](https://github.com/microsoft/winget-pkgs/blob/master/doc/Authoring.md)
- [WinGet validation process](https://github.com/microsoft/winget-pkgs/blob/master/doc/Validation.md)
- [WinGet repository FAQ](https://github.com/microsoft/winget-pkgs/blob/master/doc/FAQ.md)
- [winget-create](https://github.com/microsoft/winget-create)
- [wingetcreate update guide](https://github.com/microsoft/winget-create/blob/main/doc/update.md)
- [winget install command](https://learn.microsoft.com/en-us/windows/package-manager/winget/install)
- [GitHub immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases)
- [GitHub artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations)
- [actions/attest](https://github.com/actions/attest)

**Laptop health, power and safety**

- [powercfg command-line options](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options)
- [Windows battery report interface](https://learn.microsoft.com/en-us/uwp/api/windows.devices.power.batteryreport)
- [Caring for your battery in Windows](https://support.microsoft.com/en-us/windows/experience/power-battery/caring-for-your-battery-in-windows)
- [Modern Standby SleepStudy](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/modern-standby-sleepstudy?view=windows-11)
- [Energy Saver](https://learn.microsoft.com/en-us/windows-hardware/design/component-guidelines/energy-saver)
- [Get-StorageReliabilityCounter](https://learn.microsoft.com/en-us/powershell/module/storage/get-storagereliabilitycounter)
- [What to do about a storage warning](https://support.microsoft.com/en-us/windows/experience/storage-filemanagement/what-to-do-about-a-critical-warning-for-a-storage-device)
- [Microsoft Defender alert: vulnerable WinRing0 driver](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/microsoft-defender-antivirus-alert-vulnerabledriver-winnt-winring0)
- [LibreHardwareMonitor moves away from WinRing0](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/issues/2075)
- [Windows Update driver distribution rules](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/understanding-windows-update-automatic-and-optional-rules-for-driver-distribution)
- [UniGetUI FAQ: no firmware updates](https://docs.devolutions.net/unigetui/help/troubleshooting/faq)
- [Device encryption in Windows](https://support.microsoft.com/en-us/windows/security/encryption/device-encryption-in-windows)
- [Windows Hello](https://learn.microsoft.com/en-us/windows/security/identity-protection/windows-hello)
- [Privacy and control over your Recall experience](https://support.microsoft.com/en-us/windows/privacy/privacy-and-control-over-your-recall-experience)

Manufacturer battery links, local AI tests, OpenCode and Prism sources are in [RESEARCH.md](RESEARCH.md) Section 10.
