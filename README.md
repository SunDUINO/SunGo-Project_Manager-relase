<img width="919" height="364" alt="splash_2 29 0_EN" src="https://github.com/user-attachments/assets/7f31b6fb-e4dc-4059-b51e-d804ec29547d" />


# 🚀 SunGo Project Manager

### 🌐 Language / Język
* **[EN]** English description is available below.
* **[PL]** Opis w języku polskim znajduje się poniżej.

---

### 📝 Release Notes & Documentation

> 💡 **[EN]** Minor updates, hotfixes, and comprehensive technical adjustments are documented exclusively in the `CHANGELOG.md` file.
> 💡 **[PL]** Drobne zmiany, poprawki (hotfixy) oraz szczegółowe modyfikacje techniczne są rejestrowane wyłącznie w pliku `CHANGELOG.md`.

---

### 📚 Resources / Zasoby

* 📖 **[Wiki & Documentation]** [SunGO Macro PAD II - Wiki Docs](https://github.com/SunDUINO/SunGo-Project_Manager-relase/wiki)

---

# [EN] SunGo Project Manager

**SunGo Project Manager** is a streamlined, efficient tool for managing your Go language projects inside Visual Studio Code, designed for simplicity and a clean, professional workflow.

![SunGo Demo](https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/06be103/0d1f4b0/5e6c00051b6d3d97748d476b36fb2910.gif)

> 💡 **Master's Tip:** SunGo is 100% functional as a standalone extension. The physical SunGO PAD is an optional (but awesome) hardware companion for electronics enthusiasts.

## 💡 Philosophy & UX

### Project Philosophy
> **"SunGo was created to bring order to the Go development process. I believe that a clean project structure and optimized binaries are the foundation of professional software."**

#### ⚡ JetBrains-like Experience
SunGo aims to bring the "it just works" comfort known from premium IDEs to the lightweight Visual Studio Code:
* **Zero-Config Debugging:** Automatically generates and updates `launch.json`. No more manual path editing to start your debugger.
* **Contextual Intelligence:** All Go-specific actions (Build, Run, Test, Sign) are available exactly where you need them — in the status bar, editor title, and context menus.
* **Automated Housekeeping:** From `go mod tidy` to cleaning the `/bin` folder, SunGo handles the repetitive tasks so you can focus on the logic.
* **Binary Health Monitor:** Instant feedback on your executable size directly in the status bar.

--- 

### 🌟 Why SunGo? (Gopher Rules)
* **Binary Identity:** Every `main.go` gets a unique project header encoded in binary format. Your code, your signature.
* **Performance First:** Automatically applies `-s -w` linker flags to strip debug data—making your binaries up to 40% smaller.
* **TDD Ready:** Every project starts with a generated `main_test.go`. Don't just code—verify.


![Marketplace Version](https://img.shields.io/visual-studio-marketplace/v/SunRiver-LotharTeaM.sungo-project-manager?label=version&color=orange)

## 📖 Table of Contents
* [EN: Requirements & Installation](#-requirements--installation)
* [EN: Guides & Detailed Usage](#-guides--detailed-usage)
* [EN: SunGO PAD – Visual Status Feedback](#-sungo-pad--visual-status-feedback-optional-hardware)
* [EN: Linux Setup – udev rules](#-linux-setup--sungo-pad-udev-rules)
* [EN: What's New (v2.29.0) – Work State on Pad LEDs & Tool Updates](#-whats-new-v2290--work-state-on-pad-leds--tool-updates)
* [EN: What's New (v2.28.0) – Pad Holograms for More Tools, Go RUN & -race](#-whats-new-v2280--pad-holograms-for-more-tools-go-run---race)
* [EN: What's New (v2.27.0) – Pad Hologram & New Gophersun](#-whats-new-v2270--pad-hologram--new-gophersun)
* [EN: What's New (v2.26.0) – Gopher: Issues, Repo State & Last Builds](#-whats-new-v2260--gopher-issues-repo-state--last-builds)
* [EN: What's New (v2.25.0) – Translations (i18n)](#-whats-new-v2250--translations-i18n)
* [EN: What's New (v2.24.0) – Vulnerability Check & Safer Panels](#-whats-new-v2240--vulnerability-check--safer-panels)
* [EN: What's New (v2.23.1) – Linux App with Icon](#-whats-new-v2231--linux-app-with-icon)
* [EN: What's New (v2.23.0) – Separate Android Button](#-whats-new-v2230--separate-android-button)
* [EN: What's New (v2.22.0) – Remote Android APK Build](#-whats-new-v2220--remote-android-apk-build)
* [EN: What's New (v2.21.0) – Remote Build over SSH (Linux ⇄ Windows)](#-whats-new-v2210--remote-build-over-ssh-linux--windows)
* [EN: What's New (v2.18.0) – Assignable ENC0 & Encoder Function Pairs](#-whats-new-v2180--assignable-enc0--encoder-function-pairs)
* [EN: What's New (v2.17.0) – MacroPAD II Status Icons & Communication Reliability](#-whats-new-v2170--macropad-ii-status-icons--communication-reliability)
* [EN: What's New (v2.16.0) – Three New Go Code-Analysis Tools](#-whats-new-v2160--three-new-go-code-analysis-tools)
* [EN: What's New (v2.15.0) – Windows .exe Icon & Custom Project Icon Picker](#-whats-new-v2150--windows-exe-icon--custom-project-icon-picker)
* [EN: What's New (v2.14.0) – Linux Packaging (.deb / .rpm / AppImage)](#-whats-new-v2140--linux-packaging-deb--rpm--appimage)
* [EN: What's New (v2.13.0) – Official Go Gopher & Splash Screen](#-whats-new-v2130--official-go-gopher--splash-screen)
* [EN: What's New (v2.12.0) – Fuzz Testing](#-whats-new-v2120--fuzz-testing)
* [EN: What's New (v2.11.0) – Test Coverage, Benchmarks & Dependency Graph](#-whats-new-v2110--test-coverage-benchmarks--dependency-graph)
* [EN: What's New (v2.10.0) – Unique Key Assignments & Adaptive Label Styles](#-whats-new-v2100--unique-key-assignments--adaptive-label-styles)
* [EN: What's New (v2.9.0) – Built-in Documentation Generator](#-whats-new-v290--built-in-documentation-generator)
* [EN: What's New (v2.8.0) – Local Documentation Search & UI Refresh](#-whats-new-v280--local-documentation-search--ui-refresh)
* [EN: What's New (v2.7.9) – Encoder Function Navigation & Stability Fixes](#-whats-new-v279--encoder-function-navigation--stability-fixes)
* [EN: What's New (v2.7.1) – Queue Processing & Performance Optimization](#-whats-new-v271--queue-processing--performance-optimization)
* [EN: What's New (v2.7.0) - Git Template Browser Optimization](#-whats-new-v270--git-template-browser-optimization)
* [EN: What's New (v2.6.2) – Smart Device Detection & No-Device Panel](#whats-new-v262--smart-device-detection--no-device-panel)
* [EN: What's New (v2.6.0) – Peripheral Customization & Core Persistence](#whats-new-v260--peripheral-customization--core-persistence)
* [EN: What's New (v2.5.0) – Advanced Hardware Control & Localization Engine](#whats-new-v250--advanced-hardware-control--localization-engine)
* [EN: What's New (v2.4.5) – Rotary Encoders Configuration](#whats-new-v245--rotary-encoders-configuration)
* [EN: What's New (v2.4.3) – Automated Firmware Updates & OTA](#whats-new-v243--automated-firmware-updates--ota)
* [EN: What's New (v2.4.0) – SunGO PAD II Customization](#-whats-new-v240--sungo-pad-ii-customization)
* [EN: What's New (v2.3.8) – SunGO PAD v2 & Adaptive UI](#-whats-new-v238--sungo-pad-v2--adaptive-ui)
* [EN: What's New (v2.3.0) – Enhanced Code Insights](#-whats-new-v230--enhanced-code-insights)
* [EN: What's New (v2.1.0) – Code Review Panel](#-whats-new-v210--code-review-panel)
* [EN: What's New (v2.0.0) – Github Templates](#-whats-new-v200--github-templates)
* [EN: What's New (v1.9.1) – Favorites & Go Doc Viewer](#-whats-new-v191--favorite-projects--go-doc-viewer)
* [EN: What's New (v1.8.3) – Gopher Assistant](#-whats-new-v183--gopher-assistant)
* [EN: Key Features](#-key-features)
* [EN: SunGo Project Manager](#en-sungo-project-manager)




---

## 📦 Requirements & Installation

Before installing SunGo Project Manager, make sure the following tools are available on your system. All of them are required for full functionality (building, linting, GUI libraries, and PAD communication).

### 1. Visual Studio Code
The extension runs inside VS Code.  
🔗 [Download VS Code](https://code.visualstudio.com/)

### 2. Go Official VS Code Extension (gopls)
Provides language server support, IntelliSense, and `gopls` integration. Install directly from the VS Code Marketplace.  
🔗 [Go Extension for VS Code](https://marketplace.visualstudio.com/items?itemName=golang.go)

### 3. Go Compiler
The Go toolchain is required for building and running your projects.  
🔗 [Download Go](https://go.dev/dl/)

### 4. GCC Compiler – MSYS2 / MinGW-w64 (Windows) / / Native GCC (Linux)
Required for building native libraries (e.g., **Fyne**, **Raylib**) that depend on **CGO**. 
* **Windows (Automated):** You no longer need to install GCC manually. If SunGo detects it's missing, simply click **"Install GCC (MSYS2)"** in the Dashboard (HOME). The extension will download and configure the environment for you.
* **Linux (Manual):** Install the GCC toolchain using your package manager:
    * *Ubuntu/Debian:* `sudo apt update && sudo apt install build-essential`
    * *Arch Linux:* `sudo pacman -S base-devel`
    * *Fedora:* `sudo dnf groupinstall "Development Tools"`


### 5. PowerShell 7 (Core) (Windows)
SunGo uses PowerShell scripts for certain automation tasks. PowerShell 7 (cross-platform Core edition) is required.  
🔗 [Download PowerShell 7](https://github.com/PowerShell/PowerShell/releases/latest)

### 6. Git
Required for version control integration and dependency management.  
🔗 [Download Git](https://git-scm.com/downloads)

### 7. (Optional) Go GUI Libraries
If your project uses graphical interfaces, install the relevant library:

| Library | Purpose | Install |
|---|---|---|
| **Fyne** | Cross-platform GUI toolkit | `go get fyne.io/fyne/v2` |
| **Raylib-go** | Game / multimedia framework | `go get github.com/gen2brain/raylib-go/raylib` |

> Both Fyne and Raylib require GCC (step 4) to compile via CGO.

### ✅ Quick Checklist

```
[ ] VS Code installed
[ ] Go official extension (gopls) installed
[ ] Go compiler installed and in PATH
[ ] GCC for CGO: MSYS2 on Windows (Install GCC button on Home) / native gcc on Linux
[ ] PowerShell 7 (Core) installed
[ ] Git installed
[ ] (Optional) Fyne / Raylib-go for GUI projects
```

### Installing SunGo Project Manager
Search for **"SunGo Project Manager"** in the VS Code Extensions panel, or install directly from the Marketplace:  
🔗 [SunGo Project Manager on VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=SunRiver-LotharTeaM.sungo-project-manager)

---

## 🎛 SunGO PAD – Visual Status Feedback Optional Hardware 

<p align="center">
  <img src="https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/0facbd3/efd9d1f/a959bed88632c98c1ec184462e2b05a6.jpg" width="240" alt="Idle State">
  <img src="https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/419a0c0/78fd922/4264b947ca652cadcdb72a558fb1f0d4.jpg" width="240" alt="RUN State - Green">
  <img src="https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/d43865b/3a57d46/e45fbf12ef4d64c0e2d30cfce2db251b.jpg" width="240" alt="Error State - Red">
</p>

The physical **SunGO PAD** provides real-time visual feedback via native HID RAW communication. Key backlight colors dynamically reflect the current state of your build pipeline — without ever needing to glance at the terminal.

- ⚪ **Idle** – system ready, waiting for action
- 🟢 **Green** – RUN / Build completed successfully
- 🔴 **Red** – linter or compilation error detected

With MacroPAD II and firmware 7.0.0 or newer, the LCD also shows each tool's result as a hologram for 5 seconds: 🟢 success, 🟡 remarks or 🔴 error, with up to three lines of details.

### 🔀 OS Toggle (Windows / Linux)
Press **keys 1+7+9 simultaneously** (VS Code + Build + Test) to switch the PAD between Windows and Linux mode:

| Combination | Result | Indicator |
|---|---|---|
| 1+7+9 | Switch to Linux | 🔴 3 red flashes |
| 1+7+9 again | Switch to Windows | 🔵 3 blue flashes |

> The selected mode is saved permanently in the PAD flash memory and survives power cycles. Default mode is Windows.

> ⚠️ After updating to firmware 7.0.1 or newer, the mode goes back to Windows once. On Linux, press **1+7+9** once after the update.

> **Note:** The SunGo extension is fully functional **without** the physical hardware. The PAD is an optional companion device that replaces status bar controls with tactile buttons and vivid LED feedback for a more immersive development experience.

### 🔧 Firmware & Build
Detailed firmware releases, flashing instructions, and build information for the SunGO PAD are documented on the official forum:  
🔗 [SunGO PAD – Official Thread](https://forum.lothar-team.pl/viewtopic.php?t=1092)

MacroPAD II firmware is updated straight from the extension: open the pad settings and use **Firmware Update**. Firmware files and the firmware changelog are on GitHub:  
🔗 [SunGO PAD v2 – firmware & changelog](https://github.com/SunDUINO/SunGo-Project_Manager-relase/tree/main/hardware/SunGO_PAD_v2)

---

## 🐧 Linux Setup – SunGO PAD (udev rules)

On Linux, access to HID RAW devices requires a one-time permission configuration. Without it the PAD will be detected but LEDs and commands won't work.

**1. Open a terminal (`Ctrl+Alt+T`) and create the rules file:**
```bash
sudo nano /etc/udev/rules.d/99-sungo-pad.rules
```

**2. Paste the following lines:**
```
# SunGO MacroPAD I
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="4050", MODE="0666"
# SunGO MacroPAD II
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="5050", MODE="0666"
```

**3. Save (`Ctrl+O`, `Enter`) and exit (`Ctrl+X`)**

**4. Reload rules and reconnect the PAD:**
```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
```

> ✅ This is a one-time setup. The rule persists after system reboots.  
> 💡 After saving the rules, disconnect and reconnect the PAD.  
> 🔁 Remember to press **1+7+9** on the PAD to switch to Linux mode (🔴 3 red flashes = Linux active).

---

### 🚀 What's New (v2.29.0) – Work State on Pad LEDs & Tool Updates

The `v2.29.0` release lets the pad show which tool is working and tells you when your tools have updates. The LED work state needs the new **firmware 7.1.0** (offered in the pad settings under **Firmware Update**); everything else works with firmware 7.0.2.

* **💡 Work state on the pad LEDs:** while a tool runs, only its key stays lit and gently breathes in the work color, and all other keys go dark – so you see both *that* something is running and *which* tool it is: **Go BUILD** (key 7), **IMPORT ALL** (5), **Go FMT** (4), **Go RUN** (6), **TEST** (9) and **Sign** (8). With shell integration **Go RUN** keeps breathing until your program really ends. **Code Review** has no key, so keys 1–9 breathe slowly together. When the tool ends, the keys return to their colors; an error still turns the pad solid red. It is gentle breathing, not blinking, and it is on by default – switch it off in the pad settings (**Work state on LEDs**) to get the one-color pad as before. Requires firmware 7.1.0; with older firmware the option is greyed out and the pad works as before.
* **🌐 Remote Build on the pad:** a remote build (Linux, Android and Windows targets) now lights the pad blue like a local build and shows the BUILD icon. With firmware 7.1.0 only keys **7 (BUILD)** and **1 (VS Code)** breathe together – a build on another computer.
* **🧪 More tools on the LEDs:** **Test Coverage**, **Benchmarks**, **Fuzz Testing** (white) and **Vulnerabilities – govulncheck** (yellow) now light the pad while they run, not only with the hologram at the end. They have no key of their own, so with firmware 7.1.0 keys 1–9 breathe together.
* **📦 Package for Linux on the pad:** blue while the packages are built, then a hologram with the result – green **PKG OK** with the formats and file name, yellow when only some formats were built, red with the first error.
* **⬆️ Tool updates on the status bar:** the **SunGO** item now turns yellow – **SunGO: ✓ OK ⬆N** – when updates are available for Go (fixes in your release line; a new line is shown only as information), PowerShell 7, gcc from MSYS2, govulncheck, goversioninfo and nfpm. Hover to see current → new version with an **Update** link. Nothing updates by itself; the check runs at most once a day, stays silent offline and can be turned off with `sungo.tools.checkUpdates`.
* **🧹 Fixed:** the pad could stay in the work color for good (e.g. after a cross-compile blocked by CGO or an unexpected error inside a tool). It now always returns to its colors when the tool ends.

> 💡 All details are in `CHANGELOG.md`.

---

### 🚀 What's New (v2.28.0) – Pad Holograms for More Tools, Go RUN & -race

The `v2.28.0` release makes the pad more reliable and shows more results on it. It works with the current **firmware 7.0.2** – no firmware update is needed.

* **🛸 More holograms on the pad:** Test Coverage (percentage, yellow below the new `sungo.coverage.minPercent` setting), Vulnerabilities (govulncheck: `0 vulns` or the number found), Benchmarks (count, time and the biggest change) and Fuzz Testing (runs, or the test that crashed) now show their result on the pad, just like Build and Test.
* **▶️ Go RUN knows when your program ends:** SunGo Terminal uses VS Code shell integration, so the status bar stays on **Go RUNNING...** until the program really ends – servers and GUI apps too. The pad shows **RUN OK** with the run time, *stopped (Ctrl+C)*, or the real exit code, panic or `file:line` of a build error. Pressing Go RUN again restarts the program. Without shell integration Go RUN works as before.
* **🏁 -race for tests:** a **-race** box in the Test Center (or a Command Palette command) runs `go test -race`. A data race shows a red **DATA RACE** bar with file and line, and a **RACE** hologram on the pad. Without gcc SunGo offers the MSYS2 installer from Home.
* **✅ SunGO: ✓ OK on the status bar:** right after **ABC**, a green item says all tools are in place. When Go, gcc or PowerShell 7 is missing, it turns red (**⚠ 2 missing**), blinks for a moment, lists what is missing on hover with **Install** links, and opens Home on click.
* **🔒 Safer firmware update:** the downloaded `.uf2` is checked against the SHA-256 checksum from the manifest before the pad enters bootloader mode. A damaged file never reaches the pad.
* **🪟 One window, one pad:** with several VS Code windows open, only the window you used last drives the pad. No more double encoder actions or the pad jumping between windows.
* **🧹 Under the hood:** what the pad can do is now decided in one place (model + firmware version), and many more automated tests guard the logic.

> 💡 All details are in `CHANGELOG.md`.

---

### 🚀 What's New (v2.27.0) – Pad Hologram & New Gophersun

The `v2.27.0` release, together with **firmware 7.0.0**, puts tool results on the pad's LCD and brings a completely new Gopher to the panel.

* **🛸 Results on the pad:** when a tool finishes, MacroPAD II shows a hologram for 5 seconds with a colored title (🟢 success, 🟡 remarks, 🔴 error) and up to three lines, for example the binary size, `14/14 passed` or `main.go:42`. It works for Go Build, Go Fmt, Import All, Test, go vet, Code Review and Sign, as well as Remote Build for Linux, Windows and Android and the adb install. MacroPAD I and older firmware show only the tool icon, as before.
* **🐞 Issues on the pad:** new GitHub issues appear as a short hologram with the number and title. It waits until a tool result has been on screen for its full 5 seconds.
* **🐹 New Gophersun:** a furry character made of image layers, with its own animation for every state, idle moments (yawn, stretch, coffee, sleep) and reactions to GitHub and clicks. The animation stops when the panel is hidden, which saves CPU.
* **🎬 More scenes and jokes:** go mod tidy, Import All and Code Review have their own scenes, and while working Gopher tells jokes about the current job. The speech bubble no longer moves Gopher when the text changes.
* **🧪 Honest test results:** Gopher now reacts to the test result, names the first failed test and waits until the tests really finish. The Test Center counts every test, also in large runs.
* **🎨 Go Fmt:** it now runs without the terminal, so it knows its result. The list of formatted files goes to the **SunGo: Build** output panel.
* **📊 Binary Analyzer:** the report shows estimated sizes, chart labels show and hide slices, Go Runtime is hidden by default, and percentages come from the bytes in the file. `External C / Libs` is now **Other (unclassified)**, or **C/C++ (cgo)** when the binary uses cgo.
* **🧭 Interface Navigator:** Refresh says what was found and shows a frame under Gopher. Embedded structs and interfaces are counted, and false "No implementations found" messages are gone.
* **🧹 Cleanup:** the 🐹 icon on Home and the **Gopher Wisdom** command are gone. For Go tips, use the speech bubble or the button in the Gopher panel.

> 💡 All details are in `CHANGELOG.md`.

---

### 🚀 What's New (v2.26.0) – Gopher: Issues, Repo State & Last Builds

The `v2.26.0` release turns the **Gopher Assistant** panel into a small project dashboard. Everything you used to check in the `bin` folder, in Source Control or on GitHub is now right under Gopher.

* **📦 Last builds:** the newest build for each system found in `bin/` – 🪟 Windows, 🐧 Linux (binary or AppImage) and 🤖 Android (APK) – with its version and how long ago it was built. A build whose version differs from the one in `main.go` is shown in **orange**, so you can see at a glance what still needs rebuilding. A build older than your latest Go code change gets an orange **⚠**, and the **size change** against the previous build is shown as `+30%` / `-2%`. The header tells you whether the version from `main.go` already has an entry in **CHANGELOG.md** – a handy check before a release. Click a row to show the file in its folder; click the title to open `bin/`. The list updates by itself after every build.
* **🧩 Dependencies:** `go list -u` runs quietly in the background and shows how many direct dependencies in `go.mod` have newer versions, with `old → new` for each. Click to open the Dependencies window.
* **🌿 Repository state:** the branch and the **last commit on GitHub** (short number, message, author, when). Below it either **✓ Everything up to date** or what is waiting: 📥 new commits on GitHub, ⬇ to pull, ⬆ to push, ✎ changed files. The **⇅** button synchronizes (pull + push). Handy when several people work on one repository – SunGo sees a teammate's push straight on GitHub, even before you fetch.
* **🐞 Issues:** the open issues of the project's GitHub repository with labels and comment counts, an open / closed filter, refresh and a **＋ New issue** button. Click an issue to open it on GitHub. The **GitHub Pull Requests and Issues** extension is not needed.
* **🐹 Gopher keeps you posted:** a **GitHub icon** next to the status badge shows the number of open issues and **blinks** when there are issues or new commits to pull. Gopher also says it in his bubble – how many issues are open, which ones are new, and who pushed what – but never in the middle of a build or a compilation error.
* **🔐 Sign-in:** public repositories work without signing in. For a private one click the 🔒 icon once – SunGo uses the GitHub account already signed in to VS Code (the same as Source Control) and stores no tokens.
* **✅ CI status:** next to the branch – ✅ / ❌ / ⏳ for the GitHub Actions of the last commit. Click opens the run; Gopher tells you when CI fails or passes.
* **🔀 Pull Requests:** open PRs above the issues, with **review requests for you** on top (👀) – and a bubble from Gopher for each new one.
* **📊 Gopher's day:** today's builds, compile errors, tests and runs in the status bar – and a word from Gopher about the first green build, a long streak of errors or a build count milestone.

* **⚠ Special Projects:** a second group in the projects view, next to **★ Favorites**, marked with a **purple warning triangle** – for projects that need extra attention. Add a project with the **⚠** button next to the star (or from the right-click menu), remove it with **⊘**. A project can be both a favorite and a special one.

> 💡 The repository and Issues parts appear only for projects with a GitHub repository; the build list appears whenever `bin/` has builds.

---

### 🚀 What's New (v2.25.0) – Translations (i18n)

The `v2.25.0` release adds a new tool for translating your apps, PL ⇄ EN and more languages.

* **🌐 Translations (SunGo Tools):** one panel for everything about app texts. It shows missing and unused translations, texts that were never translated and texts typed straight into the code. Clicking an item opens the file at the right line.
* **✨ Generate translations:** a project without translation files gets them in one click – with ready basic texts (buttons, questions, messages, menu) and everything needed to switch the language. A preview shows every change before anything is saved.
* **✂️ Extract a text:** a text typed straight into the code can be moved to the translation files one by one, always with a preview.
* **🤖 Translating missing texts:** first from texts already translated in your other projects and from your own glossary, then by AI (Gemini, OpenAI or a local Ollama). AI results are marked *to review* until you accept them. After entering the API key you pick the model from a short list of the newest ones.
* **🚀 Project Creator:** new option **Create translation files** – a new project starts with translations ready (PL and EN; more languages can be added in the settings).
* **🎛️ SunGO PAD and a second VS Code window (F5):** when F5 opens a second VS Code window (e.g. while developing a VS Code extension), the pad is handed over to that window and comes back to the main window when it is closed. Before, both windows reached for the pad at the same time and the second window often closed by itself right after start.

> 📖 **[Translations (i18n) – User Guide](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_translations.md)**

---

### 🚀 What's New (v2.24.0) – Vulnerability Check & Safer Panels

* **🛡️ Dependencies › Check vulnerabilities:** one click lists known vulnerabilities that your code really uses, with the fixed version to upgrade to. The checking tool can be installed with one click if it is missing.
* **🔒 Safer panels:** all SunGo panels now run only their own scripts, and file paths with unusual characters no longer break their buttons.
* **🐹 Fixes:** **Gopher Wisdom** works from the Command Palette, and the **Clear** button in Git Templates clears the log again.

---

### 🚀 What's New (v2.23.1) – Linux App with Icon

* **🖼️ Remote Build › Linux Output:** besides the bare binary, the Linux remote build can now produce an **AppImage** or a **tar.gz with `install.sh`** — both with the project icon (`media/icon.png`) and a `.desktop` file, so the program shows up in the menu with its own icon instead of the default one.

---

### 🚀 What's New (v2.23.0) – Separate Android Button

* **📱 Remote Build (SSH → Android):** the Android APK build now has its own button in SunGo Tools, next to **Remote Build (SSH → Linux)** — one click builds the APK and copies it to `bin/android/`. It appears when Remote Build is enabled, the host is Linux and the project has an `android/` folder.

---

### 🚀 What's New (v2.22.0) – Remote Android APK Build

The `v2.22.0` release extends the Remote Build: Android APKs are built on the Linux host and land in your project, binaries carry the version in their name, and `webview_go` projects build on new Linux distros.

* **📱 Android APK on the Linux host:** for projects with an `android/` Gradle project, **Build Android APK** runs your `build_android.sh` on the host and copies the new APK to `bin/android/`; **Install (adb)** puts it on the connected phone. The Gradle cache stays on the host, so repeated builds are fast.
* **🏷️ Version in the name:** downloaded binaries are named like in the regular build, e.g. `bin/linux/SunVT220_v01.10.00`.
* **🐧 webview_go on new Linux distros:** the normal **Go Build / Go RUN / Go Vet** on Linux (and the remote build on a Linux host) automatically map `webkit2gtk-4.0` to `4.1` when the system has only `4.1` (Debian 13, Ubuntu 24.04+) — no more `Package webkit2gtk-4.0 was not found`.

> 📖 **[Remote Build over SSH – Setup & Usage Guide](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_remoteBuild.md)**

---

### 🚀 What's New (v2.21.0) – Remote Build over SSH (Linux ⇄ Windows)

The `v2.21.0` release lets you build your project on another computer over SSH without leaving VS Code — on Windows you get the Linux build, on Linux you get the Windows `.exe`. Useful for CGO / GUI projects (Ebitengine, Fyne, raylib, webview…) that cannot be cross-compiled.

* **☑️ Off until you need it:** turn it on with the **Remote Build › Enabled** checkbox in the settings (Ctrl+,). The tool then appears in SunGo Tools as **Remote Build (SSH → Linux)** (VS Code on Windows) or **Remote Build (SSH → Windows)** (VS Code on Linux); **Target OS** can force the direction.
* **🔁 How it works:** SunGo streams the sources (`go.mod`, `go.sum` and source folders — without `bin/`, `media/`, `*.md` etc.) with the system `tar` over `ssh` to the host, runs `go vet` and `go build -v` there and copies the binary back to **`bin/linux/<project>`** or **`bin/windows/<project>.exe`**. Windows hosts need the built-in **OpenSSH Server**.
* **📋 Clickable errors & live progress:** live output in the **SunGo: Remote Build** Output panel, remote paths rewritten to your local files (clickable, also in **Problems**), the current step in the notification (with **Cancel**) and as a spinner in the status bar.
* **⚙️ Settings in Ctrl+,:** section **SunGo – Remote Build (SSH)** — Host, User, Port, remote folder (default `~/build/${project}`), Go path (empty = `/usr/local/go/bin` on Linux, `C:\Program Files\Go\bin` on Windows), `GOTOOLCHAIN`, `go vet`, plus Linux-only options (automatic webkit2gtk-4.0 → 4.1 shim for `webview_go`, on by default, `.tar.gz` that keeps the executable bit). When no host is set yet, the first run opens these settings for you.
* **🔒 Your connection stays yours:** the settings have scope `machine` — saved only in your VS Code user settings on this machine, not in the project's `.vscode/` and not in the extension package. Key-based SSH only (`BatchMode`) — no passwords.

> 📖 **[Remote Build over SSH – Setup & Usage Guide](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_remoteBuild.md)**

---

### 🚀 What's New (v2.18.0) – Assignable ENC0 & Encoder Function Pairs

The `v2.18.0` release, together with **MacroPAD II firmware `6.8.0`**, makes the encoder (ENC0) configurable and simplifies encoder setup to choosing a single function pair per knob.

* **🎛️ ENC0 – Mouse scroll or Assign:** A new switch in the encoder panel. **Mouse scroll** (default) keeps the hardware scroll wheel, which works in every application, even without VS Code. **Assign** lets you give ENC0 its own function, just like ENC1. Requires firmware `6.8.0` or newer — on older firmware the switch is disabled and ENC0 stays a scroll wheel.
* **🔗 Function pairs instead of separate CW / CCW lists:** Each encoder now has one list of pairs — Zoom in/out, Scroll view, Cursor up/down, Page up/down, Next/previous function, Indent/unindent, Redo/undo and Next/previous error. A hint below the list shows what each direction does, and **⇄ Reverse direction** swaps CW and CCW.
* **🚫 No duplicate assignments:** A pair used by one encoder is hidden from the other encoder's list — the same rule that already applies to keys A / B / C. ENC0 only reserves its pair while in Assign mode.
* **🖱️ New action – Scroll view:** Scrolls the editor like a mouse wheel (3 lines per click) without moving the cursor. It is the default for ENC0 in Assign mode, so switching modes feels familiar.
* **🛡️ Safe fallback:** ENC0 returns to scroll-wheel mode whenever the pad is reconnected or VS Code is closed; the extension restores Assign mode automatically on the next connection. Existing ENC1 settings are preserved.

> 🔧 Update the pad to firmware **6.8.0** via the built-in OTA in the MacroPAD II settings panel.

---

### 🚀 What's New (v2.17.0) – MacroPAD II Status Icons & Communication Reliability

The `v2.17.0` release closes a gap on **MacroPAD II**: actions triggered from VS Code's status bar now show the same LCD icon as pressing the physical key, plus reliability fixes around duplicate key events and a translation fix.

* **📟 Status bar actions now show LCD icons:** New Project, Home, Go Fmt, Import All, Go RUN, Go Build, Sign, and Test all show their matching icon on the MacroPAD II screen when triggered from VS Code — not just from the physical key.
* **🔁 More reliable key handling:** Added protection against duplicate/overlapping events from a single physical key press, and fixed a case where the Go RUN / Test status bar item could get stuck on its "in progress" text instead of returning to normal.
* **🌐 Translation fix:** Corrected a missing localization key that caused the Sign status label to always display in Polish regardless of the active editor language.

---

### 🚀 What's New (v2.16.0) – Three New Go Code-Analysis Tools

The `v2.16.0` release adds three self-contained static-analysis tools to SunGo Tools — no external linters or Go tool installs required, following the same zero-dependency philosophy as Code Metrics.

* **📦 Struct Field Alignment Optimizer:** Scans every struct in your project and calculates real memory padding based on your target architecture (`sungo.build.targetArch` — 4-byte words on `arm`, 8-byte on `amd64`/`arm64`). Shows exactly how many bytes are wasted by field order (e.g. "24 → 16 bytes"), with a one-click **Fix** button that reorders fields and reformats the file automatically. Recursively resolves locally-defined nested struct types; external/generic types are clearly marked as estimated rather than silently guessed.
* **🚨 Unchecked Error Scanner:** Tracks every assignment to `err` and follows it forward through the function — if it's overwritten by a new assignment or the function returns without ever checking it, it's flagged. Also flags bare statement calls to locally-defined functions/methods that return `error` as their last value, when the result is completely discarded. Only analyzes code defined in your own project — never guesses about stdlib or third-party calls.
* **🧩 Interface Satisfaction Navigator:** Inline CodeLens above interfaces declared in the project and the types that implement them — "N implementations" above interfaces, "implements N interfaces" above concrete types. Click either to jump straight to the matching declaration (via a quick-pick when there's more than one match). Runs automatically on open Go files and re-indexes on save; a manual "Interface Navigator" entry in SunGo Tools forces a full re-index after large refactors.

> 📖 **[Struct Field Alignment – Setup & Usage Guide](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_structAlign.md)** · **[Unchecked Error Scanner – Setup & Usage Guide](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_errCheck.md)** · **[Interface Satisfaction Navigator – Setup & Usage Guide](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_interfaceNav.md)**

---

### 🚀 What's New (v2.15.0) – Windows .exe Icon & Custom Project Icon Picker

The `v2.15.0` release completes the icon story on both platforms: Linux packages already got their own icon in the previous release, and now Windows `.exe` files do too — plus a proper way to choose which icon to use in the first place.

* **Real Windows .exe icons:** SunGo now embeds a genuine icon into your compiled `.exe`, generated automatically right before `go build` runs. Nothing to configure — it converts your project's PNG to `.ico` and links it in behind the scenes.
* **Smart caching:** The generated resource file is only rebuilt when the icon or project metadata actually changes, so normal iterative builds aren't slowed down. The cache lives quietly in `.vscode/`.
* **Never blocks your build:** If the required tool (`goversioninfo`) isn't installed, SunGo shows a one-time dialog with the exact install command — your build still completes normally without an icon until then.
* **Icon picker in the Project Creator:** Choose a custom PNG icon when creating a new project, or leave it blank to use SunGo's default. Whichever you pick lands in `media/icon.png` and is automatically used by *both* Linux Packaging (AppImage) and the new Windows `.exe` icon — set it once, works everywhere.

---

### 🚀 What's New (v2.14.0) – Linux Packaging (.deb / .rpm / AppImage)

The `v2.14.0` release rounds out cross-platform builds: Windows already produces a ready-to-run `.exe`, and now Linux gets the same treatment with real, installable package formats.

* **Package for Linux:** A new tool in the SunGo Tools panel, available only when building natively on a Linux host (not when cross-compiling a Linux target from Windows). It opens a checkbox picker for `.deb`, `.rpm`, and AppImage — pick any combination and SunGo builds them all in one pass.
* **Zero manual metadata:** Package name, version, maintainer, and description are pulled automatically from `go.mod` and `package.json`.
* **Same output folder as always:** Built packages land in the same `bin/` folder as your regular binaries — no separate location to dig through.
* **Default formats setting:** **SunGo – Linux Packaging › Default Formats** lets you pre-select which formats are checked by default when the picker opens.
* **Required tools:** `.deb`/`.rpm` need `nfpm`; AppImage needs `appimagetool`. If either is missing, SunGo shows exactly what to run to install it (no silent downloads). See [Linux Packaging – Setup & Usage Guide](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_linuxPackage.md) for the full walkthrough.
* **Dashboard visibility:** The Installed Tools panel now shows a Linux Packaging section (`nfpm` / `appimagetool` detection), visible only on Linux.

---

### 🚀 What's New (v2.13.0) – Official Go Gopher & Splash Screen

The `v2.13.0` release is a visual one: the Gopher Assistant gets a full redesign to match the official Go mascot, and a new splash screen greets you after every install or update.

* **Official gopher look:** The Gopher Assistant panel now shows a teal, capsule-shaped body with small side ears and a cream snout with visible front teeth — matching the real Go gopher instead of the previous, more mouse-like design.
* **New idle animation:** In idle, the gopher blinks and rolls its eyes in a small circular motion instead of sitting statically.
* **New error animation:** Compilation errors now turn the gopher's eyes red and make them pulse, with a small animated flame appearing above its head.
* **New build animation:** While `go build` runs, a stream of falling `0`s and `1`s fills the gopher's body in the extension's brand color, alongside the existing spinning gear.
* **Splash screen:** A banner splash screen now appears automatically after installing or updating the extension. A new setting, **SunGo – Splash Screen › Show On Every Startup**, lets you switch it to appear on every VS Code startup instead.

---

### 🚀 What's New (v2.12.0) – Fuzz Testing

The `v2.12.0` release rounds out SunGo's testing suite with Go's native fuzzer — the natural sibling to last release's Coverage Viewer and Benchmark Runner, sharing the same `_test.go` file conventions.

* **Fuzz Testing panel:** Pick any `FuzzXxx` function found in your project, set how long to run it for, and start a single, time-bounded run — no background processes left running once it's done.
* **Clear results either way:** A clean run shows how many executions it got through; a crash gives you the exact failing input file, a ready-to-copy command to reproduce just that one case, and the extracted failure detail.
* **One-click example fuzz tests:** Same "Generate Example Test" convenience as Coverage and Benchmarks — pick an open file and get a fill-in-the-blanks fuzz test skeleton.
* **MacroPAD-ready:** Assign Fuzz Testing to a pad key just like the other analysis tools — the key opens the panel; the run itself always starts manually, by design.

#### 🐛 Fuzz Testing Overview

| Feature | Description |
| :--- | :--- |
| **Manual, time-bounded runs** | You choose the duration; no fuzzing left running in the background |
| **Crash reporting** | Failing input path, one-line repro command, extracted failure detail |
| **Example Test Generator** | One-click `FuzzXxx` stub for your functions |
| **MacroPAD integration** | Assignable to a pad key, alongside Coverage and Benchmarks |

---

### 🚀 What's New (v2.11.0) – Test Coverage, Benchmarks & Dependency Graph

The `v2.11.0` release adds three new analysis tools that help you understand and improve your Go project — all built to match the workflow you already use for building and profiling.

* **Test Coverage Viewer:** Run your test suite with coverage tracking, see covered and uncovered lines highlighted right in the editor, and get a sortable per-file breakdown to spot the gaps at a glance.
* **Benchmark Runner with History:** Run benchmarks with one click, keep a persistent history of every run, compare any two runs side by side, and watch a chosen benchmark's performance trend over time on a chart.
* **Interactive Dependency Graph:** Explore your external module dependencies and internal package structure as clickable, expandable graphs side by side. Smaller single-package projects automatically get a file-level view instead, showing how your individual source files connect.
* **One-Click Example Tests:** Both the Coverage Viewer and Benchmark Runner can generate ready-to-fill test or benchmark stubs for your functions — a fast way to get a new project's test suite off the ground.
* **New Snippets:** The Snippet Manager's Testing category now includes benchmark and edge-case testing patterns to help you get started even faster.

#### 🧪 New Analysis Tools Overview

| Tool | What it does |
| :--- | :--- |
| **Test Coverage Viewer** | Runs tests with coverage, highlights lines in the editor, per-file summary |
| **Benchmark Runner** | Runs benchmarks, persistent history, run comparison, trend chart |
| **Dependency Graph** | Interactive external/internal graphs, automatic file-level fallback |
| **Example Test Generator** | One-click Test/Benchmark stubs for your functions |

---

### 🚀 What's New (v2.10.0) – Unique Key Assignments & Adaptive Label Styles

The `v2.10.0` release focuses on making MacroPAD key assignments safer and giving you full control over how the SunGo Tools panel looks on your system.

* **One Tool, One Key:** Assigning a tool to a MacroPAD key (A, B, C, S1, S2) now automatically removes that tool from the other keys' selection lists, so duplicate assignments can no longer be created by accident.
* **Smart Conflict Resolution:** If an older configuration ever contains a duplicate assignment, SunGo automatically resolves it and clearly informs you which key was affected — no silent surprises.
* **Complete Tool Catalog:** All 14 SunGo Tools are now available for MacroPAD key assignment, up from the previous selection of 10.
* **Adaptive, Cross-Platform Labels:** Fixed the key-assignment marker rendering incorrectly on some systems and introduced a new "Tools label style" setting, letting you choose between plain text, an emoji marker, or a colored icon — whichever suits your platform and taste best.

#### 🎛️ Key Assignment & Label Style Overview

| Feature | Description |
| :--- | :--- |
| **Unique Assignment** | A tool can only be bound to one MacroPAD key at a time |
| **Conflict Auto-Resolve** | Legacy duplicate assignments are cleaned up automatically, with notification |
| **Tools Label Style** | Choose plain text, emoji marker, or colored icon in Pad Settings |
| **Full Tool Coverage** | All 14 SunGo Tools selectable for MacroPAD key binding |

---

### 🚀 What's New (v2.9.0) – Built-in Documentation Generator

The `v2.9.0` release introduces a powerful, automated **Documentation Generator** designed to scan your project's architecture and create production-ready markdown files based on strict, predefined templates.

* **Smart Inspection & Header Parsing (`_runScan`):** Automatically extracts project metadata via `getHeaderData()` from `headerGen.ts` (Author, Team, Website, Forum, License), parses `go.mod` using regular expressions for module name and Go version, runs `go list -json ./...` via `execSync` with a custom stream parser (`_parseJsonStream`), and builds a filtered, clean directory tree.
* **Structured Document Builder (`_generateDocs`):** Always generates `Docs/README.<LANG>.md` while conditionally creating `ARCHITECTURE`, `API`, and `CONTRIBUTING` docs based on your UI selection — following the strict "README = index + links" architectural rule. Cross-links between language versions are automatically injected only when both language variants exist.
* **Integrated Native UI:** Features a sleek dark theme fully aligned with `PadSettingsViewNoDevice` (`#1e1e1e` / `#32CD32`), structured A/B configuration sections, a PL/EN language toggle with an optional "Generate in second language" checkbox, and a live interactive directory tree preview updated right after scanning.

#### 🛠️ Documentation Generator Overview

| Component / Action | Implementation Detail | Description |
| :--- | :--- | :--- |
| **Scanner Engine** | `_runScan` & `_parseJsonStream` | Zero-dependency JSON stream parser & `go.mod` regex inspector |
| **Document Generator** | `_generateDocs` | Structural markdown builder with dynamic dual-language cross-linking |
| **UI Environment** | Webview Native Subsystem | Dark theme interface (`#1e1e1e`/`#32CD32`) with live tree preview |

---

### 🚀 What's New (v2.8.0) – Local Documentation Search & UI Refresh

The `v2.8.0` update introduces an integrated client-side search engine for the documentation viewer, updates core status bar branding for enhanced visual consistency, and brings deep memory optimizations across webview components.

* **Client-Side Documentation Search Engine:** Integrated a zero-latency local search engine into the Go Documentation Viewer (`Go Doc Viewer`). Includes a dedicated **🔎 Find** button in the top navigation bar and full support for the `Ctrl+F` (or `Cmd+F` on macOS) keyboard shortcut inside the webview.
* **Dynamic Search Highlighting & Hit Navigation:** Features real-time text matching, visual phrase highlighting, and seamless stepping through search hits (`Next` / `Previous`) without reloading content or re-fetching package data from external sources.
* **Project Creator Branding & Status Bar Refresh:** Updated the status bar action label to **🚀 Project Creator**, establishing a unified visual identity across the VS Code status bar, extension sidebars, and physical SunGO MacroPAD key mappings.
* **Webview Performance & Memory Optimization:** Refactored the core webview DOM traversal algorithms to drastically reduce memory usage, eliminate UI lag, and deliver near-instant search response times even when rendering large Go standard library packages or third-party documentation.

#### 🔍 Documentation Search & UI Enhancements Overview

| Feature / Element | Description | Shortcut / Location |
| :--- | :--- | :--- |
| **Documentation Search** | Instant client-side text finding with dynamic hit highlighting | Top Bar `🔎 Find` / `Ctrl+F` |
| **Project Creator Icon** | Unified status bar shortcut with rocket branding (`🚀 Project Creator`) | VS Code Status Bar |
| **Search Engine Core** | Zero-latency DOM traversal & optimized webview memory footprint | Webview Core Subsystem |

---

### 🚀 What's New (v2.7.9) – Encoder Function Navigation & Stability Fixes

* **Function Navigation via Encoder:** Added `next_function` and `prev_function` actions assignable to encoder rotation, allowing rapid jumping between function definitions in the active editor.
* **Fixed Idle Encoder Triggering:** Resolved an issue where idle zero-value HID reports (`value === 0`) were misidentified as counter-clockwise (CCW) rotation, eliminating accidental triggers (e.g., unintended zoom-out).

---

### 🚀 What's New (v2.7.1) – Queue Processing & Performance Optimization

* **Accelerated Queue Handling:** Streamlined and optimized the background event dispatch and task queue engine. Event throughput is now significantly faster, resulting in lower command latency and an even responsive UI.
* **Refined Execution Flow:** Enhanced queue worker routines to ensure smooth message processing without blocking background operations or dropping events during rapid action sequences.

---

### 🚀 What's New (v2.7.0) – Git Template Browser Optimization

* **Guaranteed Output Logs:** Resolved a critical bug where the extension output console would freeze right after creating the project structure. Log rendering is now fully decoupled from filesystem cleanup operations, ensuring successful compilation of tracking data and clear feedback for `go mod init`.
* **Enhanced Import Reliability:** Improved asynchronous error handling during GitHub template cloning to provide graceful fallbacks and precise status synchronization across the SunGo project manager panels.

---

# What's New (v2.6.2) – Smart Device Detection & No-Device Panel

The `v2.6.2` update hardens the hardware detection pipeline for the **SunGO MacroPAD** family and eliminates a long-standing UX issue where opening the settings panel without a connected device would silently open the V1 configuration view.

* **No-Device Panel:** When no SunGO MacroPAD is detected at startup, the extension now opens a dedicated informational panel instead of silently falling back to the V1 settings view. The panel provides step-by-step connection guidance and a one-click re-detection button — no need to restart VS Code.
* **Dual-Signal Version Detection:** Hardware identification now cross-checks both the USB **Product ID** and the device **serial number** (`SR-2026-4050` → V1, `SR-2026-5050` → V2), preventing misidentification on systems where the HID descriptor is reported differently across operating systems.
* **Three-Way Settings Routing:** The `openPadSettings` command now branches across three distinct paths — `NONE` (no device), `V1` (MacroPAD I), and `V2` (MacroPAD II) — replacing the previous two-way fallback that treated a missing device as a V1 unit.
* **Full Bilingual NLS Coverage:** All new UI strings in the no-device panel are localized through the native NLS key system across both English and Polish language packs (`pad.nodevice`).

### 🔌 No-Device Panel — Feature Overview

| Feature | Description |
| :--- | :--- |
| **Connection hints** | Three actionable steps guiding the user to verify cable, LED state, and USB reconnection |
| **Re-detect button** | Disposes the current panel and re-invokes `openPadSettings` without restarting the editor |
| **Linux notice** | Displays an additional udev permission reminder on Linux systems |
| **README shortcut** | Direct link to the setup documentation from within the panel |

### 🔍 Improved Hardware Identification 

Previously, version detection relied solely on the USB Product ID with a single serial number fallback string. The updated logic applies explicit matching for both hardware signals:

| Signal | V1 | V2 |
| :--- | :--- | :--- |
| **USB Product ID** | `0x4050` | `0x5050` |
| **Serial Number** | `SR-2026-4050` | `SR-2026-5050` |
| **Fallback** | V1 (safe default for unrecognised variants) | — |

---


# What's New (v2.6.0) – Peripheral Customization & Core Persistence

The `v2.6.0` update focuses on improving peripheral customization, expanding UI interaction options, and elevating the stability of the hardware interface for **MacroPAD II**.

* **Dynamic Selectors:** Replaced fixed layout options with interactive dropdown menus in the configuration view, streamlining how actions, commands, and profiles are assigned.
* **State & Preference Persistence:** Implemented an automated background mechanism to save device configurations, ensuring your customized profiles and hardware maps are retained across extension and editor restarts.
* **Advanced Button Parsing (S1 & S2):** Resolved critical interaction processing bugs for the encoder push-switches. The S1 and S2 hardware inputs are now fully operational as specialized triggers that accept modified arguments and complex variables.
* **Upper Encoder (ENC 1) Precision:** Fixed operational tracking regressions affecting the top programmable control knob. Directional monitoring has been fully restored, preventing missed steps and ensuring clean mechanical feedback.
* **Execution Bridge & Routing:** Patched internal message handling routines to ensure all mapped operations and defined shortcuts trigger instantly with zero communication lag.

### 🎛️ Refactored Configuration & Hardware Mapping
The hardware interaction layer has been updated to provide smoother event processing and predictable profile behavior during active workspace switches.

| Feature / Hardware Element | Configuration Type | Core Trigger Method / Action | Description |
| :--- | :--- | :--- | :--- |
| **Interface Selector** | Interactive Dropdown Menu | `renderDynamicDropdownUI` | Replaces legacy static text fields with smart contextual layout selectors. |
| **S1 / S2 Push Switches** | Macro Bindable Trigger | `parseEncoderSwitchEvent` | Enhanced click registration supporting multi-argument commands without dropouts. |
| **Upper Encoder (ENC 1)** | Hardware Interrupt Tracking | `monitorUpperEncoderRotary` | Re-calibrated rotary step counter ensuring immediate CW/CCW resolution tracking. |
| **Configuration Cache** | Automised Background Engine | `flushSettingsToGlobalState` | Seamless background write synchronization that secures mappings against app crashes. |

### 🚀 Architectural Optimization (`padDevice`)
* **Codebase Modernization:** Conducted deep structural refactoring and cleanup to eliminate redundant processes, optimizing runtime velocity and UI responsiveness.
* **Type Safety & Footprint Reduction:** Implemented stricter type checking rules in low-level routines, visibly lowering hardware resource consumption during live device communication.

--- 

# What's New (v2.5.0) – Advanced Hardware Control & Localization Engine

The latest update for **SunGo Project Manager** introduces granular peripheral hardware control for the **SunGO MacroPAD II**, a structural localization refactor across the entire codebase, and performance optimizations.

* **Granular Encoder Control:** Added structural elements within `padSettings2` to dynamically enable or disable the dual rotary encoders, eliminating unintended macro triggers when the knobs are not in use.
* **Tactical Key Remapping (S1/S2):** Full macro assignment support for the auxiliary hardware keys **S1** and **S2**, unlocking additional tactical layout workflows.
* **NLS Localization Migration:** Removed all remaining hardcoded strings and UI descriptions, completely replacing them with native **NLS (Native Language Support) translation keys** for seamless multi-language compliance.
* **Refactoring & Core Clean-up:** The `padDevice` communication layer has been heavily optimized and cleaned up to lower memory footprint and improve HID RAW frame processing reliability.

### 🎛️ Expanded Configuration Structure (`padSettings2`)
The hardware configuration schema has been enhanced to accommodate peripheral status flags and custom button bindings. Settings are automatically synchronized with the device using updated configuration packets.

| Feature / Hardware Element | Configuration Type | Core Trigger Method / Action | Description |
| :--- | :--- | :--- | :--- |
| **Rotary Encoders (Left/Right)** | Boolean Switch (`true`/`false`) | `toggleEncoderHardware` | Complete activation or suppression of hardware interrupt signals from the knobs. |
| **S1 Function Key** | Macro Bindable Selector | `assignS1KeyAction` | Custom VS Code command or system macro executed on single tap. |
| **S2 Function Key** | Macro Bindable Selector | `assignS2KeyAction` | Custom VS Code command or system macro executed on single tap. |
| **Localization Core** | NLS Subsystem Engine | `vscode.l10n` Integration | Centralized UI text loading according to the global VS Code environment language. |

### 🚀 Performance & Memory Optimization (`padDevice`)
The underlying communication layer `padDevice` underwent a deep architectural review:
* **Buffer Pooling:** Reimplemented the HID packet distribution to reuse active byte arrays, significantly reducing GC (Garbage Collection) overhead during high-frequency encoder rotation.
* **Dead Code Elimination:** Removed legacy descriptors and unused packet definitions, resulting in a cleaner, maintainable, and lighter subsystem footprint.

---

# What's New (v2.4.5) – Rotary Encoders Configuration

The latest release brings full integration for the twin rotary encoders on the **SunGO MacroPAD II**, allowing you to bind tactical commands to physical hardware rotations.

> ⚠️ **Firmware Compatibility Note:** This feature is prepared for full integration with the upcoming **firmware v5.8.0**, which will be available shortly. Ensure your device is updated as soon as it drops to unlock complete dual-direction knob capabilities.

* **Dual-Knob Independent Mapping:** Separate configuration for the **left knob** and **right knob**.
* **Direction Awareness:** Bind completely different VS Code or system actions depending on whether you rotate **CW** (Clockwise) or **CCW** (Counter-Clockwise).
* **Hardware Sync:** Settings are safely synchronized with the pad's global state and pushed to the device via dedicated HID configuration packets.

| Feature / Funkcja | Description / Opis | Action Triggers / Wyzwalacze |
| :--- | :--- | :--- |
| **Left / Right Knobs** | Independent encoder configuration | `saveEncoderAction` & `applyEncoderConfig` |
| **CW / CCW Control** | Dual-direction macro triggers | Cursor Up/Down, Scroll, Vol, Brightness |
| **State Persistence** | Config saved globally within VS Code | Instant hardware sync on apply |

---




# What's New (v2.4.3) – Automated Firmware Updates & OTA

The latest update for **SunGo Project Manager** introduces a complete firmware management suite for the **SunGO MacroPAD II**, making hardware maintenance as simple as a single click.

* **Automated OTA Updates:** No more manual flashing. If a new version is detected on GitHub, simply click **UPDATE**. The extension downloads the `.uf2` file and flashes it directly to the RP2040.
* **One-Click Bootloader:** Enter programming mode (RPI-RP2) instantly via the UI without touching the physical button.
* **Visual Progress:** Monitor the update status with a real-time progress bar in the **PadSettings** panel. The device restarts automatically once the new firmware is active.
* **Safety Features:**
    * **Manual Downgrade:** Use the UI Bootloader button to manually flash older versions if needed.
    * **Emergency Recovery:** Hold keys **9+10+12** while connecting USB to force bootloader mode.

| Feature | Description | Requirement |
| :--- | :--- | :--- |
| **OTA Update** | Automatic GitHub download & flash | MacroPAD II |
| **Progress Bar** | Real-time visual feedback in settings | v2.4.3 Extension |
| **Auto-Restart** | Instant reboot after successful flash | Firmware 5.6.0+ |



---

## 🔁 What's New (v2.4.0) – SunGO PAD II Customization

<img width="1232" height="853" alt="Zrzut ekranu 2026-05-04 214559" src="https://github.com/user-attachments/assets/5c83a1d6-2f4a-4bc9-afc4-0e4fd369dbd9" />


#### ⌨️ Extra Function Keys: A, B, and C
The latest update unlocks the full potential of the **SunGO Macro PAD II**. You can now assign your most frequently used tools from the **SunGO Tools** section to the physical keys **A, B, and C**.

**Key Features:**
* **Custom Mapping:** Choose which tool (e.g., Binary Analyzer, Go Doc Viewer, Code Metrics) is triggered by each function key.
* **New PAD II Settings Panel:** A dedicated, visual configuration interface for managing your Macro PAD II layout.
* **Instant Workflow:** Launch complex analysis tools with a single physical press, without searching through VS Code menus.

> 💡 **Master's Tip:** To use these new features, your SunGO Macro PAD II requires **Firmware v5.4**. You can find the latest binary and source code in the hardware section of our repository.
> 🔗 [Get Firmware v5.4 on GitHub](https://github.com/SunDUINO/SunGo-Project_Manager-relase/tree/main/hardware/SunGO_PAD_v2)

| Feature | Description | Requirement |
| :--- | :--- | :--- |
| **Mapping A/B/C** | Assign tools like `Profiler`, `Dependencies`, or `Notes` | SunGo PAD II |
| **Visual Config** | New UI panel for tactile feedback management | v2.4.0 Extension |
| **Firmware Sync** | Full support for new HID reports | Firmware 5.4+ |

* `SunGo: Macro PAD II Settings` — Open the visual mapping panel.
* `SunGo Tools: Quick Assign Tool` — Quickly bind a tool to keys A, B, or C.

---

## ⭐ What's New (v2.3.8) – SunGO PAD v2 & Adaptive UI

### 🛠️ Hardware Revision 2.0 (Work in Progress)
A new version of the physical SunGO PAD is currently under development. This revision expands the interface with additional macro keys and rotary encoders for even better workflow control.

<p align="center">
<img width="1128" height="846" alt="IMG_20260430_192849293" src="https://github.com/user-attachments/assets/75457240-cfa3-43d2-94dc-38a3ce401bb9" />
</p>

* **Status:** Hardware is in the preparation/prototype phase.
* **Testing Firmware:** Experimental firmware for the new revision is available on GitHub Hardware section.
    * 🔗 [SunGO PAD v2 – Testing Firmware](https://github.com/SunDUINO/SunGo-Project_Manager-relase/tree/main/hardware/SunGO_PAD_v2)
  

### 🎛️ Intelligent Hardware Detection
The configuration panel now automatically detects the connected hardware version and adjusts the UI layout accordingly.

* **SunGO PAD v1:** Classic 3x3 layout.
* **SunGO PAD v2:** Expanded layout with support for keys 10, 11, 12 and visual indicators.

<p align="center">
  <img width="1225" height="710" alt="Zrzut ekranu 2026-05-01 220530" src="https://github.com/user-attachments/assets/76abd990-8456-43c4-98de-e6ddd96b6fd9" />
  <img width="1130" height="702" alt="Zrzut ekranu 2026-05-01 220343" src="https://github.com/user-attachments/assets/38dd32ec-7dc5-4504-8c9f-b858105b84f1" />
  <br>
  <em>Adaptive UI: Standard 9-key configuration (left) vs. New 12-key configuration (right).</em>
</p>

---

## ⭐ What's New (v2.3.0) – Enhanced Code Insights

### 🔍 Enhanced Code Review & Integration

Version 2.3.0 focuses on deeper integration and smarter feedback. The Code Review panel is now more than just a list of issues – it's an interactive learning tool connected to your Gopher Assistant.

**Key Updates:**
- 💡 **Smart Suggestions** – Added built-in hints and solutions for common issues detected by analysis tools.
- 🤖 **Gopher Assistant Integration** – Your Gopher now reacts dynamically to `staticcheck` results, offering contextual help for specific errors.
- 📋 **SunGo Pad Sync** – Full integration with SunGo Pad; analysis statuses are now visually represented with intuitive color coding.
- 🧹 **Streamlined Panel** – Removed `go vet` to reduce redundancy and focus on more advanced analysis tools (`staticcheck`, `golangci-lint`).

> 💡 **Tip:** Click on a `staticcheck` error to see how the Gopher Assistant can help you refactor your code!
>

---


## ⭐ What's New (v2.1.0) – Code Review Panel

### 🔍 Code Review Panel

A brand new static code analysis panel accessible directly from the **SunGo Tools** sidebar. Analyze your Go code without external APIs – everything runs locally on your machine.

**Supported Tools:**
| Tool | Description |
|------|-------------|
| **go vet** | Go's built-in static analyzer |
| **staticcheck** | Advanced analysis with 100+ checks |
| **golangci-lint** | Fast linter aggregator |

**Features:**
- ✅ **Real-time status** – Green dots for available tools, gray for not installed
- 🎯 **Interactive results** – Click any issue to jump to file and line
- 🔍 **Filtering & search** – Filter by severity (errors/warnings) or search by content
- 🎉 **Gopher reactions** – Confetti when code is clean, sad Gopher when issues found
- 🌐 **Bilingual** – Full Polish and English support

> ⚠️ **Note:** If a tool is not installed, its checkbox will be grayed out. Install manually:
> 
> **Windows (PowerShell):**
> ```powershell
> # staticcheck
> go install honnef.co/go/tools/cmd/staticcheck@latest
> 
> # golangci-lint
> Invoke-WebRequest -Uri "https://github.com/golangci/golangci-lint/releases/download/v1.64.5/golangci-lint-1.64.5-windows-amd64.zip" -OutFile "golangci-lint.zip"
> Expand-Archive -Path "golangci-lint.zip" -DestinationPath "$env:GOPATH\bin"
> Remove-Item "golangci-lint.zip"
> ```
> 
> **Linux (Terminal):**
> ```bash
> # staticcheck
> go install honnef.co/go/tools/cmd/staticcheck@latest
> 
> # golangci-lint
> curl -sSfL https://raw.githubusercontent.com/golangci/golangci-lint/master/install.sh | sh -s -- -b $(go env GOPATH)/bin
> ```
> Or download directly from: [staticcheck](https://staticcheck.io/), [golangci-lint](https://golangci-lint.run/)


> 💡 Run analysis from the SunGo Tools panel or use the `SunGo: Code Review` command.


---

## ⭐ What's New (v2.0.0) – Github Templates 

### 📦 Project Templates from Git (GitHub Templates)
Instantly bootstrap your new Go projects using remote Git repositories. This feature is integrated into the Project Creator and the SunGo Tools sidebar.

**How it works:**

**Select Source:** Click the "📦 From GitHub Template" button in the Project Creator or select "Project from GitHub" from the SunGo Tools menu.

**Project Name:** Enter your project name in the creator's side panel.

**Choose a Template: * SunGo Templates:** The extension fetches a curated list via GitHub API and displays it as tiles (e.g., Console CLI, Raylib 3D Scene, Gin REST API, Fyne Desktop App).

**From URL:** Use the From URL tab to provide a custom source. Supports user/repo shorthand, full HTTPS, and SSH links.

**Automation:** Upon clicking Create Project, the extension:

- Performs a git clone --depth=1 for maximum speed.
- Automatically removes the .git/ folder, providing a clean slate for your own version control.
- Deploys the template structure directly into your workspace.

---

## ⭐ What's New (v1.9.1) – Favorite Projects & Go Doc Viewer

### ⭐ Favorite Projects

Pin your most-used projects to the top of the SunGo sidebar for instant access — no more scrolling through long project lists.

**How to use:**

- **Hover** over any project in the tree → click the ⭐ icon to pin it
- **Hover** over a favorite → click the unpin icon to remove it
- Or **right-click** any project → **Pin to Favorites** / **Unpin from Favorites**

Pinned projects appear in a dedicated **★ FAVORITES** section at the top of the sidebar and as golden chips in the Home Dashboard. They are automatically hidden from the main project list to avoid duplicates.

Favorites are stored permanently in the extension's global state and survive VS Code restarts.

---

### 📖 Go Doc Viewer

A full-featured Go documentation browser built directly into VS Code — accessible from the **SunGo Tools** panel (click `$(book)` Go Doc Viewer).

| Feature | Description |
|---|---|
| **Import Browser** | Automatically reads `import` statements from your active `.go` file and lists them as clickable links |
| **Standard / Third-party** | Imports are split into two groups for quick scanning |
| **Package Search** | Type `fmt`, `net/http`, or `sync.WaitGroup` — press Enter to load docs instantly |
| **Navigation** | ← → buttons for browsing history, just like a web browser |
| **Syntax Highlighting** | `func` in blue · `type` in gold · `const` in amber · `var` in pink |
| **pkg.go.dev** | 🌐 button opens the current package on `pkg.go.dev` |

> 💡 **Tip:** Click **↺ Refresh** in the topbar after switching to a different `.go` file to update the import list.

---

## 🐹 What's New (v1.8.3) – Gopher Assistant

The SunGo Manager sidebar now has a live companion. Click the **☀️ SunGo icon** in the VS Code Activity Bar to open the panel — the Gopher Assistant sits right below the project list.

![Gopher Assistant](https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/f7258b8/6081905/d96b0debfe79558beff978af0298a0be.png)

> 💡 **Tip:** You can drag the Gopher panel to the **right-side Secondary Sidebar** (where Copilot sits) for a permanent companion view. VS Code remembers the position between sessions.

### How it works

The Gopher reacts automatically — no setup needed. It watches your Go diagnostics and responds to every SunGo action:

| State | When it appears |
|---|---|
| 📖 **Idle** – glasses on, reading a book | Default state, no active operation |
| ⚙️ **Building** – wrench out, gear spinning | During `go build` |
| 🚀 **Running** – laptop open, progress bar | During `go run` |
| 🧪 **Testing** – focused, progress bar | During `go test` |
| 🔍 **Go Vet** – glasses + spinning gear | During static analysis |
| 📝 **Go Fmt** – calm, book open | During code formatting |
| ❌ **Error** – tears, red X marks | Compilation error detected |
| 🎉 **OK** – happy eyes, stars, confetti | Build succeeded! |

### Interacting with the Gopher

- **Click** the speech bubble or the **🐹 Gopher Wisdom** button → new Go tip in your language (EN/PL)
- **Triple-click** the Gopher within 2 seconds ... suprised 

### Moving the Gopher to the right side

1. Open the SunGo panel (`☀️` icon in the Activity Bar)
2. Right-click the **Agent Gophersun** section header
3. Select **Move View** → **Secondary Side Bar**

The Gopher will sit on the right permanently from that point on.

---

## 🚀 What's New (v1.6.1)

### 🧰 Dual Repository Support
- I have added a Git repository management module. It does not replace the built-in VS Code Git features; instead, it allows you to push specific files—selected via a picker—to any external repository.
- This is especially useful when you maintain a private repository for your source code but want to publish specific assets (such as binaries) to a separate public repository.

### Universal Compatibility: Works independently of your current workspace. Use it to bridge any project with your external release or backup repositories.

### Select files to publish:

* Click to select a file
* Ctrl + Click for multiple selection
* Shift + Click for range selection

--- 

## 🚀 What's New (v1.5.5)

### 🛠️ Translation Fixes & Code Cleanup
Major update to the Snippet Manager content:
* **38 UI & Content Fixes:** All snippet titles, Go source code strings (`log.Println`, `errors.New`), and code comments have been translated to English or unified into a professional `// EN / PL` format.

### 📝 Snippet Editor
You can now extend the built-in library with your own code patterns:
* **My Snippets Category:** A new dedicated section at the bottom of the sidebar for your custom collection.
* **Integrated Editor:** Use the **+ Add Snippet** button to open a sleek overlay form (Title, Description, Tags, and Go Code with syntax-friendly styling).
* **Persistent Storage:** Custom snippets are saved to global storage and persist between sessions.
* **Management:** Full support for adding and deleting your own snippets directly from the UI.

---

## 🚀 What's New (v1.5.0)

### 🧰 Snippet Manager
I have added a built-in Snippet Manager that stores frequently used code patterns for quick access. You can easily copy or insert them directly into your active editor with a single click.

Features:

Webview Category Panel: A dedicated sidebar/panel to browse snippets by category, including Goroutines, Error Handling, Context, Mutexes, Channels, HTTP, and Struct Patterns.
One-Click Insertion: Use the "Insert" button to instantly paste any snippet into your current cursor position in the editor.

### 🧰 Go Generate Runners 
The Go Generate Runner is a dedicated tool designed to automate and simplify the execution of code generation tasks within your Go projects. Instead of manually running commands from the terminal, you can manage your entire generation workflow through a visual interface.

Features:

Workspace Scanning: Automatically finds all //go:generate directives across your .go files.
Directives List: Displays identified tasks with their corresponding filename and line number.
Execution Control: Run individual directives or execute all of them at once.
Real-time Output: Monitor the generation process with a live output feed.


---

## 🚀 What's New (v1.1.0)

### 🧰 SunGo Tools View
New panel in the Explorer sidebar with a clickable list of all SunGo tools – accessible from anywhere in VS Code without switching to the project tree:
- Binary Analyzer, Go Vet, Build Diff, Dependencies, Profiler, Code Metrics, Project Notes, Header Generator

### ⚙️ Settings grouped into sections
`Ctrl+,` now shows SunGo settings split into 4 dedicated expandable sections:
**SunGo – Build** · **SunGo – File Header** · **SunGo – Code Metrics** · **SunGo – Security**

### 🎨 UI improvements
- Active project shows green `$(folder-active)` icon (color now works correctly)
- Inline icons in Tree View reduced from 7 to 3 (Analyzer, Vet, Build Diff) – rest available in Tools View
- Dashboard header icons unified – Header Generator, Notes and Metrics use Codicons matching PAD/Settings style

---

## 🚀 What's New (v1.0.0)

### 📝 Project Notes
New `$(notebook)` icon in the Tree View and Dashboard – opens `.vscode/sungo_notes.md` in the editor. Created automatically with a TODO / Ideas / Notes template on first use.

### 📊 Code Metrics & Refactoring Hints
New `$(dashboard)` panel – recursively scans all `.go` files (skips `vendor/`, `bin/`, `.git/`):
- **Overview:** file count, function count, total LOC, Code Health indicator 🟢🟡🔴
- **Refactoring Hints:** functions too long, too many parameters, deep nesting, missing godoc, large files – each hint is clickable and navigates directly to the code
- **Functions table** sorted by size with visual bars – click to jump to definition
- **Files table** – click to open file
- Thresholds configurable in `Ctrl+,`: `sungo.metrics.maxFuncLines`, `maxFileLines`, `maxParams`, `maxNesting`

### 🏁 v1.0.0 Milestone
SunGo now covers the full Go development lifecycle – from project creation to profiling, cross-compilation and code quality analysis.

---

## 🚀 What's New (v0.9.0)

### 📝 File Header Generator
New panel accessible via `SunGo: Header Generator` command (Command Palette or right-click on `.go` file):
- **5 built-in styles:** Fancy Box `╔═╗`, Box `/****/`, Block `/* */`, Line `//`, Minimal – plus Custom and None
- **Live preview** – updates instantly as you change style or author settings
- **Insert button** – inserts the header at line 0 of the active editor
- **Auto-insert** – enable `sungo.header.autoInsert` to add headers to every new `.go` file automatically
- **Project Creator integration** – choose header style when creating a new project; applied to `main.go` on creation
- **Custom template** with clickable tokens: `{project}` `{file}` `{author}` `{team}` `{website}` `{forum}` `{github}` `{version}` `{license}` `{date}` `{year}`
- **GitHub auto-detected** from `go.mod` – no per-project configuration needed
- Global settings in `Ctrl+,`: author, team, website, forum, license, style, auto-insert
- Editor accessible also via the `📝` icon in the Dashboard header (next to the Gopher)

---

## 🚀 What's New (v0.8.0)

### 🔬 SunGo Profiler (pprof)
New panel accessible via the `$(pulse)` icon in the Project Tree View (active project only):
- **Top 20 functions** table with visual percentage bars – CPU time or memory allocation
- **Flame Graph** SVG with zoom (scroll), pan (drag) and **Open in Browser** button
- Auto-detects `cpu.prof` / `mem.prof` in project root
- Welcome screen with ready-to-paste **CPU and Memory snippets** (Copy button)
- Load any `.prof` file via file picker
- Graphviz detection with platform-specific install hint if missing

> 📖 **[Profiler Setup & Usage Guide](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_pprof.md)** – instrumentation snippets, Graphviz installation (Windows/Linux/macOS), PATH setup, flame graph usage and common issues

### 🔧 Terminal Fix
SunGo Terminal no longer shows the yellow warning triangle – added `strictEnv: false` and `env` passthrough to `createTerminal()`.

---

## 🚀 What's New (v0.7.0)

### 🌍 Cross-Compilation Support
SunGo now supports building binaries for any platform directly from Settings (`Ctrl+,`):
- **`sungo.build.targetOS`** – choose target OS: `auto` (current system), `windows`, `linux`, `darwin`
- **`sungo.build.targetArch`** – choose architecture: `amd64`, `arm64`, `arm`
- Cross-compiled binaries land in `bin/cross/` with the platform suffix in the name (e.g. `MyApp_linux_amd64`)
- `CGO_ENABLED=0` is set automatically for cross-builds
- ⚠️ If CGO is detected in your project, SunGo **blocks the build** and shows a platform-specific message with required toolchain info

> 📖 **[CGO Cross-Compilation Setup Guide](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_crosscompile.md)** – toolchains for all platform combinations (Linux→Windows, Linux→macOS, Windows→Linux and more)

### 📊 Build Diff & Timeline
New panel accessible via the `$(git-compare)` icon in the Project Tree View:
- Select any two builds from history and compare them side by side
- Tables: **Grown / Shrunk / Added / Removed** symbols (top 20 each)
- Summary bar: size A, size B, delta, build time A & B
- Scrollable **Build Timeline** showing the last 10 builds with timestamps, size delta and build time
- UI unified with the Binary Analyzer style (dark theme, gold/green accents)

---

## 🚀 What's New (v0.6.0)

* **Dependency Viewer:** A full dedicated panel for browsing and managing your project's Go modules — version info, update detection, and one-click upgrades.
* **Binary Size Alert:** Set a size threshold in settings — SunGo will warn you and flash the PAD purple when your binary grows too large.
* **Go Vet Integration:** Run a deep static analysis of your entire project with one click. The PAD gives you instant physical feedback on the result.
* **PAD Flash API:** New internal flash mechanism for physical alert signals — color pulses that restore automatically without changing your key scheme.

---

### 📦 Dependency Viewer

SunGo now includes a dedicated **Dependency Viewer** panel — accessible via the `$(library)` icon next to your project in the Tree View.

The panel runs `go list -u -m -json all` to fetch full dependency info including available updates:

| Column  | Description |
|---------|-------------|
| **Module** | Full module path (short name + full path below) |
| **Version** | Currently installed version |
| **Update** | 🟢 current &nbsp;·&nbsp; 🔴 `vX.Y.Z` when newer version available |
| **Type** | `direct` / `indirect` / `main module` |
| **Actions** | 📖 open on pkg.go.dev &nbsp;·&nbsp; ⬆️ update this package |

The **Update All** button runs `go get -u ./...` + `go mod tidy` for the entire dependency tree at once.

> 💡 **Tip:** The first load may take a moment — Go contacts the module registry to check for newer versions.

---

### 🔔 Binary Size Alert

Set a maximum binary size threshold in Extension Settings (`ctrl+,`):

```
sungo.build.maxSizeMB = 10
```

After every successful build, SunGo compares the output size against your threshold. If exceeded:
* A warning notification appears in VS Code.
* The SunGO PAD **flashes purple 3 times** as a physical alert — no need to look at the screen.

Set to `0` (default) to disable the alert entirely.

---

### 🐛 Go Vet Integration

`go vet` catches bugs that the compiler allows but are almost certainly wrong — wrong format strings, deferred calls in loops, mutex copies, and more.

**How to run:**
* **Right-click** on `main.go` in the Explorer → `SunGo: Go Vet`
* **Click** the `$(bug)` icon next to your project in the SunGo Tree View

Results appear in the **`SunGo: Go Vet`** Output Channel.

The SunGO PAD provides instant physical feedback:
* 🟢 **3 green flashes** – no issues found
* 🔴 **3 red flashes** – issues detected, check the Output Channel

## 🚀 What's New (v0.5.3) 

The latest version of SunGo introduces advanced diagnostic tools for executable files, giving you full control over the size and structure of your Go applications.

### 📊 Advanced Binary Analyzer
You not only see the file size, but also what it consists of. The analyzer panel provides:
* **Component Analysis:** Check the percentage share of Go Runtime, standard libraries, and external C dependencies.
* **Your Code Breakdown:** A detailed view of every function and variable in your `main` package, sorted by size with byte-accurate measurements and visual bars.
* **Inverted Parser Engine:** The symbol engine recognizes Go code explicitly — any unknown symbol is automatically classified as **Other (unclassified)**, making it compatible with any library out of the box (Raylib, Fyne, Ebitengine, SDL…).
* **Trend History:** Visualization of size changes on line charts after each build.
* **One-Click Access:** Click the size indicator on the Status Bar to open both the `/bin` folder and the Analyzer panel simultaneously.

![SunGo Binary Analyzer](https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/34b2958/1f69c83/b9b5df7eab1691a0611509040627dfea.gif)

### 🛠️ Optimization Control (Linker Flags)
Easy access to binary optimization settings. Now, with a single toggle in settings (`ctrl+,`), you can:
* **Minimize the binary:** by enabling `-s -w` (strip) flags to remove symbol tables and debugging information.
* **Full Diagnostics:** Disable optimization to get full insight into symbols and a precise analysis of the binary file's composition.

## 📖 Guides & Detailed Usage

Step-by-step, bilingual setup and usage guides for every SunGo tool — instrumentation snippets, common issues, and everything not covered in the overview below.

**Analysis & Testing**
* [Test Coverage Viewer](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_coverage.md) – running coverage, in-editor highlighting, reading the per-file summary
* [Benchmark Runner](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_benchmark.md) – run history, comparing runs, performance trend chart
* [Fuzz Testing](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_fuzz.md) – manual time-bounded runs, crash reporting, example test generation
* [Profiler (pprof)](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_pprof.md) – CPU/Memory instrumentation, Graphviz setup, flame graph usage
* [Binary Analyzer](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_analyzer.md) – symbol size breakdown, size history trend
* [Build Diff & Timeline](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_builddiff.md) – comparing two builds, spotting size regressions
* [Code Review](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_codereview.md) – go vet / staticcheck / golangci-lint setup and usage
* [Code Metrics](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_metrics.md) – refactoring hints, adjustable thresholds
* [Struct Field Alignment](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_structAlign.md) – memory padding analysis, one-click field reordering
* [Unchecked Error Scanner](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_errCheck.md) – dropped `err` detection, discarded local-call detection
* [Interface Satisfaction Navigator](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_interfaceNav.md) – CodeLens implementations lookup

**Dependencies**
* [Dependency Graph](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_dependencygraph.md) – interactive external/internal graphs, file-level fallback
* [Dependencies](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_dependencies.md) – flat module list, direct vs indirect
* [CGO Cross-Compilation](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_crosscompile.md) – toolchains for every platform combination
* [Remote Build over SSH](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_remoteBuild.md) – building on another computer (Linux ⇄ Windows, Android APK) and copying the result back
* [Linux Packaging](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_linuxPackage.md) – `.deb`, `.rpm` and AppImage from your binary

**Code Generation & Docs**
* [Header Generator](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_headergen.md) – styles, custom templates, auto-insert on new file
* [Doc Generator](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_docgen.md) – README/Architecture/API generation from your project
* [Go Doc Viewer](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_godoc.md) – browsing package docs without leaving VS Code
* [Go Generate Runner](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_gogenerate.md) – discovering and running `//go:generate` directives

**Project & Workflow**
* [Project from GitHub Template](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_gittemplate.md) – curated templates, custom repo URLs, automatic module renaming
* [Publish Any File to Any Repo](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_pubrepo.md) – saved repositories, publishing files to any Git remote
* [Snippet Manager](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_snippets.md) – finding, inserting, and adding your own snippets
* [Project Notes](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_notes.md) – the per-project Markdown scratchpad
* [Translations (i18n)](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_translations.md) – translation files, hardcoded strings, AI translation, switching the language in Go and webview apps

## 🛠 Key Features
- **Automated Project Structure** – Create `src/` folder and `main.go` with a single click.
- **Debugger Configuration** – Automatically generates a ready-to-use `launch.json` — no manual path editing required.
- **Binary Headers** – Each new `main.go` gets a unique project name encoded in binary format as a header.
- **Binary Optimization** – Automatic `-s -w` linker flags for smaller, faster executables.
- **Localization** – Full support for Polish and English interfaces.

## 🖥️ Platform Support

| Component                        | Windows | Linux |
|----------------------------------|---------|-------|
| SunGo VS Code Extension          |   ✅    |  ✅  |
| Binary Size Tracking & Analytics |   ✅    |  ✅  |
| SunGO PAD (HID RAW)              |   ✅    |  ✅  |

> The extension works fully on both **Windows** and **Linux**. The physical SunGO PAD communicates via HID RAW and is supported on both platforms as well. The PAD is entirely optional — the extension is 100% functional without it.

## 👤 About the Author

**Andrzej Gromczyński (SunRiver)** – electronics enthusiast, embedded systems programmer, and technical author at **Helion** Publishing. Active community member and forum at [forum.lothar-team.pl](https://forum.lothar-team.pl/).

### 📚 Books (Helion)

🔗 [All titles on Helion.pl](https://helion.pl/autorzy/andrzej-gromczynski)

## ⚖️ License
Proprietary (Freeware) – Free for both private and commercial use in compiled form.  
Copying, modifying, decompiling, or redistributing without the author's written consent is prohibited.  
See the LICENSE file for full terms.

---
---

# [PL] SunGo Project Manager

**SunGo Project Manager** to proste i skuteczne narzędzie do zarządzania projektami w języku Go, stworzone z myślą o wygodzie i porządku w kodzie. 

> 💡 **Master Tips** Wtyczka SunGo działa w 100% samodzielnie. Fizyczny kontroler SunGO PAD to opcjonalny dodatek dla entuzjastów elektroniki i tactile feedbacku.

### Filozofia Projektu
> **"SunGo powstało, aby wprowadzić porządek do procesu tworzenia aplikacji w języku Go. Wierzę, że przejrzysta struktura projektu i zoptymalizowane pliki binarne są fundamentem profesjonalnego oprogramowania."**

#### ⚡ Wygoda w stylu JetBrains
SunGo dąży do przeniesienia komfortu znanego z płatnych środowisk (IDE) do lekkiego edytora VS Code:
* **Debugowanie bez konfiguracji:** Automatycznie generuje i aktualizuje plik `launch.json`. Zapomnij o ręcznym wpisywaniu ścieżek, by uruchomić debugger.
* **Inteligentny kontekst:** Wszystkie akcje specyficzne dla Go (Build, Run, Test, Sign) są tam, gdzie ich potrzebujesz — na pasku statusu, nad edytorem i w menu pod prawym przyciskiem.
* **Automatyczne porządki:** Od `go mod tidy` po czyszczenie folderu `/bin`, SunGo zajmuje się powtarzalnymi zadaniami, pozwalając Ci skupić się na samym kodzie.
- **Analiza Rozmiaru Binarki** – Inteligentny licznik na pasku stanu, który porównuje wagę Twojego pliku `.exe` z poprzednim buildem. Od razu widzisz efekty optymalizacji.

---

### 🌟 Dlaczego SunGo? (Gopher Rules)
* **Binarna Tożsamość:** Każdy plik `main.go` otrzymuje unikalny nagłówek projektu zakodowany binarnie. Twój kod, Twój cyfrowy podpis.
* **Wydajność Przede Wszystkim:** Automatycznie stosuje flagi linkera `-s -w`, usuwając zbędne dane debugowania – Twoje binarki są do 40% mniejsze.
* **Gotowość do Testów (TDD):** Każdy projekt startuje z wygenerowanym plikiem `main_test.go`. Nie tylko pisz kod – od razu go sprawdzaj.

![Wersja Marketplace](https://img.shields.io/visual-studio-marketplace/v/SunRiver-LotharTeaM.sungo-project-manager?label=wersja&color=orange)

## 📖 Spis treści
* [PL: Wymagania i Instalacja](#-wymagania-i-instalacja)
* [PL: Instrukcje i szczegółowe użytkowanie](#-instrukcje-i-szczegółowe-użytkowanie)
* [PL: SunGO PAD – Visual Status Feedback](#-sungo-pad--visual-status-feedback)
* [PL: Linux – Konfiguracja udev](#-linux--konfiguracja-sungo-pad-reguły-udev)
* [PL: Co nowego (v2.29.0) – Stan pracy na LED pada i aktualizacje narzędzi](#-co-nowego-v2290--stan-pracy-na-led-pada-i-aktualizacje-narzędzi)
* [PL: Co nowego (v2.28.0) – Hologramy dla kolejnych narzędzi, Go RUN i -race](#-co-nowego-v2280--hologramy-dla-kolejnych-narzędzi-go-run-i--race)
* [PL: Co nowego (v2.27.0) – Hologram na padzie i nowy Gophersun](#-co-nowego-v2270--hologram-na-padzie-i-nowy-gophersun)
* [PL: Co nowego (v2.26.0) – Gopher: Issues, stan repo i ostatnie buildy](#-co-nowego-v2260--gopher-issues-stan-repo-i-ostatnie-buildy)
* [PL: Co nowego (v2.25.0) – Tłumaczenia (i18n)](#-co-nowego-v2250--tłumaczenia-i18n)
* [PL: Co nowego (v2.24.0) – Sprawdzanie podatności i bezpieczniejsze panele](#-co-nowego-v2240--sprawdzanie-podatności-i-bezpieczniejsze-panele)
* [PL: Co nowego (v2.23.1) – Aplikacja linuksowa z ikoną](#-co-nowego-v2231--aplikacja-linuksowa-z-ikoną)
* [PL: Co nowego (v2.23.0) – Osobny przycisk Androida](#-co-nowego-v2230--osobny-przycisk-androida)
* [PL: Co nowego (v2.22.0) – Zdalny build APK Androida](#-co-nowego-v2220--zdalny-build-apk-androida)
* [PL: Co nowego (v2.21.0) – Zdalny build przez SSH (Linux ⇄ Windows)](#-co-nowego-v2210--zdalny-build-przez-ssh-linux--windows)
* [PL: Co nowego (v2.18.0) – Przypisywalny ENC0 i Pary Funkcji Enkoderów](#-co-nowego-v2180--przypisywalny-enc0-i-pary-funkcji-enkoderów)
* [PL: Co nowego (v2.17.0) – Ikony Statusu na MacroPAD II i Niezawodność Komunikacji](#-co-nowego-v2170--ikony-statusu-na-macropad-ii-i-niezawodność-komunikacji)
* [PL: Co nowego (v2.16.0) – Trzy Nowe Narzędzia Analizy Kodu Go](#-co-nowego-v2160--trzy-nowe-narzędzia-analizy-kodu-go)
* [PL: Co nowego (v2.15.0) – Ikona .exe Windows i Wybór Ikony Projektu](#-co-nowego-v2150--ikona-exe-windows-i-wybór-ikony-projektu)
* [PL: Co nowego (v2.14.0) – Pakowanie Linux (.deb / .rpm / AppImage)](#-co-nowego-v2140--pakowanie-linux-deb--rpm--appimage)
* [PL: Co nowego (v2.13.0) – Oficjalny Gopher Go i Ekran Powitalny](#-co-nowego-v2130--oficjalny-gopher-go-i-ekran-powitalny)
* [PL: Co nowego (v2.12.0) – Testowanie Fuzz](#-co-nowego-v2120--testowanie-fuzz)
* [PL: Co nowego (v2.11.0) – Pokrycie Testami, Benchmarki i Graf Zależności](#-co-nowego-v2110--pokrycie-testami-benchmarki-i-graf-zależności)
* [PL: Co nowego (v2.10.0) – Unikalne przypisania klawiszy i adaptacyjny styl etykiet](#-co-nowego-v2100--unikalne-przypisania-klawiszy-i-adaptacyjny-styl-etykiet)
* [PL: Co nowego (v2.9.0) – Wbudowany Generator Dokumentacji](#-co-nowego-v290--wbudowany-generator-dokumentacji)
* [PL: Co nowego (v2.8.0) – Lokalna wyszukiwarka dokumentacji i odświeżenie UI](#-co-nowego-v280--lokalna-wyszukiwarka-dokumentacji-i-odświeżenie-ui)
* [PL: Co nowego (v2.7.9) – Nawigacja po funkcjach i poprawki stabilności enkodera](#-co-nowego-v279--nawigacja-po-funkcjach-i-poprawki-stabilności-enkodera)
* [PL: Co nowego (v2.7.1) – Optymalizacja obsługi kolejek i wydajności](#-co-nowego-v271--optymalizacja-obsługi-kolejek-i-wydajności)
* [PL: Co nowego (v2.7.0) - Optymalizacja kreatora szablonów Git](#-co-nowego-v270--optymalizacja-kreatora-szablonów-git)
* [PL: Co nowego (v2.6.2) – Inteligentne wykrywanie i panel braku urządzenia](#co-nowego-v262--inteligentne-wykrywanie-i-panel-braku-urządzenia)
* [PL: Co nowego (v2.6.0) – Personalizacja peryferiów i trwałość konfiguracji](#co-nowego-v260--personalizacja-peryferiów-i-trwałość-konfiguracji)
* [PL: Co nowego (v2.5.0) – Zaawansowane sterowanie sprzętem i silnik lokalizacji](#co-nowego-v250--zaawansowane-sterowanie-sprzętem-i-silnik-lokalizacji)
* [PL: Co nowego (v2.4.5) – Konfiguracja enkoderów obrotowych](#co-nowego-v245--konfiguracja-enkoderów-obrotowych)
* [PL: Co nowego (v2.4.3) – Automatyczne aktualizacje firmware i OTA](#co-nowego-v243--automatyczne-aktualizacje-firmware-i-ota)
* [PL: Co nowego (v2.4.0) – Personalizacja SunGO PAD II](#-co-nowego-v240--personalizacja-sungo-pad-ii)
* [PL: Co nowego (v2.3.8) – SunGO PAD v2 i Adaptacyjne UI](#-co-nowego-v238--sungo-pad-v2-i-adaptacyjne-ui)
* [PL: Co nowego (v2.3.0) – Udoskonalone analizy kodu](#-co-nowego-v230--udoskonalone-analizy-kodu)
* [PL: Co nowego (v2.1.0) – Panel Code Review](#-co-nowego-v210--panel-code-review)
* [PL: Co nowego (v2.0.0) – Github Templates](#-co-nowego-v200--github-templates)
* [PL: Co nowego (v1.9.1) – Ulubione projekty i Go Doc Viewer](#-co-nowego-v191--ulubione-projekty-i-przeglądarka-go-doc)
* [PL: Co nowego (v1.8.3) – Asystent Gopher](#-co-nowego-v183--asystent-gopher)
* [PL: Kluczowe Funkcje](#-kluczowe-funkcje)

---

## 📦 Wymagania i Instalacja

Przed zainstalowaniem wtyczki SunGo Project Manager upewnij się, że poniższe narzędzia są dostępne w Twoim systemie. Wszystkie są wymagane do pełnej funkcjonalności (budowanie, linting, biblioteki GUI, komunikacja z PAD).

### 1. Visual Studio Code
Wtyczka działa wewnątrz VS Code.  
🔗 [Pobierz VS Code](https://code.visualstudio.com/)

### 2. Oficjalna wtyczka Go dla VS Code (gopls)
Zapewnia obsługę serwera językowego, IntelliSense oraz integrację z `gopls`. Zainstaluj bezpośrednio z VS Code Marketplace.  
🔗 [Wtyczka Go dla VS Code](https://marketplace.visualstudio.com/items?itemName=golang.go)

### 3. Kompilator Go
Wymagany do budowania i uruchamiania projektów.  
🔗 [Pobierz Go](https://go.dev/dl/)

### 4. Kompilator GCC – MSYS2  MinGW-w64 (Windows) / Native GCC (Linux)
Wymagany do budowania natywnych bibliotek GUI takich jak **Fyne** i **Raylib**, które korzystają z CGO.  
* **Windows (Automatycznie):** - Nie musisz już instalować GCC ręcznie. Jeśli SunGo wykryje jego brak, po prostu kliknij **"Zainstaluj GCC (MSYS2)"** w Dashboardzie (HOME). Rozszerzenie pobierze i skonfiguruje środowisko za Ciebie.
* **Linux (Ręcznie):** Zainstaluj zestaw narzędzi GCC za pomocą menedżera pakietów:
    * *Ubuntu/Debian:* `sudo apt update && sudo apt install build-essential`
    * *Arch Linux:* `sudo pacman -S base-devel`
    * *Fedora:* `sudo dnf groupinstall "Development Tools"`

### 5. PowerShell 7 (Core) (Windows)
SunGo korzysta ze skryptów PowerShell do automatyzacji zadań. Wymagana jest wersja 7 (edycja Core).  
🔗 [Pobierz PowerShell 7](https://github.com/PowerShell/PowerShell/releases/latest)

### 6. Git
Wymagany do integracji z kontrolą wersji i zarządzania zależnościami.  
🔗 [Pobierz Git](https://git-scm.com/downloads)

### 7. (Opcjonalnie) Biblioteki GUI dla Go
Jeśli Twój projekt korzysta z interfejsów graficznych, zainstaluj odpowiednią bibliotekę:

| Biblioteka | Zastosowanie | Instalacja |
|---|---|---|
| **Fyne** | Wieloplatformowy toolkit GUI | `go get fyne.io/fyne/v2` |
| **Raylib-go** | Framework do gier i multimediów | `go get github.com/gen2brain/raylib-go/raylib` |

> Obie biblioteki wymagają GCC (krok 4) do kompilacji przez CGO.

### ✅ Szybka lista kontrolna

```
[ ] VS Code zainstalowany
[ ] Oficjalna wtyczka Go (gopls) zainstalowana
[ ] Kompilator Go zainstalowany i dostępny w PATH
[ ] GCC dla CGO: MSYS2 na Windows (przycisk Install GCC na Home) / natywny gcc na Linuksie
[ ] PowerShell 7 (Core) zainstalowany
[ ] Git zainstalowany
[ ] (Opcjonalnie) Fyne / Raylib-go dla projektów GUI
```

### Instalacja SunGo Project Manager
Wyszukaj **„SunGo Project Manager"** w panelu Rozszerzeń VS Code lub zainstaluj bezpośrednio z Marketplace:  
🔗 [SunGo Project Manager na VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=SunRiver-LotharTeaM.sungo-project-manager)

---

## 🎛 SunGO PAD – Visual Status Feedback

<p align="center">
  <img src="https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/0facbd3/efd9d1f/a959bed88632c98c1ec184462e2b05a6.jpg" width="240" alt="Idle State">
  <img src="https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/419a0c0/78fd922/4264b947ca652cadcdb72a558fb1f0d4.jpg" width="240" alt="RUN State - Green">
  <img src="https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/d43865b/3a57d46/e45fbf12ef4d64c0e2d30cfce2db251b.jpg" width="240" alt="Error State - Red">
</p>

Fizyczny **SunGO PAD** zapewnia natychmiastowy feedback wizualny w czasie rzeczywistym poprzez HID RAW. Kolory klawiszy odzwierciedlają aktualny stan procesu (RUN, BUILD, LINTER, ERROR) bez konieczności patrzenia w terminal.

- ⚪ **Idle** – system gotowy do pracy
- 🟢 **Green** – RUN / Build zakończony sukcesem
- 🔴 **Red** – błąd lintera lub kompilacji

Na MacroPAD II z firmware 7.0.0 lub nowszym LCD pokazuje też wynik każdego narzędzia jako hologram przez 5 sekund: 🟢 sukces, 🟡 uwagi albo 🔴 błąd, z maksymalnie trzema wierszami szczegółów.

### 🔀 Przełączanie systemu (Windows / Linux)
Naciśnij jednocześnie **klawisze 1+7+9** (VS Code + Build + Test) aby przełączyć PAD między trybem Windows a Linux:

| Kombinacja | Efekt | Sygnalizacja |
|---|---|---|
| 1+7+9 | Przełącz na Linux | 🔴 3 czerwone mignięcia |
| 1+7+9 ponownie | Przełącz na Windows | 🔵 3 niebieskie mignięcia |

> Wybrany tryb jest zapisywany trwale w pamięci flash PAD-a i pozostaje po odłączeniu zasilania. Domyślny tryb to Windows.

> ⚠️ Po aktualizacji do firmware 7.0.1 lub nowszego tryb jednorazowo wraca do Windows. Na Linuksie naciśnij raz **1+7+9** po aktualizacji.

> **Ważne:** Wtyczka SunGo działa w pełni autonomicznie. Posiadanie fizycznego PAD-a nie jest wymagane, ale znacząco podnosi komfort pracy poprzez fizyczne przyciski sterujące i sygnalizację LED.

### 🔧 Firmware & Build
Szczegółowe instrukcje flashowania oraz informacje o budowie SunGO PAD znajdują się na oficjalnym forum:  
🔗 [https://forum.lothar-team.pl/viewtopic.php?t=1092](https://forum.lothar-team.pl/viewtopic.php?t=1092)

Firmware MacroPAD II aktualizujesz prosto z wtyczki: otwórz ustawienia pada i użyj **Firmware Update**. Pliki firmware i changelog firmware są na GitHubie:  
🔗 [SunGO PAD v2 – firmware i changelog](https://github.com/SunDUINO/SunGo-Project_Manager-relase/tree/main/hardware/SunGO_PAD_v2)

---

## 🐧 Linux – Konfiguracja SunGO PAD (reguły udev)

Na Linuxie dostęp do urządzeń HID RAW wymaga jednorazowej konfiguracji uprawnień. Bez niej pad zostanie wykryty, ale LEDy i komendy nie będą działać.

**1. Otwórz terminal (`Ctrl+Alt+T`) i utwórz plik reguł:**
```bash
sudo nano /etc/udev/rules.d/99-sungo-pad.rules
```

**2. Wpisz następujące linie:**
```
# SunGO MacroPAD I
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="4050", MODE="0666"
# SunGO MacroPAD II
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="cafe", ATTRS{idProduct}=="5050", MODE="0666"
```

**3. Zapisz (`Ctrl+O`, `Enter`) i wyjdź (`Ctrl+X`)**

**4. Przeładuj reguły i podłącz pad ponownie:**
```bash
sudo udevadm control --reload-rules && sudo udevadm trigger
```

> ✅ To jednorazowa konfiguracja. Reguła pozostaje aktywna po restarcie systemu.  
> 💡 Po zapisaniu reguł odłącz i podłącz pad ponownie.  
> 🔁 Pamiętaj nacisnąć **1+7+9** na padzie aby przełączyć w tryb Linux (🔴 3 czerwone mignięcia = tryb Linux aktywny).

---

### 🚀 Co nowego (v2.29.0) – Stan pracy na LED pada i aktualizacje narzędzi

Wersja `v2.29.0` sprawia, że pad pokazuje, które narzędzie pracuje, a SunGo podpowiada aktualizacje narzędzi. Stan pracy na LED wymaga nowego **firmware 7.1.0** (aktualizacja w ustawieniach pada, **Firmware Update**); reszta działa z firmware 7.0.2.

* **💡 Stan pracy na LED pada:** gdy narzędzie pracuje, świeci tylko jego klawisz i łagodnie oddycha w kolorze pracy, a pozostałe klawisze gasną – widać więc, *że* coś pracuje i *które* to narzędzie: **Go BUILD** (klawisz 7), **IMPORT ALL** (5), **Go FMT** (4), **Go RUN** (6), **TEST** (9) i **Sign** (8). Przy shell integration **Go RUN** oddycha aż do prawdziwego końca programu. **Code Review** nie ma klawisza, więc powoli oddychają razem klawisze 1–9. Po końcu narzędzia klawisze wracają do swoich kolorów; błąd dalej zmienia pad na jednolity czerwony. To łagodne oddychanie, nie miganie, i jest domyślnie włączone – wyłączysz je w ustawieniach pada (**Stan pracy na LED**), wtedy pad świeci jednym kolorem jak dotąd. Wymaga firmware 7.1.0; przy starszym opcja jest wyszarzona, a pad działa jak dotąd.
* **🌐 Zdalny build na padzie:** zdalny build (cel Linux, Android i Windows) zapala teraz pad na niebiesko jak lokalny build i pokazuje ikonę BUILD. Z firmware 7.1.0 świecą i oddychają razem tylko klawisze **7 (BUILD)** i **1 (VS Code)** – build na innym komputerze.
* **🧪 Więcej narzędzi na diodach:** **Test Coverage**, **Benchmarki**, **Fuzz Testing** (na biało) i **Podatności – govulncheck** (na żółto) zapalają teraz pad w trakcie pracy, nie tylko hologramem na końcu. Nie mają własnego klawisza, więc z firmware 7.1.0 oddychają razem klawisze 1–9.
* **📦 Package for Linux na padzie:** niebieski w trakcie budowania paczek, potem hologram z wynikiem – zielone **PKG OK** z formatami i nazwą pliku, żółty, gdy zbudowała się tylko część formatów, czerwony z pierwszym błędem.
* **⬆️ Aktualizacje narzędzi na belce:** pozycja **SunGO** robi się żółta – **SunGO: ✓ OK ⬆N** – gdy są aktualizacje Go (poprawki w Twojej linii; nowa linia jest tylko informacją), PowerShell 7, gcc z MSYS2, govulncheck, goversioninfo i nfpm. Po najechaniu widać obecną → nową wersję z linkiem **Aktualizuj**. Nic nie aktualizuje się samo; sprawdzanie najwyżej raz dziennie, bez sieci nic się nie pokazuje, a wyłączysz je ustawieniem `sungo.tools.checkUpdates`.
* **🧹 Naprawione:** pad mógł zostać na stałe w kolorze pracy (np. po cross-compile zablokowanym przez CGO albo po nieoczekiwanym błędzie narzędzia). Teraz zawsze wraca do swoich kolorów po końcu narzędzia.

> 💡 Wszystkie szczegóły są w `CHANGELOG.md`.

---

### 🚀 Co nowego (v2.28.0) – Hologramy dla kolejnych narzędzi, Go RUN i -race

Wersja `v2.28.0` sprawia, że pad działa pewniej i pokazuje więcej wyników. Działa z obecnym **firmware 7.0.2** – aktualizacja firmware nie jest potrzebna.

* **🛸 Więcej hologramów na padzie:** Test Coverage (procent, na żółto poniżej nowego ustawienia `sungo.coverage.minPercent`), Podatności (govulncheck: `0 vulns` albo liczba znalezionych), Benchmarki (liczba, czas i największa zmiana) i Fuzz Testing (liczba wykonań albo test, który się wysypał) pokazują teraz wynik na padzie, tak jak Build i Test.
* **▶️ Go RUN wie, kiedy program się kończy:** SunGo Terminal korzysta z shell integration VS Code, więc belka pokazuje **Go RUNNING...** aż do prawdziwego końca programu – także serwerów i programów z GUI. Pad pokazuje **RUN OK** z czasem działania, *stopped (Ctrl+C)* albo prawdziwy kod wyjścia, panic lub `plik:linia` błędu kompilacji. Ponowne Go RUN uruchamia program od nowa. Bez shell integration Go RUN działa jak dotąd.
* **🏁 -race w testach:** pole **-race** w Centrum Testów (albo komenda w palecie) uruchamia `go test -race`. Wykryty wyścig to czerwony pasek **DATA RACE** z plikiem i linią oraz hologram **RACE** na padzie. Bez gcc SunGo proponuje instalację MSYS2 z Home.
* **✅ SunGO: ✓ OK na belce statusu:** zaraz za **ABC** zielona pozycja mówi, że wszystkie narzędzia są na miejscu. Gdy brakuje Go, gcc albo PowerShell 7, robi się czerwona (**⚠ 2 braki**), chwilę miga, po najechaniu pokazuje braki z linkami **Instaluj**, a kliknięcie otwiera Home.
* **🔒 Bezpieczniejsza aktualizacja firmware:** pobrany `.uf2` jest sprawdzany sumą SHA-256 z manifestu, zanim pad przejdzie w tryb bootloadera. Uszkodzony plik nie trafi na pad.
* **🪟 Jedno okno, jeden pad:** przy kilku oknach VS Code pad obsługuje tylko okno używane ostatnio. Koniec z podwójnymi akcjami enkoderów i przeskakiwaniem pada między oknami.
* **🧹 Pod maską:** to, co potrafi pad, jest ustalane w jednym miejscu (model + wersja firmware), a logikę pilnuje dużo więcej testów automatycznych.

> 💡 Wszystkie szczegóły są w `CHANGELOG.md`.

---

### 🚀 Co nowego (v2.27.0) – Hologram na padzie i nowy Gophersun

Wersja `v2.27.0`, razem z **firmware 7.0.0**, wyświetla wyniki narzędzi na LCD pada i wprowadza do panelu zupełnie nowego Gophera.

* **🛸 Wyniki na padzie:** gdy narzędzie kończy pracę, MacroPAD II pokazuje przez 5 sekund hologram z kolorowym tytułem (🟢 sukces, 🟡 uwagi, 🔴 błąd) i do trzech wierszy, np. rozmiar binarki, `14/14 passed` albo `main.go:42`. Działa to dla Go Build, Go Fmt, Import All, Test, go vet, Code Review i Sign, a także dla Remote Build na Linuksa, Windows i Androida oraz instalacji przez adb. MacroPAD I i starszy firmware pokazują tylko ikonę narzędzia, jak dotąd.
* **🐞 Issues na padzie:** nowe issues z GitHuba pojawiają się jako krótki hologram z numerem i tytułem. Czeka on, aż wynik narzędzia będzie na ekranie pełne 5 sekund.
* **🐹 Nowy Gophersun:** futrzasta postać z warstw obrazu, z własną animacją każdego stanu, przerywnikami w bezczynności (ziewanie, przeciąganie, kawa, sen) i reakcjami na GitHuba i kliknięcia. Animacja zatrzymuje się, gdy panel jest ukryty, co oszczędza procesor.
* **🎬 Więcej scen i żartów:** go mod tidy, Import All i Code Review mają własne sceny, a podczas pracy Gopher opowiada żarty o tym, co właśnie robi. Dymek nie przesuwa już Gophera przy zmianie tekstu.
* **🧪 Uczciwe wyniki testów:** Gopher reaguje teraz na wynik testów, podaje pierwszy nieudany test i czeka na ich faktyczny koniec. Centrum Testów liczy każdy test, także przy dużych przebiegach.
* **🎨 Go Fmt:** działa teraz bez terminala, dzięki czemu zna swój wynik. Lista sformatowanych plików trafia do panelu wyjścia **SunGo: Build**.
* **📊 Binary Analyzer:** raport pokazuje szacunkowe rozmiary, opisy pod wykresem pokazują i ukrywają wycinki, Go Runtime jest domyślnie ukryty, a procenty liczone są z bajtów w pliku. `External C / Libs` to teraz **Inne (nierozpoznane)** albo **C/C++ (cgo)**, gdy binarka używa cgo.
* **🧭 Interface Navigator:** Refresh mówi, co znaleziono, i pokazuje ramkę pod Gopherem. Liczone są osadzone structy i interfejsy, a fałszywe „No implementations found” zniknęły.
* **🧹 Porządki:** z Home zniknęła ikona 🐹, a z palety komenda **Gopher Wisdom**. Porady o Go daje dymek albo przycisk w panelu Gophera.

> 💡 Wszystkie szczegóły są w `CHANGELOG.md`.

---

### 🚀 Co nowego (v2.26.0) – Gopher: Issues, stan repo i ostatnie buildy

Wersja `v2.26.0` zmienia panel **Gopher Assistant** w mały pulpit projektu. Wszystko, po co dotąd trzeba było zaglądać do folderu `bin`, do Source Control albo na GitHuba, jest teraz pod Gopherem.

* **📦 Ostatnie buildy:** najnowszy build dla każdego systemu znalezionego w `bin/` – 🪟 Windows, 🐧 Linux (binarka albo AppImage) i 🤖 Android (APK) – z wersją i informacją, jak dawno powstał. Build w innej wersji niż ta w `main.go` jest na **pomarańczowo**, więc od razu widać, co trzeba przebudować. Build starszy niż ostatnia zmiana kodu Go dostaje pomarańczowe **⚠**, a **zmiana rozmiaru** względem poprzedniego builda jest pokazana jako `+30%` / `-2%`. Nagłówek mówi, czy wersja z `main.go` ma już wpis w **CHANGELOG.md** – przydatne przed wydaniem. Kliknięcie wiersza pokazuje plik w folderze, kliknięcie tytułu otwiera `bin/`. Lista odświeża się sama po każdym buildzie.
* **🧩 Zależności:** w tle po cichu działa `go list -u` i pokazuje, ile bezpośrednich zależności z `go.mod` ma nowsze wersje, z `stara → nowa` dla każdej. Kliknięcie otwiera okno Zależności.
* **🌿 Stan repozytorium:** gałąź i **ostatni commit na GitHubie** (krótki numer, opis, autor, kiedy). Pod spodem albo **✓ Wszystko aktualne**, albo co czeka: 📥 nowe commity na GitHubie, ⬇ do pobrania, ⬆ do wypchnięcia, ✎ zmienione pliki. Przycisk **⇅** synchronizuje (pull + push). Przydatne, gdy nad jednym repo pracuje kilka osób – SunGo widzi push kolegi bezpośrednio na GitHubie, jeszcze zanim zrobisz fetch.
* **🐞 Issues:** otwarte issues repozytorium projektu z etykietami i liczbą komentarzy, filtr otwarte / zamknięte, odświeżanie i przycisk **＋ Nowe issue**. Kliknięcie otwiera issue na GitHubie. Wtyczka **GitHub Pull Requests and Issues** nie jest potrzebna.
* **🐹 Gopher daje znać:** **ikonka GitHuba** obok znacznika stanu pokazuje liczbę otwartych issues i **miga**, gdy są issues albo nowe commity do pobrania. Gopher mówi o tym też w dymku – ile issues jest otwartych, które są nowe i kto co wypchnął – ale nigdy w trakcie builda ani przy błędzie kompilacji.
* **🔐 Logowanie:** publiczne repozytoria działają bez logowania. Przy prywatnym wystarczy raz kliknąć ikonkę 🔒 – SunGo korzysta z konta GitHub zalogowanego już w VS Code (tego samego co Source Control) i nie przechowuje żadnych tokenów.
* **✅ Status CI:** obok gałęzi – ✅ / ❌ / ⏳ dla GitHub Actions ostatniego commita. Kliknięcie otwiera przebieg; Gopher daje znać, gdy CI padnie albo przejdzie.
* **🔀 Pull Requesty:** otwarte PR nad issues, a **prośby o Twoje review** na górze (👀) – i dymek od Gophera przy każdej nowej.
* **📊 Dzień Gophera:** dzisiejsze buildy, błędy kompilacji, testy i uruchomienia w pasku stanu – i słowo od Gophera o pierwszym zielonym buildzie, długiej serii błędów albo okrągłej liczbie buildów.

* **⚠ Projekty specjalne:** druga grupa w widoku projektów, obok **★ Ulubionych**, oznaczona **fioletowym trójkątem z wykrzyknikiem** – na projekty, które wymagają szczególnej uwagi. Projekt dodajesz przyciskiem **⚠** obok gwiazdki (albo z menu pod prawym przyciskiem), usuwasz przyciskiem **⊘**. Projekt może być jednocześnie ulubionym i specjalnym.

> 💡 Stan repo i Issues pojawiają się tylko w projektach z repozytorium na GitHubie; lista buildów – zawsze, gdy w `bin/` są buildy.

---

### 🚀 Co nowego (v2.25.0) – Tłumaczenia (i18n)

Wersja `v2.25.0` dodaje nowe narzędzie do tłumaczenia Twoich aplikacji – PL ⇄ EN i kolejne języki.

* **🌐 Tłumaczenia (SunGo Tools):** jeden panel do wszystkiego, co dotyczy tekstów aplikacji. Pokazuje brakujące i nieużywane tłumaczenia, teksty, których nikt nie przetłumaczył, oraz teksty wpisane wprost w kod. Kliknięcie pozycji otwiera plik na właściwej linii.
* **✨ Wygeneruj tłumaczenia:** projekt bez plików tłumaczeń dostaje je jednym kliknięciem – z gotowymi podstawowymi tekstami (przyciski, pytania, komunikaty, menu) i wszystkim, co potrzebne do przełączania języka. Podgląd pokazuje każdą zmianę, zanim cokolwiek zostanie zapisane.
* **✂️ Wyciąganie tekstów:** tekst wpisany wprost w kod można przenieść do plików tłumaczeń pojedynczo, zawsze z podglądem.
* **🤖 Tłumaczenie brakujących tekstów:** najpierw z tekstów przetłumaczonych już w innych Twoich projektach i z własnego słownika, potem przez AI (Gemini, OpenAI albo lokalna Ollama). Wyniki AI są oznaczone *do sprawdzenia*, dopóki ich nie zaakceptujesz. Po wpisaniu klucza API wybierasz model z krótkiej listy najnowszych.
* **🚀 Kreator projektu:** nowa opcja **Utwórz pliki tłumaczeń** – nowy projekt startuje z gotowymi tłumaczeniami (PL i EN; kolejne języki można dołączyć w ustawieniach).
* **🎛️ SunGO PAD i drugie okno VS Code (F5):** gdy F5 otwiera drugie okno VS Code (np. przy pisaniu rozszerzenia do VS Code), pad jest przekazywany temu oknu i wraca do głównego po jego zamknięciu. Wcześniej oba okna sięgały po pad naraz i drugie okno często samo się zamykało zaraz po starcie.

> 📖 **[Tłumaczenia (i18n) – Instrukcja](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_translations.md)**

---

### 🚀 Co nowego (v2.24.0) – Sprawdzanie podatności i bezpieczniejsze panele

* **🛡️ Zależności › Sprawdź podatności:** jednym kliknięciem pokazuje znane podatności, z których Twój kod faktycznie korzysta, razem z wersją, do której warto zaktualizować. Brakujące narzędzie do sprawdzania instaluje się jednym kliknięciem.
* **🔒 Bezpieczniejsze panele:** wszystkie panele SunGo uruchamiają teraz tylko własne skrypty, a ścieżki plików z nietypowymi znakami nie psują już ich przycisków.
* **🐹 Poprawki:** **Mądrość Gophera** działa z palety poleceń, a przycisk **Clear** w Git Templates znowu czyści log.

---

### 🚀 Co nowego (v2.23.1) – Aplikacja linuksowa z ikoną

* **🖼️ Remote Build › Linux Output:** oprócz samej binarki zdalny build linuksowy może teraz zrobić **AppImage** albo **tar.gz z `install.sh`** — oba z ikoną projektu (`media/icon.png`) i plikiem `.desktop`, więc program pojawia się w menu z własną ikoną zamiast domyślnej.

---

### 🚀 Co nowego (v2.23.0) – Osobny przycisk Androida

* **📱 Zdalny build (SSH → Android):** build APK Androida ma teraz własny przycisk w SunGo Tools, obok **Zdalny build (SSH → Linux)** — jedno kliknięcie buduje APK i kopiuje go do `bin/android/`. Pojawia się, gdy Zdalny build jest włączony, host to Linux, a projekt ma folder `android/`.

---

### 🚀 Co nowego (v2.22.0) – Zdalny build APK Androida

Wydanie `v2.22.0` rozszerza Zdalny build: APK Androida jest budowany na hoście Linux i trafia do projektu, binarki mają wersję w nazwie, a projekty z `webview_go` budują się na nowych dystrybucjach Linuksa.

* **📱 APK Androida na hoście Linux:** dla projektów z projektem Gradle w `android/` pozycja **Zbuduj APK Androida** uruchamia na hoście Twój `build_android.sh` i kopiuje nowy APK do `bin/android/`; **Zainstaluj (adb)** wgrywa go na podłączony telefon. Cache Gradle zostaje na hoście, więc kolejne buildy są szybkie.
* **🏷️ Wersja w nazwie:** pobierane binarki mają nazwy jak przy zwykłym buildzie, np. `bin/linux/SunVT220_v01.10.00`.
* **🐧 webview_go na nowych dystrybucjach Linuksa:** zwykłe **Go Build / Go RUN / Go Vet** na Linuksie (i zdalny build na hoście Linux) same kierują `webkit2gtk-4.0` na `4.1`, gdy system ma tylko `4.1` (Debian 13, Ubuntu 24.04+) — koniec z `Package webkit2gtk-4.0 was not found`.

> 📖 **[Zdalny build przez SSH – Instrukcja konfiguracji i użytkowania](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_remoteBuild.md)**

---

### 🚀 Co nowego (v2.21.0) – Zdalny build przez SSH (Linux ⇄ Windows)

Wydanie `v2.21.0` pozwala zbudować projekt na innym komputerze przez SSH bez wychodzenia z VS Code — na Windows dostajesz build linuksowy, na Linuksie windowsowy `.exe`. Przydatne dla projektów z CGO / GUI (Ebitengine, Fyne, raylib, webview…), których nie da się skompilować skrośnie.

* **☑️ Wyłączone, dopóki nie potrzebujesz:** włączasz checkboxem **Remote Build › Enabled** w ustawieniach (Ctrl+,). Narzędzie pojawia się wtedy w SunGo Tools jako **Zdalny build (SSH → Linux)** (VS Code na Windows) albo **Zdalny build (SSH → Windows)** (VS Code na Linuksie); **Target OS** pozwala wymusić kierunek.
* **🔁 Jak to działa:** SunGo przesyła strumieniem źródła (`go.mod`, `go.sum` i foldery ze źródłami — bez `bin/`, `media/`, `*.md` itd.) systemowym `tar` przez `ssh` na host, uruchamia tam `go vet` i `go build -v`, a binarkę kopiuje z powrotem do **`bin/linux/<projekt>`** albo **`bin/windows/<projekt>.exe`**. Host Windows potrzebuje wbudowanego **serwera OpenSSH**.
* **📋 Klikalne błędy i postęp na żywo:** wynik na żywo w panelu Output **SunGo: Remote Build**, zdalne ścieżki zamieniane na lokalne pliki (klikalne, także w **Problems**), bieżący etap w powiadomieniu (z **Anuluj**) i jako spinner na pasku stanu.
* **⚙️ Ustawienia w Ctrl+,:** sekcja **SunGo – Remote Build (SSH)** — Host, User, Port, zdalny folder (domyślnie `~/build/${project}`), ścieżka Go (puste = `/usr/local/go/bin` na Linuksie, `C:\Program Files\Go\bin` na Windows), `GOTOOLCHAIN`, `go vet` oraz opcje tylko dla Linuksa (automatyczny shim webkit2gtk-4.0 → 4.1 dla `webview_go`, domyślnie włączony, `.tar.gz` zachowujący bit wykonywalności). Gdy host nie jest jeszcze ustawiony, pierwsze uruchomienie samo otwiera te ustawienia.
* **🔒 Twoje połączenie zostaje u Ciebie:** ustawienia mają scope `machine` — zapisywane tylko w ustawieniach użytkownika VS Code na tym komputerze, nie w `.vscode/` projektu i nie w paczce rozszerzenia. Wyłącznie SSH z kluczem (`BatchMode`) — bez haseł.

> 📖 **[Zdalny build przez SSH – Instrukcja konfiguracji i użytkowania](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_remoteBuild.md)**

---

### 🚀 Co nowego (v2.18.0) – Przypisywalny ENC0 i Pary Funkcji Enkoderów

Wydanie `v2.18.0` razem z **firmware MacroPAD II `6.8.0`** pozwala skonfigurować enkoder (ENC0) i upraszcza ustawianie enkoderów do wyboru jednej pary funkcji na pokrętło.

* **🎛️ ENC0 – Rolka myszy lub Przypisz:** Nowy przełącznik w panelu enkoderów. **Rolka myszy** (domyślnie) zachowuje sprzętowe przewijanie, które działa w każdej aplikacji, także bez VS Code. **Przypisz** pozwala nadać ENC0 własną funkcję, tak jak ENC1. Wymaga firmware `6.8.0` lub nowszego — na starszym firmware przełącznik jest nieaktywny, a ENC0 zostaje rolką.
* **🔗 Pary funkcji zamiast osobnych list CW / CCW:** Każdy enkoder ma teraz jedną listę par — Powiększ/pomniejsz, Przewijanie widoku, Kursor góra/dół, Strona w górę/w dół, Następna/poprzednia funkcja, Wcięcie/cofnij wcięcie, Ponów/cofnij oraz Następny/poprzedni błąd. Podpowiedź pod listą pokazuje, co robi każdy kierunek, a **⇄ Odwróć kierunek** zamienia CW z CCW.
* **🚫 Bez zdublowanych przypisań:** Para użyta na jednym enkoderze znika z listy drugiego — ta sama zasada, która obowiązuje już dla klawiszy A / B / C. ENC0 rezerwuje swoją parę tylko w trybie Przypisz.
* **🖱️ Nowa akcja – Przewijanie widoku:** Przewija edytor jak rolka myszy (3 linie na klik) bez przesuwania kursora. To domyślna funkcja ENC0 w trybie Przypisz, więc zmiana trybu nie jest zaskoczeniem.
* **🛡️ Bezpieczny powrót:** ENC0 wraca do trybu rolki przy każdym ponownym podłączeniu pada i po zamknięciu VS Code; wtyczka sama przywraca tryb Przypisz przy następnym połączeniu. Dotychczasowe ustawienia ENC1 zostają zachowane.

> 🔧 Zaktualizuj pad do firmware **6.8.0** przez wbudowane OTA w panelu ustawień MacroPAD II.

---

### 🚀 Co nowego (v2.17.0) – Ikony Statusu na MacroPAD II i Niezawodność Komunikacji

Wydanie `v2.17.0` domyka temat ikon na **MacroPAD II**: akcje wywoływane z belki statusu VS Code pokazują teraz tę samą ikonę na LCD, co naciśnięcie fizycznego klawisza, wraz z poprawkami niezawodności obsługi klawiszy i błędem tłumaczenia.

* **📟 Akcje z belki statusu pokazują teraz ikony na LCD:** New Project, Home, Go Fmt, Import All, Go RUN, Go Build, Sign oraz Test pokazują swoją ikonę na ekranie MacroPAD II po wywołaniu z VS Code — nie tylko po naciśnięciu fizycznego klawisza.
* **🔁 Bardziej niezawodna obsługa klawiszy:** Dodano zabezpieczenie przed zdublowanymi/nakładającymi się zdarzeniami z jednego fizycznego naciśnięcia klawisza oraz naprawiono przypadek, w którym ikona Go RUN / Test na pasku statusu mogła zablokować się na napisie "w trakcie" zamiast wrócić do normalnego stanu.
* **🌐 Poprawka tłumaczenia:** Naprawiono brakujący klucz lokalizacji, przez który etykieta Sign zawsze wyświetlała się po polsku, niezależnie od aktywnego języka edytora.

---

### 🚀 Co nowego (v2.16.0) – Trzy Nowe Narzędzia Analizy Kodu Go

Wydanie `v2.16.0` dodaje trzy samodzielne narzędzia statycznej analizy do SunGo Tools — bez konieczności instalowania zewnętrznych linterów czy narzędzi Go, zgodnie z tą samą filozofią zero-zależności co Code Metrics.

* **📦 Optymalizator Wyrównania Pól Struktur:** Skanuje każdy struct w projekcie i liczy realny padding pamięci na podstawie docelowej architektury (`sungo.build.targetArch` — 4-bajtowe słowo na `arm`, 8-bajtowe na `amd64`/`arm64`). Pokazuje dokładnie ile bajtów marnuje kolejność pól (np. "24 → 16 bajtów"), z przyciskiem **Fix** przestawiającym pola i formatującym plik jednym kliknięciem. Rekurencyjnie rozwiązuje lokalnie zdefiniowane zagnieżdżone structy; typy zewnętrzne/generyczne są jasno oznaczone jako szacunkowe zamiast być cicho zgadywane.
* **🚨 Skaner Niesprawdzonych Błędów:** Śledzi każde przypisanie do `err` i podąża za nim w przód przez funkcję — jeśli zostanie nadpisane nowym przypisaniem albo funkcja zakończy się bez jego sprawdzenia, zostaje to zgłoszone. Wykrywa też samodzielne wywołania-instrukcje lokalnie zdefiniowanych funkcji/metod zwracających `error` jako ostatnią wartość, których wynik jest całkowicie odrzucany. Analizuje wyłącznie kod zdefiniowany w Twoim projekcie — nigdy nie zgaduje w przypadku stdlib czy bibliotek zewnętrznych.
* **🧩 Nawigator Zgodności Interfejsów:** CodeLens nad interfejsami zadeklarowanymi w projekcie i typami, które je implementują — "N implementacji" nad interfejsami, "implementuje N interfejsów" nad konkretnymi typami. Kliknięcie przenosi bezpośrednio do pasującej deklaracji (przez szybki wybór, gdy dopasowań jest więcej niż jedno). Działa automatycznie na otwartych plikach Go i reindeksuje się przy zapisie; ręczny wpis "Interface Navigator" w SunGo Tools wymusza pełne przeindeksowanie po większym refaktoringu.

> 📖 **[Wyrównanie Pól Struktur – Instrukcja instalacji i użytkowania](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_structAlign.md)** · **[Skaner Niesprawdzonych Błędów – Instrukcja instalacji i użytkowania](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_errCheck.md)** · **[Nawigator Zgodności Interfejsów – Instrukcja instalacji i użytkowania](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_interfaceNav.md)**

---

### 🚀 Co nowego (v2.15.0) – Ikona .exe Windows i Wybór Ikony Projektu

Wydanie `v2.15.0` domyka temat ikon na obu platformach: pakiety Linux dostały własną ikonę w poprzednim wydaniu, a teraz to samo dotyczy plików `.exe` na Windows — plus w końcu porządny sposób na wybranie, jakiej ikony w ogóle użyć.

* **Prawdziwe ikony .exe na Windows:** SunGo osadza teraz prawdziwą ikonę w skompilowanym `.exe`, generowaną automatycznie tuż przed uruchomieniem `go build`. Nic do konfigurowania — SunGo konwertuje PNG projektu na `.ico` i podlinkowuje go w tle.
* **Sprytne cache'owanie:** Wygenerowany plik zasobów jest przebudowywany tylko wtedy, gdy ikona albo metadane projektu faktycznie się zmienią, więc zwykłe, iteracyjne buildy nie są spowalniane. Cache siedzi po cichu w `.vscode/`.
* **Nigdy nie blokuje builda:** Jeśli wymagane narzędzie (`goversioninfo`) nie jest zainstalowane, SunGo pokazuje jednorazowy dialog z dokładną komendą instalacji — build i tak kończy się normalnie, tylko bez ikony, dopóki go nie zainstalujesz.
* **Wybór ikony w Kreatorze Projektu:** Wybierz własną ikonę PNG przy tworzeniu nowego projektu, albo zostaw pole puste, żeby użyć domyślnej ikony SunGo. Cokolwiek wybierzesz, ląduje w `media/icon.png` i jest automatycznie używane zarówno przez Linux Packaging (AppImage), jak i nową ikonę `.exe` na Windows — ustawiasz raz, działa wszędzie.

---

### 🚀 Co nowego (v2.14.0) – Pakowanie Linux (.deb / .rpm / AppImage)

Wydanie `v2.14.0` domyka buildy wieloplatformowe: Windows od dawna produkuje gotowy do uruchomienia `.exe`, a teraz Linux dostaje to samo traktowanie z prawdziwymi, instalowalnymi formatami paczek.

* **Package for Linux:** Nowe narzędzie w panelu SunGo Tools, dostępne tylko przy buildzie natywnym na hoście Linux (nie przy cross-compile targetu Linux z poziomu Windows). Otwiera listę wyboru checkboxów dla `.deb`, `.rpm` i AppImage — wybierz dowolną kombinację, a SunGo zbuduje wszystkie za jednym razem.
* **Zero ręcznych metadanych:** Nazwa paczki, wersja, maintainer i opis pobierane są automatycznie z `go.mod` i `package.json`.
* **Ten sam folder wyjściowy co zawsze:** Zbudowane paczki lądują w tym samym folderze `bin/` co zwykłe binarki — bez osobnej lokalizacji do przekopywania.
* **Ustawienie domyślnych formatów:** **SunGo – Linux Packaging › Default Formats** pozwala z góry zaznaczyć, które formaty są domyślnie odhaczone przy otwarciu listy wyboru.
* **Wymagane narzędzia:** `.deb`/`.rpm` potrzebują `nfpm`; AppImage potrzebuje `appimagetool`. Jeśli któregoś brakuje, SunGo pokazuje dokładnie co uruchomić, żeby je zainstalować (bez cichych pobrań). Pełny opis w [Linux Packaging – Instrukcja instalacji i użytkowania](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_linuxPackage.md).
* **Widoczność w Dashboardzie:** Panel Installed Tools pokazuje teraz sekcję Linux Packaging (wykrywanie `nfpm` / `appimagetool`), widoczną tylko na Linuksie.

---

### 🚀 Co nowego (v2.13.0) – Oficjalny Gopher Go i Ekran Powitalny

Wydanie `v2.13.0` jest czysto wizualne: Asystent Gopher przechodzi pełny redesign dopasowujący go do oficjalnej maskotki Go, a nowy ekran powitalny wita Cię po każdej instalacji lub aktualizacji.

* **Oficjalny wygląd gophera:** Panel Asystenta Gopher pokazuje teraz turkusowe, kapsułowe ciało z małymi bocznymi uszami i kremowym pyszczkiem z widocznymi przednimi zębami — zgodnie z prawdziwym gopherem Go, zamiast poprzedniego, bardziej mysiego designu.
* **Nowa animacja bezczynności:** W stanie idle gopher mruga i "przewraca" oczami po małym okręgu zamiast siedzieć statycznie.
* **Nowa animacja błędu:** Błędy kompilacji sprawiają teraz, że oczy gophera robią się czerwone i pulsują, a nad jego głową pojawia się mały animowany płomień.
* **Nowa animacja buildu:** Podczas działania `go build`, strumień opadających `0` i `1` wypełnia ciało gophera w kolorze marki rozszerzenia, uzupełniając dotychczasowe obracające się koło zębate.
* **Ekran powitalny:** Baner powitalny pojawia się teraz automatycznie po instalacji lub aktualizacji rozszerzenia. Nowe ustawienie **SunGo – Splash Screen › Show On Every Startup** pozwala przełączyć go na wyświetlanie przy każdym uruchomieniu VS Code.

---

### 🚀 Co nowego (v2.12.0) – Testowanie Fuzz

Wersja `v2.12.0` domyka pakiet testowy SunGo o natywny fuzzer Go — naturalnego brata Coverage Viewera i Benchmark Runnera z poprzedniego wydania, dzielącego te same konwencje plików `_test.go`.

* **Panel Fuzz Testing:** Wybierz dowolną znalezioną w projekcie funkcję `FuzzXxx`, ustaw czas trwania i uruchom jeden, ograniczony czasowo przebieg — żadnych procesów w tle po zakończeniu.
* **Jasny wynik w obie strony:** Czysty przebieg pokazuje ile wykonań udało się zrobić; awaria daje dokładną ścieżkę do zapisanego wejścia, gotową do skopiowania komendę do odtworzenia tylko tego przypadku oraz wyciągnięty szczegół błędu.
* **Przykładowe testy fuzz jednym kliknięciem:** Ta sama wygoda "Generate Example Test" co przy Coverage i Benchmarks — wybierz otwarty plik i dostań szkielet testu fuzz do uzupełnienia.
* **Gotowe pod MacroPAD:** Przypisz Fuzz Testing do klawisza pada tak samo jak inne narzędzia analityczne — klawisz otwiera panel; sam przebieg zawsze startuje ręcznie, celowo.

#### 🐛 Zestawienie Fuzz Testing

| Funkcja | Opis |
| :--- | :--- |
| **Ręczne, ograniczone czasowo przebiegi** | Ty wybierasz czas trwania; żaden fuzzing nie zostaje w tle |
| **Raportowanie awarii** | Ścieżka do wejścia, jednoliniowa komenda repro, wyciągnięty szczegół błędu |
| **Generator przykładowych testów** | Szkielet `FuzzXxx` dla Twoich funkcji jednym kliknięciem |
| **Integracja z MacroPAD** | Przypisywalne do klawisza pada, obok Coverage i Benchmarks |

---

### 🚀 Co nowego (v2.11.0) – Pokrycie Testami, Benchmarki i Graf Zależności

Wersja `v2.11.0` dodaje trzy nowe narzędzia analityczne, które pomagają zrozumieć i ulepszyć projekt Go — zbudowane tak, żeby pasowały do przepływu pracy, który już znasz z budowania i profilowania.

* **Test Coverage Viewer:** Uruchamiasz zestaw testów ze śledzeniem pokrycia, widzisz pokryte i niepokryte linie podświetlone bezpośrednio w edytorze, oraz dostajesz sortowalne zestawienie pokrycia per plik, żeby od razu dostrzec luki.
* **Benchmark Runner z historią:** Uruchamiasz benchmarki jednym kliknięciem, trzymasz trwałą historię każdego przebiegu, porównujesz dowolne dwa przebiegi obok siebie oraz śledzisz na wykresie trend wydajności wybranego benchmarku w czasie.
* **Interaktywny Graf Zależności:** Przeglądasz zewnętrzne zależności modułów i wewnętrzną strukturę pakietów jako klikalne, rozwijalne grafy obok siebie. Mniejsze, jednopakietowe projekty automatycznie dostają widok na poziomie plików, pokazujący jak poszczególne pliki źródłowe się łączą.
* **Przykładowe testy jednym kliknięciem:** Zarówno Coverage Viewer, jak i Benchmark Runner potrafią wygenerować gotowe do uzupełnienia szkielety testów lub benchmarków dla Twoich funkcji — szybki sposób na rozruszenie zestawu testów w nowym projekcie.
* **Nowe snippety:** Kategoria Testing w Snippet Managerze zawiera teraz wzorce benchmarków i testów przypadków brzegowych, żeby zacząć jeszcze szybciej.

#### 🧪 Zestawienie nowych narzędzi analitycznych

| Narzędzie | Co robi |
| :--- | :--- |
| **Test Coverage Viewer** | Uruchamia testy z pokryciem, podświetla linie w edytorze, podsumowanie per plik |
| **Benchmark Runner** | Uruchamia benchmarki, trwała historia, porównanie przebiegów, wykres trendu |
| **Graf Zależności** | Interaktywne grafy zewnętrzne/wewnętrzne, automatyczny fallback na poziom plików |
| **Generator przykładowych testów** | Szkielety Test/Benchmark dla Twoich funkcji jednym kliknięciem |

---

### 🚀 Co nowego (v2.10.0) – Unikalne przypisania klawiszy i adaptacyjny styl etykiet

Wersja `v2.10.0` skupia się na bezpieczeństwie przypisań klawiszy MacroPAD oraz daje pełną kontrolę nad tym, jak panel SunGo Tools wygląda na Twoim systemie.

* **Jedno narzędzie, jeden klawisz:** Przypisanie narzędzia do klawisza MacroPAD (A, B, C, S1, S2) automatycznie usuwa je z list wyboru pozostałych klawiszy, dzięki czemu przypadkowe zdublowanie przypisania nie jest już możliwe.
* **Inteligentne rozwiązywanie konfliktów:** Jeśli starsza konfiguracja zawiera zdublowane przypisanie, SunGo automatycznie je porządkuje i jasno informuje, którego klawisza to dotyczyło — żadnych cichych niespodzianek.
* **Pełny katalog narzędzi:** Wszystkie 14 narzędzi SunGo jest teraz dostępnych do przypisania klawiszom MacroPAD, zamiast wcześniejszych 10.
* **Adaptacyjne etykiety na każdej platformie:** Naprawiono nieprawidłowe wyświetlanie znacznika przypisanego klawisza na niektórych systemach oraz dodano nową opcję "Styl etykiety w Tools", pozwalającą wybrać między samym tekstem, znacznikiem emoji lub kolorową ikoną — zależnie od tego, co najlepiej pasuje do Twojej platformy i gustu.

#### 🎛️ Zestawienie funkcji przypisań i stylu etykiet

| Funkcja | Opis |
| :--- | :--- |
| **Unikalne przypisanie** | Narzędzie może być powiązane tylko z jednym klawiszem MacroPAD naraz |
| **Auto-rozwiązywanie konfliktów** | Zdublowane, starsze przypisania są automatycznie porządkowane, wraz z powiadomieniem |
| **Styl etykiety Tools** | Wybór tekstu, znacznika emoji lub kolorowej ikony w ustawieniach pada |
| **Pełne pokrycie narzędzi** | Wszystkie 14 narzędzi SunGo dostępnych do przypisania klawiszom MacroPAD |

---

### 🚀 Co nowego (v2.9.0) – Wbudowany Generator Dokumentacji

Wersja `v2.9.0` wprowadza zaawansowany, zautomatyzowany **Generator Dokumentacji**, skanujący strukturę projektu oraz generujący gotowe do publikacji pliki Markdown w oparciu o ustalone wzorce.

* **Inteligentne Skanowanie i Analiza Nagłówków (`_runScan`):** Automatycznie pobiera dane nagłówka przez `getHeaderData()` z pliku `headerGen.ts` (Autor, Zespół, Strona, Forum, Licencja), analizuje `go.mod` przy użyciu wyrażeń regularnych (moduł i wersja Go), wykonuje `go list -json ./...` przez `execSync` z własnym parserem strumienia JSON (`_parseJsonStream`) oraz generuje przefiltrowane drzewo katalogów.
* **Strukturalny Generator Dokumentów (`_generateDocs`):** Zawsze tworzy główny plik `Docs/README.<LANG>.md`, a dokumenty `ARCHITECTURE`, `API` oraz `CONTRIBUTING` generuje na podstawie zaznaczonych opcji — ściśle według zasady "README = indeks + odnośniki". Odnośniki krzyżowe między wersjami językowymi są wstrzykiwane automatycznie tylko wtedy, gdy istnieją oba pliki.
* **Spójny Interfejs UI:** Ciemny motyw w pełni dopasowany do widoku `PadSettingsViewNoDevice` (`#1e1e1e` / `#32CD32`), czytelne sekcje A/B zdefiniowane w specyfikacji, przełącznik językowy PL/EN z opcjonalnym checkboxem "też w drugim języku" oraz podgląd drzewa katalogów w czasie rzeczywistym po wykonaniu skanu.

#### 🛠️ Zestawienie funkcji Generatora Dokumentacji

| Komponent / Akcja | Detale Implementacji | Opis |
| :--- | :--- | :--- |
| **Silnik Skanujący** | `_runScan` oraz `_parseJsonStream` | Autorski parser strumienia JSON & wyciąganie danych z `go.mod` |
| **Generator Tekstu** | `_generateDocs` | Budowanie struktury Markdown z automatycznym podlinkowaniem wersji PL/EN |
| **Interfejs UI** | Podsystem Webview | Ciemny motyw (`#1e1e1e`/`#32CD32`) z podglądem drzewa katalogów na żywo |

---

### 🚀 Co nowego (v2.8.0) – Lokalna wyszukiwarka dokumentacji i odświeżenie UI

Wersja `v2.8.0` brings wbudowany, lokalny silnik wyszukiwania w przeglądarce dokumentacji, odświeżenie identyfikacji wizualnej Kreatora Projektów na pasku stanu oraz zaawansowane optymalizacje pamięciowe podsystemu webview.

* **Lokalna wyszukiwarka dokumentacji (Client-Side):** Wbudowano wydajny, lokalny silnik wyszukiwania bezpośrednio w przeglądarce dokumentacji (`Go Doc Viewer`). Narzędzie posiada dedykowany przycisk **🔎 Szukaj** na górnej belce nawigacyjnej oraz pełne wsparcie dla skrótu klawiszowego `Ctrl+F` (lub `Cmd+F` na macOS) wewnątrz okna webview.
* **Dynamiczne podświetlanie i nawigacja po trafieniach:** Zapewnia natychmiastowe wyszukiwanie fraz w czasie rzeczywistym, wyróżnianie kolorystyczne dopasowań oraz płynne przeskakiwanie pomiędzy wynikami (`Następny` / `Poprzedni`) bez konieczności przeładowywania dokumentu czy ponownego odpytywania źródła.
* **Odświeżenie wizualne Kreatora Projektów:** Zaktualizowano etykietę na pasku stanu na **🚀 Project Creator**, tworząc spójną i rozpoznawalną oprawę wizualną łączącą pasek stanu VS Code, panele boczne rozszerzenia oraz układ fizycznego kontrolera SunGO MacroPAD.
* **Optymalizacja wydajności i zużycia pamięci Webview:** Przeprowadzono gruntowną refaktoryzację silnika przeszukiwania drzewa DOM w widokach webview. Zoptymalizowany kod drastycznie redukuje zużycie pamięci operacyjnej oraz eliminuje opóźnienia podczas pracy z obszerną dokumentacją pakietów Go.

#### 🔍 Zestawienie funkcji wyszukiwarki i poprawek UI

| Funkcja / Element | Opis | Skrót / Lokalizacja |
| :--- | :--- | :--- |
| **Wyszukiwarka Dokumentacji** | Błyskawiczne wyszukiwanie i podświetlanie fraz w dokumentacji | Górna belka `🔎 Szukaj` / `Ctrl+F` |
| **Ikona Kreatora Projektu** | Ujednolicony skrót na pasku stanu z motywem rakiety (`🚀 Project Creator`) | Pasek stanu VS Code |
| **Silnik Wyszukiwania** | Bezopóźnieniowe przeszukiwanie DOM bez obciążania pamięci | Podsystem Rdzenia Webview |

---

### 🚀 Co nowego (v2.7.9) – Nawigacja po funkcjach i poprawki stabilności enkodera

* **Nawigacja po funkcjach enkoderem:** Dodano nowe akcje `next_function` oraz `prev_function` dla pokrętła enkodera, umożliwiające szybkie przeskakiwanie pomiędzy definicjami funkcji w aktywnym pliku.
* **Naprawa jałowych raportów enkodera:** Wyeliminowano błąd, w którym zerowe raporty HID (`value === 0`) przy bezczynności były błędnie odczytywane jako obrót w lewo, co zapobiega przypadkowemu wyzwalaniu akcji (np. niechcianemu pomniejszaniu widoku).

---

### 🚀 Co nowego (v2.7.1) – Optymalizacja obsługi kolejek i wydajności

* **Przyspieszenie obsługi kolejek:** Zoptymalizowano silnik przetwarzania zdarzeń i kolejki zadań w tle. Przetwarzanie komunikatów jest teraz znacznie szybsze, co przekłada się na natychmiastową reakcję interfejsu i niższe opóźnienia.
* **Zwiększona płynność wykonania:** Udoskonalono procedury wykonawcze kolejki, zapewniając stabilny i optymalny przepływ zdarzeń bez blokowania operacji w tle przy intensywnym wywoływaniu komend.

---

### 🚀 Co nowego (v2.7.0) – Optymalizacja kreatora szablonów Git

* **Gwarancja kompletności logów w Output:** Rozwiązano problem zamrażania konsoli wyjściowej na finałowym etapie generowania projektu. Renderowanie logów zostało w pełni uniezależnione od operacji I/O na dysku, dzięki czemu komunikaty o powodzeniu operacji oraz inicjalizacji `go mod` zawsze wyświetlają się do samego końca.
* **Zwiększona niezawodność importu:** Udoskonalono asynchroniczną obsługę błędów podczas klonowania z GitHub, zapewniając bezpieczne procedury wyjścia awaryjnego (fallback) oraz precyzyjne odświeżanie statusu w panelu menedżera projektów SunGo.

---

# Co nowego (v2.6.2) – Inteligentne wykrywanie i panel braku urządzenia

Wersja `v2.6.2` wzmacnia potok wykrywania sprzętu dla całej rodziny **SunGO MacroPAD** i eliminuje długo istniejący problem UX, w którym otwarcie panelu ustawień bez podłączonego urządzenia cicho otwierało widok konfiguracji V1.

* **Panel braku urządzenia:** Gdy przy starcie wtyczki żaden SunGO MacroPAD nie zostanie wykryty, rozszerzenie otwiera teraz dedykowany panel informacyjny zamiast cicho cofać się do ustawień V1. Panel zawiera instrukcję połączenia krok po kroku oraz przycisk ponownego wykrywania urządzenia — bez konieczności restartu VS Code.
* **Wykrywanie wersji dwoma sygnałami:** Identyfikacja sprzętu sprawdza teraz zarówno USB **Product ID**, jak i **numer seryjny** urządzenia (`SR-2026-4050` → V1, `SR-2026-5050` → V2), zapobiegając błędnej identyfikacji na systemach, gdzie deskryptor HID jest raportowany inaczej w zależności od systemu operacyjnego.
* **Trójnikowe przekierowanie ustawień:** Komenda `openPadSettings` rozgałęzia się teraz na trzy odrębne ścieżki — `NONE` (brak urządzenia), `V1` (MacroPAD I) oraz `V2` (MacroPAD II) — zastępując poprzedni dwustanowy fallback, który traktował brakujące urządzenie jak jednostkę V1.
* **Pełna dwujęzyczna lokalizacja NLS:** Wszystkie nowe ciągi UI w panelu braku urządzenia są zlokalizowane przez natywny system kluczy NLS w obu pakietach językowych — angielskim i polskim (`pad.nodevice`).

### 🔌 Panel braku urządzenia — przegląd funkcji

| Funkcja | Opis |
| :--- | :--- |
| **Wskazówki połączenia** | Trzy działania naprawcze prowadzące przez weryfikację kabla, stanu LED i ponowne podłączenie USB |
| **Przycisk ponownego wykrywania** | Zamyka bieżący panel i ponownie wywołuje `openPadSettings` bez restartu edytora |
| **Komunikat dla Linuxa** | Na systemach Linux wyświetla dodatkowe przypomnienie o konfiguracji uprawnień udev |
| **Skrót do README** | Bezpośredni link do dokumentacji konfiguracyjnej z poziomu panelu |

### 🔍 Ulepszona identyfikacja sprzętu (`padDevice`)

Poprzednio wykrywanie wersji opierało się wyłącznie na USB Product ID z jednym ciągiem fallback numeru seryjnego. Zaktualizowana logika stosuje jawne dopasowanie dla obu sygnałów sprzętowych:

| Sygnał | V1 | V2 |
| :--- | :--- | :--- |
| **USB Product ID** | `0x4050` | `0x5050` |
| **Numer seryjny** | `SR-2026-4050` | `SR-2026-5050` |
| **Fallback** | V1 (bezpieczny domyślny dla nieznanych wariantów) | — |

### No Device Connected ...

<img width="861" height="652" alt="Zrzut ekranu 2026-07-05 123337" src="https://github.com/user-attachments/assets/57325c3a-7aed-43de-87ba-4aa98c25dd0c" />

### SunGO MacroPAD I Detect ...

<img width="1248" height="745" alt="Zrzut ekranu 2026-07-05 123246" src="https://github.com/user-attachments/assets/e8217225-cf3b-4876-bfa0-e41a9c65c86a" />

### SunGO MacroPAD II Detect ...

<img width="1393" height="1023" alt="Zrzut ekranu 2026-07-05 123516" src="https://github.com/user-attachments/assets/c71e111a-1611-4c43-9285-a9b2b94f10da" />


---

# Co nowego (v2.6.0) – Personalizacja peryferiów i trwałość konfiguracji

Wydanie `v2.6.0` koncentruje się na rozszerzeniu możliwości personalizacji peryferiów, wprowadzeniu elastycznych opcji interfejsu użytkownika oraz podniesieniu stabilności komunikacji sprzętowej dla **MacroPAD II**.

* **Wygodne Listy Wyboru:** Tradycyjne opcje konfiguracyjne zastąpiono interaktywnymi listami rozwijalnymi, co znacznie upraszcza przypisywanie akcji, makr oraz profili sterowania w panelu ustawień.
* **Trwały Zapis Preferencji:** Wdrożono automatyczny mechanizm zapisu stanów w tle, dzięki czemu zmodyfikowane parametry pracy urządzenia są bezpiecznie zachowywane i nie resetują się po restarcie aplikacji.
* **Zaawansowana Interpretacja Przycisków (S1 i S2):** Usunięto błędy przetwarzania sygnałów ze zintegrowanych przełączników enkoderów. Przyciski S1 i S2 działają teraz stabilnie jako wejścia specjalne, bezproblemowo obsługując modyfikowaną zawartość.
* **Precyzja Górnego Pokrętła (ENC 1):** Wyeliminowano problemy z odczytem ruchu górnego enkodera programowalnego. Pełna dokładność rejestrowania obrotu została przywrócona, co zapobiega gubieniu kroków przy szybkich zmianach pozycji.
* **Wyzwalanie Operacji i Mapowanie:** Poprawiono wewnętrzny mostek komunikacyjny, gwarantując, że przypisane aliasy oraz polecenia są realizowane natychmiastowo i bez przestojów w kolejce rozkazów.

### 🎛️ Zmodernizowana struktura konfiguracji i mapowania
Warstwa obsługi zdarzeń sprzętowych została przebudowana, aby zapewnić płynniejszą reakcję urządzenia oraz przewidywalne zachowanie profili podczas przełączania obszarów roboczych.

| Funkcja / Element sprzętowy | Typ konfiguracji | Metoda wyzwalająca / Akcja | Opis |
| :--- | :--- | :--- | :--- |
| **Selektor Interfejsu** | Interaktywna lista rozwijana | `renderDynamicDropdownUI` | Zastępuje stare pola tekstowe inteligentnymi, kontekstowymi listami wyboru. |
| **Przyciski Enkoderów S1 / S2** | Powiązanie makr i komend | `parseEncoderSwitchEvent` | Poprawiona rejestracja kliknięć, w pełni obsługująca komendy z wieloma argumentami. |
| **Górny Enkoder (ENC 1)** | Przerwanie kontrolera ruchu | `monitorUpperEncoderRotary` | Skalibrowany na nowo licznik kroków, zapewniający precyzyjne śledzenie obrotu CW/CCW. |
| **Pamięć Podręczna Ustawień** | Automatyczny silnik tła | `flushSettingsToGlobalState` | Bezpieczna synchronizacja zmian w tle, chroniąca układ klawiszy przed utratą danych. |

### ⚡ Optymalizacja Strukturalna (`padDevice`)
* **Modernizacja Kodu Źródłowego:** Przeprowadzono gruntowne czyszczenie struktury kodu oraz refaktoryzację, usuwając zbędne procesy i zauważalnie zwiększając płynność działania interfejsu.
* **Rygorystyczna Kontrola Typów:** Zaostrzono reguły sprawdzania danych w procedurach niskopoziomowych, zmniejszając narzut na zasoby systemowe podczas ciągłego odpytywania podłączonego sprzętu.

---

# Co nowego (v2.5.0) – Zaawansowane sterowanie sprzętem i silnik lokalizacji

Najnowsza aktualizacja **SunGo Project Manager** wprowadza szczegółową kontrolę nad peryferiami sprzętowymi **SunGO MacroPAD II**, strukturalny refaktoring lokalizacyjny w całym kodzie źródłowym oraz optymalizacje wydajnościowe.

* **Zarządzanie pracą enkoderów:** Wprowadzono nowe elementy struktury w `padSettings2` umożliwiające dynamiczne włączanie i wyłączanie obydwu enkoderów obrotowych, co zapobiega przypadkowemu wyzwalaniu makr.
* **Mapowanie klawiszy funkcyjnych S1/S2:** Dodano pełne wsparcie dla przypisywania akcji oraz dedykowanych funkcji makr dla dodatkowych klawiszy sprzętowych **S1** i **S2**.
* **Migracja na klucze tłumaczeń NLS:** Wyeliminowano wszystkie zahardkodowane opisy interfejsu użytkownika, zastępując je elastycznym systemem kluczy tłumaczeń **NLS (Native Language Support)**.
* **Refaktoring i czyszczenie kodu `padDevice`:** Warstwa komunikacyjna odpowiedzialna za obsługę kontrolera została zoptymalizowana pod kątem alokacji pamięci oraz niezawodności przetwarzania ramek HID RAW.

### 🎛️ Rozbudowana struktura konfiguracji (`padSettings2`)
Schemat konfiguracyjny kontrolera sprzętowego został rozszerzony o flagi stanu peryferiów i niestandardowe powiązania klawiszy. Wszystkie parametry są automatycznie synchronizowane z urządzeniem za pomocą natywnych pakietów konfiguracyjnych HID.

| Funkcja / Element sprzętowy | Typ konfiguracji | Metoda wyzwalająca / Akcja | Opis |
| :--- | :--- | :--- | :--- |
| **Enkodery (Lewy/Prawy)** | Przełącznik Boolean (`true`/`false`) | `toggleEncoderHardware` | Pełna aktywacja lub programowe tłumienie sygnałów przerwań sprzętowych z pokręteł. |
| **Klawisz funkcyjny S1** | Selektor powiązań makr | `assignS1KeyAction` | Przypisanie dowolnej komendy VS Code lub makra systemowego pod fizyczny przycisk S1. |
| **Klawisz funkcyjny S2** | Selektor powiązań makr | `assignS2KeyAction` | Przypisanie dowolnej komendy VS Code lub makra systemowego pod fizyczny przycisk S2. |
| **Silnik lokalizacji** | Podsystem NLS | Integracja `vscode.l10n` | Scentralizowane ładowanie opisów interfejsu na podstawie języka środowiska VS Code. |

### 🚀 Optymalizacja wydajności warstwy `padDevice`
Niskopoziomowy moduł komunikacyjny `padDevice` przeszedł gruntowny przegląd architektury:
* **Pula buforów (Buffer Pooling):** Przeprojektowano wysyłanie pakietów HID tak, aby wielokrotnie wykorzystywać te same tablice bajtów. Zredukowało to narzut Garbage Collectora (GC) podczas intensywnego obracania enkoderami.
* **Czyszczenie kodu (Dead Code Elimination):** Usunięto przestarzałe deskryptory oraz nieużywane definicje pakietów, dzięki czemu kod jest czystszy, łatwiejszy w utrzymaniu i lżejszy dla systemu.

---

# Co nowego (v2.4.5) – Konfiguracja Enkoderów Obrotowych

Najnowsza wersja wprowadza pełną integrację dla dwóch enkoderów obrotowych w **SunGO MacroPAD II**, umożliwiając przypisywanie zaawansowanych komend i makr do fizycznego obrotu pokręteł.

> ⚠️ **Uwaga dotycząca kompatybilności:** Funkcja ta została przygotowana do pełnej integracji z nadchodzącym **firmware v5.8.0**, które będzie dostępne już niebawem. Upewnij się, że zaktualizujesz swoje urządzenie natychmiast po jego premierze, aby w pełni odblokować dwukierunkową obsługę pokręteł.

* **Niezależne mapowanie:** Osobna konfiguracja dla **lewego** oraz **prawego pokrętła**.
* **Wykrywanie kierunku obrotu:** Możliwość przypisania skrajnie różnych akcji VS Code lub systemowych dla obrotu **CW** (zgodnie z ruchem wskazówek zegara) oraz **CCW** (przeciwnie do ruchu wskazówek zegara).
* **Synchronizacja sprzętowa:** Ustawienia są trwale zapisywane w stanie globalnym rozszerzenia i natychmiastowo przesyłane do pamięci kontrolera za pomocą dedykowanych pakietów konfiguracyjnych HID.

| Funkcja | Opis | Wyzwalacze komunikatów |
| :--- | :--- | :--- |
| **Lewe / Prawe Pokrętło** | Niezależna konfiguracja każdego z enkoderów | `saveEncoderAction` & `applyEncoderConfig` |
| **Kontrola CW / CCW** | Dwukierunkowe wyzwalanie przypisanych makr | Góra/Dół, Przewijanie, Głośność, Jasność |
| **Trwałość Stanu** | Zapis konfiguracji w globalState VS Code | Natychmiastowy hardware sync po zatwierdzeniu |

---

# Co nowego (v2.4.3) – Automatyczne aktualizacje firmware i OTA

Najnowsza wersja **SunGo Project Manager** wprowadza kompletny system zarządzania oprogramowaniem układowym dla **SunGO MacroPAD II**, upraszczając konserwację sprzętu do jednego kliknięcia.

* **Automatyczne aktualizacje OTA:** Zapomnij o ręcznym kopiowaniu plików. Jeśli na GitHubie pojawi się nowa wersja, po prostu kliknij **UPDATE**. Rozszerzenie samo pobierze plik `.uf2` i wgra go do RP2040.
* **Bootloader jednym kliknięciem:** Wejdź w tryb programowania (RPI-RP2) bezpośrednio z poziomu interfejsu, bez konieczności rozkręcania obudowy czy naciskania fizycznych przycisków.
* **Wizualny postęp:** Śledź status aktualizacji na pasku postępu w panelu **PadSettings**. Po zakończeniu, pad automatycznie zrestartuje się z nowym oprogramowaniem.
* **Funkcje ratunkowe:**
    * **Ręczny Downgrade:** Przycisk Bootloader w UI pozwala na ręczne wgranie starszych wersji oprogramowania.
    * **Tryb awaryjny:** Przytrzymaj klawisze **9+10+12** podczas podłączania USB, aby wymusić tryb bootloadera w sytuacjach awaryjnych.

| Funkcja | Opis | Wymagania |
| :--- | :--- | :--- |
| **Aktualizacja OTA** | Automatyczne pobieranie i wgrywanie z GitHub | MacroPAD II |
| **Pasek postępu** | Wizualny feedback w ustawieniach | Wtyczka v2.4.3 |
| **Auto-Restart** | Natychmiastowy restart po wgraniu kodu | Firmware 5.6.0+ |

---

### ⭐ Co nowego (v2.4.0) – Personalizacja SunGO PAD II

#### ⌨️ Dodatkowe klawisze funkcyjne: A, B oraz C
Najnowsza aktualizacja uwalnia pełny potencjał **SunGO Macro PAD II**. Teraz możesz przypisać swoje najczęściej używane narzędzia z sekcji **SunGO Tools** do fizycznych przycisków **A, B oraz C**.

<img width="1232" height="853" alt="Zrzut ekranu 2026-05-04 214559" src="https://github.com/user-attachments/assets/e16be8d1-acda-4a2b-b626-3934568909b2" />


**Nowości:**
* **Własne Mapowanie:** Sam zdecyduj, które narzędzie (np. Binary Analyzer, Go Doc Viewer, Code Metrics) zostanie uruchomione po naciśnięciu konkretnego klawisza.
* **Nowy Panel Ustawień PAD II:** Dedykowany, wizualny interfejs konfiguracyjny do zarządzania układem Twojego Macro PAD-a.
* **Błyskawiczny Workflow:** Uruchamiaj zaawansowane narzędzia analizy jednym kliknięciem fizycznego przycisku, bez przeszukiwania menu w VS Code.

> 💡 **Master's Tip:** Aby skorzystać z nowych funkcji, Twój SunGO Macro PAD II wymaga **Firmware'u w wersji 5.4**. Najnowsze pliki binarne oraz kod źródłowy znajdziesz w sekcji hardware naszego repozytorium.
> 🔗 [Pobierz Firmware v5.4 z GitHub](https://github.com/SunDUINO/SunGo-Project_Manager-relase/tree/main/hardware/SunGO_PAD_v2)

| Funkcja | Opis | Wymagania |
| :--- | :--- | :--- |
| **Mapowanie A/B/C** | Przypisz narzędzia typu `Profiler`, `Dependencies` lub `Notes` | SunGo PAD II |
| **Wizualna Konfiguracja** | Nowy panel UI do zarządzania feedbackiem tactile | Wtyczka v2.4.0 |
| **Synchronizacja Firmware** | Pełna obsługa nowych raportów HID | Firmware 5.4+ |

* `SunGo: Macro PAD II Settings` — Otwórz wizualny panel mapowania.
* `SunGo Tools: Quick Assign Tool` — Szybkie przypisanie narzędzia do klawiszy A, B lub C.

---

## ⭐ Co nowego (v2.3.8) – SunGO PAD v2 i Adaptacyjne UI

### 🛠️ Rewizja Sprzętu 2.0 (W fazie przygotowania)
Nowa wersja fizycznego kontrolera SunGO PAD jest obecnie w fazie opracowywania. Ta rewizja rozszerza interfejs o dodatkowe klawisze makr oraz enkodery obrotowe dla jeszcze lepszej kontroli pracy.

<p align="center">
<img width="1128" height="846" alt="IMG_20260430_192849293" src="https://github.com/user-attachments/assets/75457240-cfa3-43d2-94dc-38a3ce401bb9" />
</p>

* **Status:** Sprzęt jest w fazie przygotowania/prototypowania.
* **Firmware Testowy:** Eksperymentalne oprogramowanie dla nowej rewizji jest dostępne na GitHubie.
    * 🔗 [SunGO PAD v2 – Firmware Testowy](https://github.com/SunDUINO/SunGo-Project_Manager-relase/tree/main/hardware/SunGO_PAD_v2)
 


### 🎛️ Inteligentne Wykrywanie Sprzętu
Panel konfiguracyjny automatycznie wykrywa teraz wersję podłączonego sprzętu i dostosowuje układ interfejsu (UI) do urządzenia.

* **SunGO PAD v1:** Klasyczny układ 3x3.
* **SunGO PAD v2:** Rozszerzony układ z obsługą klawiszy 10, 11, 12 oraz wizualnymi wskaźnikami.

<p align="center">
  <img width="1225" height="710" alt="Zrzut ekranu 2026-05-01 220530" src="https://github.com/user-attachments/assets/76abd990-8456-43c4-98de-e6ddd96b6fd9" />
  <img width="1130" height="702" alt="Zrzut ekranu 2026-05-01 220343" src="https://github.com/user-attachments/assets/38dd32ec-7dc5-4504-8c9f-b858105b84f1" />
  <br>
  <em>Adaptive UI: Standard 9-key configuration (left) vs. New 12-key configuration (right).</em>
</p>

---

## ⭐ Co nowego (v2.3.0) – Udoskonalone analizy kodu

### 🔍 Udoskonalony Panel Code Review i Integracja

Wersja 2.3.0 stawia na głębszą integrację i inteligentne wsparcie. Panel Code Review to teraz coś więcej niż lista błędów – to interaktywne narzędzie edukacyjne połączone z Twoim Asystentem Gopherem.

**Kluczowe nowości:**
- 💡 **Inteligentne Podpowiedzi** – Dodano gotowe sugestie i rozwiązania dla typowych problemów wykrywanych przez narzędzia analityczne.
- 🤖 **Integracja z Gopherem** – Twój asystent Gopher dynamicznie reaguje na błędy z `staticcheck`, oferując kontekstową pomoc.
- 📋 **Synchronizacja z SunGo Pad** – Pełna integracja z SunGo Padem; statusy analizy są teraz prezentowane za pomocą intuicyjnych kolorów.
- 🧹 **Uproszczony Panel** – Usunięto narzędzie `go vet` w celu wyeliminowania powtarzających się wyników i skupienia się na zaawansowanych analyzerach (`staticcheck`, `golangci-lint`).

 
> 💡 **Wskazówka:** Kliknij błąd `staticcheck`, aby zobaczyć, jak Asystent Gopher pomoże Ci w refaktoryzacji kodu!

---


## ⭐ Co nowego (v2.1.0) – Panel Code Review

### 🔍 Panel Code Review

Całkowicie nowy panel statycznej analizy kodu dostępny bezpośrednio z panelu **SunGo Tools**. Analizuj kod Go bez zewnętrznych API – wszystko działa lokalnie na Twoim komputerze.

**Obsługiwane narzędzia:**
| Narzędzie | Opis |
|-----------|------|
| **go vet** | Wbudowany analizator statyczny Go |
| **staticcheck** | Zaawansowana analiza z ponad 100 sprawdzeniami |
| **golangci-lint** | Szybki agregator linterów |

**Funkcje:**
- ✅ **Status w czasie rzeczywistym** – Zielone kropki dla dostępnych narzędzi, szare dla niezainstalowanych
- 🎯 **Interaktywne wyniki** – Kliknij problem, aby przejść do pliku i linii
- 🔍 **Filtrowanie i wyszukiwanie** – Filtruj według ważności lub szukaj w treści
- 🎉 **Reakcje Gophera** – Confetti gdy kod jest czysty, smutny Gopher gdy są błędy
- 🌐 **Dwujęzyczny** – Pełna obsługa polskiego i angielskiego

> ⚠️ **Uwaga:** Jeśli narzędzie nie jest zainstalowane, jego checkbox będzie wyszarzony. Zainstaluj je ręcznie:
> 
> **Windows (PowerShell):**
> ```powershell
> # staticcheck
> go install honnef.co/go/tools/cmd/staticcheck@latest
> 
> # golangci-lint
> Invoke-WebRequest -Uri "https://github.com/golangci/golangci-lint/releases/download/v1.64.5/golangci-lint-1.64.5-windows-amd64.zip" -OutFile "golangci-lint.zip"
> Expand-Archive -Path "golangci-lint.zip" -DestinationPath "$env:GOPATH\bin"
> Remove-Item "golangci-lint.zip"
> ```
> 
> **Linux (Terminal):**
> ```bash
> # staticcheck
> go install honnef.co/go/tools/cmd/staticcheck@latest
> 
> # golangci-lint
> curl -sSfL https://raw.githubusercontent.com/golangci/golangci-lint/master/install.sh | sh -s -- -b $(go env GOPATH)/bin
> ```
> 
> Lub pobierz bezpośrednio ze strony: [staticcheck](https://staticcheck.io/), [golangci-lint](https://golangci-lint.run/)


> 💡 Uruchom analizę z panelu SunGo Tools lub użyj komendy `SunGo: Code Review`.

---
## ⭐ Co nowego (v2.0.0) – Github templates

###  📦 Tworzenie projektów z szablonów Git (GitHub Templates)
Funkcja umożliwia błyskawiczne rozpoczęcie pracy nad nowym projektem w oparciu o gotowe repozytoria Git. Dostępna bezpośrednio z Creatora Projektów oraz narzędzi w panelu SunGo Tools.

**Jak to działa:**

**Wybierz źródło:** W kreatorze projektów kliknij przycisk "📦 From GitHub Template" lub wybierz "Project from GitHub" z menu SunGo Tools po lewej stronie.
**Nazwij projekt:** Wpisz nazwę projektu w panelu bocznym kreatora.
**Wybierz szablon:** SunGo Templates: Rozszerzenie pobiera listę z GitHub API i wyświetla ją w formie czytelnych kafelków (np. Console CLI, Raylib 3D Scene, Gin REST API, Fyne Desktop App).
**From URL:** Możesz podać własny adres w polu Custom URL. Obsługiwane są formaty użytkownik/repo, pełne linki HTTPS oraz SSH.

**Automatyzacja:** Po kliknięciu Create Project, rozszerzenie:

- Wykonuje git clone --depth=1 (szybkie pobranie najnowszej migawki).
- Automatycznie usuwa folder .git/, abyś otrzymał "czysty" projekt (No .git history – clean project).
- Kopiuje pliki bezpośrednio do Twojego workspace, gotowe do pracy.

---
## ⭐ Co nowego (v1.9.1) – Ulubione projekty i Przeglądarka Go Doc

### ⭐ Ulubione projekty

Przypinaj najczęściej używane projekty na górę panelu SunGo dla natychmiastowego dostępu — koniec ze scrollowaniem przez długie listy projektów.

**Jak używać:**

- **Najedź** na projekt w drzewie → kliknij ikonkę ⭐, aby przypiąć
- **Najedź** na ulubiony projekt → kliknij ikonkę odpięcia, aby usunąć z ulubionych
- Lub **kliknij prawym przyciskiem** → **Przypnij do ulubionych** / **Odepnij z ulubionych**

Przypięte projekty pojawiają się w dedykowanej sekcji **★ ULUBIONE** na górze panelu bocznego oraz jako złote chipy w Dashboardzie Home. Automatycznie znikają z głównej listy projektów, aby uniknąć duplikatów.

Ulubione są przechowywane w globalnym stanie rozszerzenia i przeżywają restart VS Code.

---

### 📖 Przeglądarka Go Doc

Pełnoprawna przeglądarka dokumentacji Go wbudowana bezpośrednio w VS Code — dostępna z panelu **SunGo Tools** (kliknij `$(book)` Go Doc Viewer).

| Funkcja | Opis |
|---|---|
| **Przeglądarka importów** | Automatycznie odczytuje instrukcje `import` z aktywnego pliku `.go` i wyświetla je jako klikalne linki |
| **Standard / Zewnętrzne** | Importy podzielone na dwie grupy dla szybkiego przeglądu |
| **Wyszukiwarka pakietów** | Wpisz `fmt`, `net/http` lub `sync.WaitGroup` — naciśnij Enter, aby natychmiast załadować dokumentację |
| **Nawigacja** | Przyciski ← → do przeglądania historii, jak w przeglądarce internetowej |
| **Kolorowanie składni** | `func` niebiesko · `type` złoto · `const` bursztynowo · `var` różowo |
| **pkg.go.dev** | Przycisk 🌐 otwiera aktualny pakiet na `pkg.go.dev` |

> 💡 **Wskazówka:** Kliknij **↺ Odśwież** na górnym pasku po przełączeniu na inny plik `.go`, aby zaktualizować listę importów.


---

## 🐹 Co nowego (v1.8.3) – Asystent Gopher

Panel SunGo Manager ma teraz żywego towarzysza. Kliknij ikonę **☀️ SunGo** na pasku aktywności VS Code, aby otworzyć panel — Asystent Gopher siedzi tuż pod listą projektów.

> 💡 **Wskazówka:** Panel Gophera możesz przeciągnąć na **prawy pasek boczny** (Secondary Sidebar — tam gdzie siedzi Copilot) dla stałego widoku towarzyszącego. VS Code zapamiętuje tę pozycję między sesjami.

### Jak to działa

Gopher reaguje automatycznie — bez żadnej konfiguracji. Obserwuje diagnostykę Go i odpowiada na każdą akcję SunGo:

| Stan | Kiedy się pojawia |
|---|---|
| 📖 **Idle** – okulary, czyta książkę | Stan domyślny, brak aktywnej operacji |
| ⚙️ **Budowanie** – klucz, wirująca zębatka | Podczas `go build` |
| 🚀 **Uruchomiony** – laptop, pasek postępu | Podczas `go run` |
| 🧪 **Testy** – skupiony, pasek postępu | Podczas `go test` |
| 🔍 **Go Vet** – okulary + zębatka | Podczas analizy statycznej |
| 📝 **Go Fmt** – spokojny, otwarta książka | Podczas formatowania kodu |
| ❌ **Błąd** – łzy, czerwone X | Wykryto błąd kompilacji |
| 🎉 **OK** – szczęśliwe oczy, gwiazdki, confetti | Build zakończony sukcesem! |

### Interakcja z Gopherem

- **Kliknij** bańkę dymkową lub przycisk **🐹 Mądrość Gophera** → nowa wskazówka Go w Twoim języku (EN/PL)
- **Kliknij 3 razy** w ciągu 2 sekund ....

### Przeniesienie Gophera na prawą stronę

1. Otwórz panel SunGo (ikona `☀️` na pasku aktywności)
2. Kliknij prawym przyciskiem nagłówek sekcji **Agent Gophersun**
3. Wybierz **Move View** → **Secondary Side Bar**

Od tego momentu Gopher siedzi po prawej stronie na stałe.

---

## 🚀 Co nowego (v1.6.1)

### 🧰 Dual Repository
- Dodałem moduł obsługi repozytoriów Git. Nie zastępuje on wbudowanej w VS Code obsługi systemów kontroli wersji, lecz dodaje możliwość wysyłania wybranych plików (za pomocą pickera) do dowolnego zewnętrznego repozytorium.

- Jest to szczególnie przydatne, gdy pracujesz w prywatnym repozytorium z kodem źródłowym, a chcesz publikować jedynie wybrane pliki (np. pliki binarne) w osobnym, publicznym repozytorium.

- Uniwersalna kompatybilność: Działa niezależnie od aktualnie otwartego projektu. Używaj go do łączenia dowolnego workspace'u z zewnętrznymi repozytoriami wydań lub kopii zapasowych.

### Wybór plików:
* Kliknij, aby wybrać plik
* Ctrl + Klik, aby wybrać wiele plików
* Shift + Klik, aby wybrać zakres plików

---

## 🚀 Co nowego (v1.5.5)

### 🛠️ Poprawki tłumaczeń i czyszczenie kodu
Gruntowna aktualizacja zawartości Snippet Managera:
* **38 poprawek UI i treści:** Wszystkie tytuły snippetów, stringi w kodzie Go (`log.Println`, `errors.New`) oraz komentarze w kodzie zostały przetłumaczone na język angielski lub ujednolicone do formatu `// EN / PL`.

### 📝 Edytor snippetów
Możesz teraz rozszerzać wbudowaną bibliotekę o własne wzorce kodu:
* **Kategoria "My Snippets":** Nowa sekcja na końcu listy w sidebarze przeznaczona na Twoje własne snippety.
* **Zintegrowany edytor:** Przycisk **+ Add Snippet** otwiera nakładkę z formularzem (Tytuł, Opis, Tagi oraz kod Go z czytelnym, zielonym fontem monospace).
* **Trwały zapis:** Własne snippety są zapisywane w globalnej pamięci rozszerzenia i pozostają dostępne między sesjami.
* **Zarządzanie:** Pełna obsługa dodawania i usuwania własnych fragmentów kodu bezpośrednio z interfejsu.

---


## 🚀 Co nowego (v1.5.0)

### 🧰 Snippet Manager 

Dodałem wbudowany moduł Snippet Manager, który przechowuje często używane wzorce kodu, zapewniając do nich błyskawiczny dostęp. Możesz je łatwo kopiować lub wstawiać bezpośrednio do aktywnego edytora za pomocą jednego kliknięcia.

Najważniejsze funkcje:

Panel Webview z kategoriami: Dedykowany panel boczny umożliwiający przeglądanie snippetów według kategorii, takich jak: Goroutines, Error Handling, Context, Mutexes, Channels, HTTP oraz Struct Patterns.

Wstawianie jednym kliknięciem: Użyj przycisku „Insert”, aby natychmiast wkleić wybrany fragment kodu w miejscu, w którym znajduje się kursor w edytorze.

### 🧰 Go Generate Runner
To dedykowane narzędzie stworzone do automatyzacji i uproszczenia zadań związanych z generowaniem kodu w projektach Go. Zamiast ręcznie wpisywać komendy w terminalu, możesz zarządzać całym procesem z poziomu wygodnego interfejsu wizualnego.

Funkcje:

Skanowanie projektu: Automatycznie wyszukuje wszystkie dyrektywy //go:generate w plikach .go.
Lista dyrektyw: Wyświetla znalezione zadania wraz z nazwą pliku i numerem linii.
Kontrola uruchamiania: Pozwala na wywołanie pojedynczej instrukcji lub wszystkich naraz.
Podgląd na żywo: Monitoruje proces generowania, wyświetlając wyniki (output) w czasie rzeczywistym.


---

## 🚀 Co nowego (v1.1.0)

### 🧰 SunGo Tools View
Nowy panel w pasku eksploratora z klikalną listą wszystkich narzędzi SunGo – dostępny z każdego miejsca w VS Code bez przełączania się do drzewa projektów:
- Binary Analyzer, Go Vet, Build Diff, Dependencies, Profiler, Code Metrics, Project Notes, Header Generator

### ⚙️ Ustawienia pogrupowane w sekcje
`Ctrl+,` pokazuje teraz ustawienia SunGo podzielone na 4 dedykowane sekcje:
**SunGo – Build** · **SunGo – File Header** · **SunGo – Code Metrics** · **SunGo – Security**

### 🎨 Poprawki UI
- Aktywny projekt pokazuje zieloną ikonę `$(folder-active)` (kolor działa poprawnie)
- Ikony inline w drzewie projektów zredukowane z 7 do 3 (Analyzer, Vet, Build Diff) – reszta w Tools View
- Ikony w nagłówku Dashboardu ujednolicone – Header Generator, Notes i Metrics używają Codicons zgodnych ze stylem PAD/Settings

---

## 🚀 Co nowego (v1.0.0)

### 📝 Notatki projektu
Nowa ikona `$(notebook)` w drzewie projektów i Dashboardzie – otwiera `.vscode/sungo_notes.md` w edytorze. Tworzony automatycznie z szablonem TODO / Ideas / Notes przy pierwszym użyciu.

### 📊 Metryki kodu i sugestie refaktoringu
Nowy panel `$(dashboard)` – rekurencyjnie skanuje wszystkie pliki `.go` (pomija `vendor/`, `bin/`, `.git/`):
- **Overview:** liczba plików, funkcji, total LOC, wskaźnik zdrowia kodu 🟢🟡🔴
- **Sugestie refaktoringu:** za długie funkcje, za dużo parametrów, głębokie zagnieżdżenie, brak godoc, duże pliki – każda sugestia jest klikalna i przenosi do kodu
- **Tabela funkcji** posortowana wg rozmiaru z paskami – klik przenosi do definicji
- **Tabela plików** – klik otwiera plik
- Progi konfigurowalne w `Ctrl+,`: `sungo.metrics.maxFuncLines`, `maxFileLines`, `maxParams`, `maxNesting`

### 🏁 Milestone v1.0.0
SunGo obejmuje teraz pełny cykl życia projektu Go – od tworzenia, przez profilowanie i cross-compilation, aż po analizę jakości kodu.

---

## 🚀 Co nowego (v0.9.0)

### 📝 Generator nagłówków plików
Nowy panel dostępny przez komendę `SunGo: Header Generator` (paleta komend lub prawy klik na `.go`):
- **5 wbudowanych stylów:** Fancy Box `╔═╗`, Box `/****/`, Block `/* */`, Line `//`, Minimal – plus Custom i None
- **Podgląd live** – aktualizuje się natychmiast przy zmianie stylu lub ustawień autora
- **Przycisk Insert** – wstawia nagłówek w linii 0 aktywnego edytora
- **Auto-insert** – włącz `sungo.header.autoInsert` aby dodawać nagłówki do każdego nowego pliku `.go`
- **Integracja z kreatorem projektów** – wybierz styl nagłówka przy tworzeniu projektu; stosowany do `main.go` przy tworzeniu
- **Własny szablon** z klikalnymi tokenami: `{project}` `{file}` `{author}` `{team}` `{website}` `{forum}` `{github}` `{version}` `{license}` `{date}` `{year}`
- **GitHub wykrywany automatycznie** z `go.mod` – brak konfiguracji per projekt
- Ustawienia globalne w `Ctrl+,`: autor, zespół, strona, forum, licencja, styl, auto-insert
- Edytor dostępny również przez ikonę `📝` w nagłówku Dashboardu (obok Gophera)


---

## 🚀 Co nowego (v0.8.0)

### 🔬 SunGo Profiler (pprof)
Nowy panel dostępny przez ikonę `$(pulse)` w drzewie projektów (tylko aktywny projekt):
- Tabela **Top 20 funkcji** z wizualnymi paskami – czas CPU lub alokacje pamięci
- **Flame Graph** SVG z zoomem (kółko myszy), przesuwaniem (drag) i przyciskiem **Otwórz w przeglądarce**
- Automatyczne wykrywanie `cpu.prof` / `mem.prof` w katalogu projektu
- Ekran powitalny z gotowymi snippetami **CPU i Memory** (przycisk Copy)
- Wczytanie dowolnego pliku `.prof` przez file picker
- Wykrywanie Graphviz z wskazówką instalacji per platforma gdy brak

> 📖 **[Przewodnik instalacji i użytkowania Profilera](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_pprof.md)** – snippety instrumentacji, instalacja Graphviz (Windows/Linux/macOS), konfiguracja PATH, obsługa flame graph i częste problemy

### 🔧 Poprawka terminala
Terminal SunGo nie wyświetla już żółtego trójkąta ostrzegawczego – dodano `strictEnv: false` i przekazywanie `env` do `createTerminal()`.

---

## 🚀 Co nowego (v0.7.0)

### 🌍 Cross-Compilation
SunGo obsługuje teraz budowanie binarek na dowolną platformę z poziomu Ustawień (`Ctrl+,`):
- **`sungo.build.targetOS`** – docelowy system: `auto` (bieżący), `windows`, `linux`, `darwin`
- **`sungo.build.targetArch`** – architektura: `amd64`, `arm64`, `arm`
- Binarka trafia do `bin/cross/` z sufiksem platformy (np. `MyApp_linux_amd64`)
- `CGO_ENABLED=0` ustawiane automatycznie przy cross-buildzie
- ⚠️ Gdy wykryto CGO, SunGo **blokuje build** i wyświetla komunikat z informacją jaki toolchain jest wymagany dla danej kombinacji platform

> 📖 **[Przewodnik konfiguracji CGO Cross-Compilation](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_crosscompile.md)** – toolchainy dla wszystkich kombinacji platform (Linux→Windows, Linux→macOS, Windows→Linux i inne)

### 📊 Build Diff & Timeline
Nowy panel dostępny przez ikonę `$(git-compare)` w drzewie projektów:
- Porównaj dowolne dwa buildy obok siebie
- Tabele: **Większe / Mniejsze / Nowe / Usunięte** symbole (top 20)
- Pasek podsumowania: rozmiar A, B, delta, czas builda A i B
- Przewijana **Historia buildów** – ostatnie 10 z datą, deltą rozmiaru i czasem kompilacji

---

## 🚀 Co nowego (v0.6.0)

* **Przeglądarka Zależności:** Nowy dedykowany panel do przeglądania i zarządzania modułami Go — informacje o wersjach, wykrywanie aktualizacji i aktualizacja jednym kliknięciem.
* **Alert Rozmiaru Binarki:** Ustaw próg rozmiaru w ustawieniach — SunGo powiadomi Cię i zamiga PAD na fioletowo gdy binareka urośnie za bardzo.
* **Integracja Go Vet:** Uruchom głęboką analizę statyczną całego projektu jednym kliknięciem. PAD daje natychmiastowy fizyczny feedback na wyniku.
* **Flash API dla PAD-a:** Nowy wewnętrzny mechanizm pulsowania kolorem — sygnały świetlne które przywracają schemat klawiszy automatycznie po zakończeniu sekwencji.

---

### 📦 Przeglądarka Zależności

SunGo posiada teraz dedykowany panel **Przeglądarki Zależności** — dostępny przez ikonę `$(library)` obok projektu w drzewie projektów.

Panel uruchamia `go list -u -m -json all` aby pobrać pełne informacje o zależnościach wraz z dostępnymi aktualizacjami:

| Kolumna | Opis |
|---------|------|
| **Moduł** | Pełna ścieżka modułu (skrócona nazwa + pełna ścieżka poniżej) |
| **Wersja** | Aktualnie zainstalowana wersja |
| **Aktualizacja** | 🟢 aktualna &nbsp;·&nbsp; 🔴 `vX.Y.Z` gdy dostępna nowsza wersja |
| **Typ** | `direct` / `indirect` / `main module` |
| **Akcje** | 📖 otwórz na pkg.go.dev &nbsp;·&nbsp; ⬆️ aktualizuj ten pakiet |

Przycisk **Update All** uruchamia `go get -u ./...` + `go mod tidy` dla całego drzewa zależności naraz.

> 💡 **Wskazówka:** Pierwsze ładowanie może chwilę potrwać — Go odpytuje rejestr modułów w poszukiwaniu nowszych wersji.

---

### 🔔 Alert Rozmiaru Binarki

Ustaw maksymalny próg rozmiaru binarki w Ustawieniach Rozszerzenia (`ctrl+,`):

```
sungo.build.maxSizeMB = 10
```

Po każdym udanym buildzie SunGo porównuje rozmiar pliku wyjściowego z Twoim progiem. Po przekroczeniu:
* W VS Code pojawia się powiadomienie ostrzegawcze.
* SunGO PAD **trzykrotnie miga na fioletowo** jako fizyczny sygnał alarmowy — bez konieczności patrzenia na ekran.

Ustaw `0` (domyślnie) aby całkowicie wyłączyć alert.

---

### 🐛 Integracja Go Vet

`go vet` wykrywa błędy które kompilator przepuszcza, a które prawie zawsze są pomyłką — nieprawidłowe formatowanie stringów, wywołania `defer` w pętlach, kopiowanie mutexów i wiele więcej.

**Jak uruchomić:**
* **Kliknij prawym przyciskiem** na `main.go` w Eksploratorze → `SunGo: Go Vet`
* **Kliknij** ikonę `$(bug)` obok projektu w drzewie SunGo

Wyniki pojawiają się w kanale wyjściowym **`SunGo: Go Vet`**.

SunGO PAD daje natychmiastowy fizyczny feedback:
* 🟢 **3 zielone mignięcia** – brak problemów
* 🔴 **3 czerwone mignięcia** – wykryto problemy, sprawdź kanał Output


## 🚀 Co nowego (v0.5.3)

Najnowsza wersja SunGo wprowadza zaawansowane narzędzia do diagnostyki plików wykonywalnych, pozwalając Ci na pełną kontrolę nad rozmiarem i strukturą Twoich aplikacji w Go.

### 📊 Zaawansowany Binary Analyzer
Widzisz nie tylko rozmiar pliku, ale też z czego się składa. Panel analizatora oferuje:
* **Analiza składu:** Sprawdź procentowy udział Go Runtime, bibliotek standardowych i zewnętrznych zależności C.
* **Rozkład Twojego Kodu:** Szczegółowy widok każdej funkcji i zmiennej w pakiecie `main`, posortowanych według rozmiaru z dokładnymi wartościami w bajtach i wizualnymi paskami.
* **Odwrócony silnik parsera:** Silnik symboli rozpoznaje kod Go wprost — każdy nieznany symbol jest automatycznie klasyfikowany jako **Inne (nierozpoznane)**, co zapewnia kompatybilność z każdą biblioteką bez ręcznych aktualizacji (Raylib, Fyne, Ebitengine, SDL…).
* **Historia trendów:** Wizualizacja zmian rozmiaru na wykresach liniowych po każdym buildzie.
* **Dostęp jednym kliknięciem:** Kliknij wskaźnik rozmiaru na pasku stanu, aby jednocześnie otworzyć folder `/bin` i panel Analyzera.

![SunGo Binary Analyzer](https://forum.lothar-team.pl//ext/dmzx/imageupload/img-files/48/34b2958/1f69c83/b9b5df7eab1691a0611509040627dfea.gif)

### 🛠️ Kontrola Optymalizacji (Linker Flags)
Łatwy dostęp do ustawień optymalizacji binarki. Teraz jednym przełącznikiem w ustawieniach (`ctrl+,`) możesz:
* **Zmniejszyć binarkę:** włączając flagi `-s -w` (strip), aby usunąć tabele symboli i informacje debugowania. 
* **Pełna Diagnostyka:** Wyłącz optymalizację  aby uzyskać pełny wgląd w symbole i precyzyjną analizę składu pliku binarnego

## 📖 Instrukcje i szczegółowe użytkowanie

Krok po kroku, dwujęzyczne instrukcje instalacji i użytkowania dla każdego narzędzia SunGo — snippety instrumentacji, częste problemy i wszystko, czego nie ma w skróconym opisie poniżej.

**Analiza i testowanie**
* [Test Coverage Viewer](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_coverage.md) – uruchamianie pokrycia, podświetlenie w edytorze, odczytywanie podsumowania per plik
* [Benchmark Runner](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_benchmark.md) – historia przebiegów, porównywanie, wykres trendu wydajności
* [Fuzz Testing](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_fuzz.md) – ręczne przebiegi ograniczone czasowo, raportowanie awarii, generowanie przykładowych testów
* [Profiler (pprof)](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_pprof.md) – instrumentacja CPU/Memory, instalacja Graphviz, obsługa flame graph
* [Binary Analyzer](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_analyzer.md) – podział rozmiaru wg symboli, trend historii rozmiaru
* [Build Diff & Timeline](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_builddiff.md) – porównywanie dwóch buildów, wychwytywanie regresji rozmiaru
* [Code Review](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_codereview.md) – konfiguracja i użycie go vet / staticcheck / golangci-lint
* [Code Metrics](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_metrics.md) – sugestie refaktoryzacji, dostosowywalne progi
* [Wyrównanie Pól Struktur](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_structAlign.md) – analiza paddingu pamięci, przestawianie pól jednym kliknięciem
* [Skaner Niesprawdzonych Błędów](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_errCheck.md) – wykrywanie porzuconych `err`, wykrywanie odrzuconych lokalnych wywołań
* [Nawigator Zgodności Interfejsów](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_interfaceNav.md) – wyszukiwanie implementacji przez CodeLens

**Zależności**
* [Dependency Graph](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_dependencygraph.md) – interaktywne grafy zewnętrzny/wewnętrzny, fallback na poziom plików
* [Dependencies](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_dependencies.md) – płaska lista modułów, bezpośrednie i pośrednie
* [CGO Cross-Compilation](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_crosscompile.md) – toolchainy dla każdej kombinacji platform
* [Remote Build przez SSH](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_remoteBuild.md) – budowanie na innym komputerze (Linux ⇄ Windows, APK Androida) i kopiowanie wyniku z powrotem
* [Pakiety dla Linuksa](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_linuxPackage.md) – `.deb`, `.rpm` i AppImage z Twojej binarki

**Generowanie kodu i dokumentacji**
* [Header Generator](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_headergen.md) – style, własne szablony, auto-insert na nowym pliku
* [Doc Generator](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_docgen.md) – generowanie README/Architecture/API z projektu
* [Go Doc Viewer](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_godoc.md) – przeglądanie dokumentacji pakietów bez opuszczania VS Code
* [Go Generate Runner](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_gogenerate.md) – wykrywanie i uruchamianie dyrektyw `//go:generate`

**Projekt i przepływ pracy**
* [Project from GitHub Template](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_gittemplate.md) – kuratorowane szablony, własne URL-e repo, automatyczne przemianowanie modułu
* [Publish Any File to Any Repo](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_pubrepo.md) – zapisane repozytoria, publikowanie plików do dowolnego zdalnego repo
* [Snippet Manager](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_snippets.md) – szukanie, wstawianie i dodawanie własnych snippetów
* [Project Notes](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_notes.md) – notatnik Markdown per projekt
* [Tłumaczenia (i18n)](https://github.com/SunDUINO/SunGo-Project_Manager-relase/blob/main/README_translations.md) – pliki tłumaczeń, teksty na sztywno, tłumaczenie przez AI, przełączanie języka w aplikacjach Go i webview

## 🛠 Kluczowe Funkcje
- **Struktura na start** – Automatyczne tworzenie folderu `src/` i pliku `main.go`.
- **Konfiguracja Debuggera** – Generowanie `launch.json` bez ręcznego wpisywania ścieżek.
- **Binarne Nagłówki** – Każdy nowy plik `main.go` otrzymuje nazwę projektu zakodowaną binarnie.
- **Lokalizacja** – Obsługuje języki polski i angielski.

## 🖥️ Obsługiwane platformy

| Komponent                            | Windows | Linux |
|--------------------------------------|---------|-------|
| Wtyczka SunGo dla VS Code            |    ✅   |  ✅  |
| Śledzenie i analiza rozmiaru binarki |    ✅   |  ✅  |
| SunGO PAD (HID RAW)                  |    ✅   |  ✅  |

> Wtyczka działa w pełni zarówno na **Windows**, jak i na **Linux**. Fizyczny SunGO PAD komunikuje się przez HID RAW i jest obsługiwany na obu platformach. PAD jest w pełni opcjonalny — wtyczka działa w 100% bez niego.

## 👤 O autorze

**Andrzej Gromczyński (SunRiver)** – pasjonat elektroniki, programista systemów wbudowanych i autor książek technicznych w wydawnictwie **Helion**. Aktywny uczestnik społeczności prowadzi forum [forum.lothar-team.pl](https://forum.lothar-team.pl/).

### 📚 Książki (Helion)

🔗 [Wszystkie tytuły na Helion.pl](https://helion.pl/autorzy/andrzej-gromczynski)

## ⚖️ Licencja
Proprietary (Freeware) – Bezpłatne do użytku prywatnego i komercyjnego w formie skompilowanej.  
Kopiowanie, modyfikowanie, dekompilowanie lub redystrybucja bez pisemnej zgody autora jest zabroniona.  
Pełne warunki licencji znajdują się w pliku LICENSE.
