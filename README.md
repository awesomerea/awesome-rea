# Awesome REA [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for REA (Reverse Engineer Anything), the open-source MCP server and CLI that lets AI coding agents reverse engineer native binaries, Electron and JavaScript apps, .NET assemblies, Android APKs, firmware, network captures, and live app behavior.

REA connects agents such as Claude Code, Codex, Cursor, and Gemini CLI to reverse-engineering tools like Ghidra, Hopper, IDA, JADX, and Frida through the Model Context Protocol (MCP). Analysis runs on your own machine, and every finding comes with the evidence and limitations behind it.

```bash
npx rea-agents@latest setup
```

This list is community-maintained and not affiliated with the REA project. Contributions welcome, see [CONTRIBUTING.md](CONTRIBUTING.md).

> **Install only from the official sources.** Trojanized copies of REA have circulated under similar names. The real project is `morluto/rea` on GitHub and `rea-agents` on npm.

> **Legal note.** REA is for lawful research and analysis of software you own or are authorized to examine. Commercial engines (IDA Pro, Hopper, JEB) require your own license.

## Contents

- [Official](#official)
- [Getting Started](#getting-started)
- [Guides](#guides)
- [Showcases and Case Studies](#showcases-and-case-studies)
- [Built with REA](#built-with-rea)
  - [Games and Reconstructions](#games-and-reconstructions)
  - [Desktop Apps and Tools](#desktop-apps-and-tools)
  - [Creative and Office Suites](#creative-and-office-suites)
  - [Hardware, Drivers, and Protocols](#hardware-drivers-and-protocols)
  - [Analyses, Audits, and Evaluations](#analyses-audits-and-evaluations)
- [Documentation by Target](#documentation-by-target)
  - [Native Binaries](#native-binaries)
  - [JavaScript, Electron, and Web](#javascript-electron-and-web)
  - [Mobile and Managed Code](#mobile-and-managed-code)
  - [Firmware, Hardware, and Runtime](#firmware-hardware-and-runtime)
- [Integrations and Agent Setup](#integrations-and-agent-setup)
  - [Tools Built on REA](#tools-built-on-rea)
  - [Packaging](#packaging)
  - [Agent Adapters](#agent-adapters)
- [Architecture and Internals](#architecture-and-internals)
- [Articles and Tutorials](#articles-and-tutorials)
- [Reviews and Critical Takes](#reviews-and-critical-takes)
- [Community](#community)
- [Translations](#translations)
- [Case Trackers and Other Lists](#case-trackers-and-other-lists)
- [Related Tools](#related-tools)
- [Related Awesome Lists](#related-awesome-lists)

## Official

- [Changelog](https://github.com/morluto/rea/blob/main/CHANGELOG.md) - Full change history.
- [FAQ](https://rea.tools/faq/) - Common questions, including what data reaches your model provider.
- [morluto/rea](https://github.com/morluto/rea) - Source repository. MIT licensed, written in TypeScript.
- [rea-agents on npm](https://www.npmjs.com/package/rea-agents) - The published package behind `npx rea-agents` and the `rea` CLI.
- [rea.tools](https://rea.tools/) - Official website with guides, showcases, blog, and FAQ in 20 languages.
- [Releases](https://github.com/morluto/rea/releases) - Versioned release notes.
- [Roadmap](https://github.com/morluto/rea/blob/main/docs/roadmap.md) - Planned work and direction.

## Getting Started

- [CLI reference](https://github.com/morluto/rea/blob/main/docs/cli.md) - Every `rea` command, including `rea doctor`, `rea update`, and the analysis subcommands.
- [Dinosaur speed lab](https://rea.tools/examples/dino-lab/) - Interactive example: find what controls the speed of the Chrome dinosaur game.
- [Get started](https://rea.tools/get-started/) - Step-by-step setup for Windows, macOS, and Linux, including the curl installer.
- [Installation docs](https://github.com/morluto/rea/blob/main/docs/installation.md) - Node.js requirements, engine detection, and per-target prerequisites.
- [New to RE with AI? What to reverse engineer first, and how to ask](https://github.com/morluto/rea/discussions/2412) - Community beginner ladder from a program you wrote yourself up to malware in a VM.
- [Your first investigation](https://rea.tools/first-investigation/) - A guided walk through a small Notes app, end to end.

## Guides

- [Follow a CSV export](https://rea.tools/guides/javascript/) - JavaScript and Electron. Trace one feature across renderer, preload, IPC, and main process.
- [JavaScript application workflows](https://github.com/morluto/rea/blob/main/docs/javascript-application-workflows.md) - Module graphs, artifact reconstruction, and runtime reconciliation.
- [Native investigation](https://github.com/morluto/rea/blob/main/docs/native-investigation.md) - The full native workflow the agent follows.
- [Observe a click](https://rea.tools/guides/browser/) - Browser behavior. Capture a request and find the code that turns the response into a download.
- [Recover a sound-pan calculation](https://rea.tools/guides/native/) - Native binaries. Inspect instructions, follow a caller, read constants, and check the recovered C.

## Showcases and Case Studies

- [All showcases](https://rea.tools/showcase/) - Index with evidence pages for each case.
- [DX-Ball's sound-pan calculation](https://rea.tools/showcase/dx-ball/) - 1996 Windows game. Recovers a C function that passes 3,205 original x86 test cases.
- [How an authenticator generates a login code](https://rea.tools/showcase/aegis/) - Android APK. Finds the six-digit TOTP calculation in Aegis and explains the 30-second rotation.
- [How Notion copies text and HTML](https://rea.tools/showcase/notion/) - Electron. Traces the clipboard bridge from renderer through preload and IPC to the main process.
- [How TH04 aims a ring of bullets](https://rea.tools/showcase/th04/) - PC-98 DOS executable. Matches a 16-bit angle helper to readable C++ and compares against historical compiler output.
- [Solve a CTF flag checker](https://rea.tools/showcase/ctf/) - Native binary. Turns a DownUnderCTF checker into equations and verifies the flag.

## Built with REA

Projects whose README or author write-up credits REA for the investigation. Listing is not an endorsement, and most are early previews. Check each project's own notes on what was verified.

### Games and Reconstructions

- [ai-rebuilds](https://github.com/a-barzanti/ai-rebuilds) - Abandoned games rebuilt for the open web from REA-derived behavior specs.
- [B2recomp](https://github.com/K0NL/B2recomp) - Unofficial static recompilation of Bayonetta 2 for Windows, built from your own legally dumped copy. Ships no game files or keys.
- [bonkheads](https://github.com/needleinahaystack3107/bonkheads) - Native Mac remake of the 90s game Bonkheads rebuilt from static analysis with REA and Ghidra, with JSON level editing.
- [card-games-to-go-revived](https://github.com/Ozdotdotdot/card-games-to-go-revived) - The 2002 Pocket PC card games revived in the browser after decompiling the Windows CE ARM executables with REA.
- [creative-destruction-reborn](https://github.com/crasyimperior/creative-destruction-reborn) - French and English. Local server and client mod to play Creative Destruction offline, a fan preservation project with no game files.
- [cuphead-apple-port-tools](https://github.com/IgnacioPardo/cuphead-apple-port-tools) - Experimental recovery tooling and native Apple helpers for Cuphead, with REA used in the analysis.
- [desktop-games-nostalgia](https://github.com/ucodia/desktop-games-nostalgia) - The 2000 Gemtree desktop-smashing toy ported to macOS and the browser with REA and Ghidra.
- [Dino-Island](https://github.com/merttcetn/Dino-Island) - macOS-focused recreation of Dino Island (2002) in Three.js, with REA and Ghidra research into the original.
- [dx-ball](https://github.com/N0zoM1z0/dx-ball) - The 1996 Windows game, version 1.07, reconstructed in C/C++ with REA and Codex, backed by original-x86 differential tests and byte-exact MSVC oracles.
- [fnv-rea](https://github.com/Matheus2250/fnv-rea) - How Fallout: New Vegas persists object positions across cells, traced with REA and Ghidra, then reimplemented clean-room.
- [gagarin](https://github.com/r-melvin/gagarin) - Decompilation of the Red Alert 2: Yuri's Revenge engine for software preservation.
- [getting-over-it-web-coop](https://github.com/BrenoSGTO/getting-over-it-web-coop) - Web co-op physics game recreating Getting Over It mechanics studied with REA, using Planck.js and WebRTC.
- [goldsrc-agent-kit](https://github.com/kirinchen/goldsrc-agent-kit) - Edit compiled GoldSrc and Counter-Strike 1.6 maps by talking to an agent, with engine rules verified through REA.
- [keen-clone](https://github.com/carlhako/keen-clone) - Native Linux SDL2 reimplementation of Commander Keen 1, reverse-engineered from the executable with REA and Ghidra.
- [lezac-decompilation](https://github.com/Hubert-Rybak/lezac-decompilation) - Evidence-backed decompilation of the DOS game Larax and Zaco with REA and Ghidra.
- [LStarwars-Decompile](https://github.com/nmdurkee/LStarwars-Decompile) - Lego Star Wars: The Complete Saga decompilation, with REA as the initial analysis toolkit.
- [mikropuhe](https://github.com/WokenBits/mikropuhe) - A 1990 Finnish MS-DOS speech synthesiser running again on modern systems, with REA as the way into the binary.
- [minesweeper-linux-recomp](https://github.com/NexonSU/minesweeper-linux-recomp) - Windows XP Minesweeper decompiled and ported to Linux by a locally running model through the REA MCP server.
- [mw3-re](https://github.com/telltaleatheist/mw3-re) - Learning to reverse engineer MechWarrior 3 with REA and rebuild its mechanics.
- [mystery-sdl](https://github.com/viny182/mystery-sdl) - SDL2 Linux port of the Microsoft Plus! Mystery screen saver, binaries analysed with REA. Needs your own copy.
- [neon-rooftops](https://github.com/kingabzpro/neon-rooftops) - Original pixel-art endless runner built after mapping the Chrome dinosaur engine statically with REA.
- [open-dark-colony](https://github.com/edulazaro/open-dark-colony) - Spanish. Playable browser clone of Dark Colony (1997) in TypeScript, formats recovered by reverse engineering. Needs the original files.
- [open-scrantic](https://github.com/glauberlima/open-scrantic) - Rust reimplementation of the 1992 Johnny Castaway screensaver for Windows, macOS, and Linux.
- [OpenBattlefield2](https://github.com/Moxnatiy/OpenBattlefield2) - Clean-room C++20 reimplementation of the Refractor 2 engine. Uses REA for function-level evidence, credited in its agent instructions rather than the README.
- [re-twist-tt2](https://github.com/jcchikikomori/re-twist-tt2) - Reconstruction of Text Twist 2 (2008) with REA and Ghidra, to play it with an updated dictionary.
- [rea-dino-reverse-engineering](https://github.com/zhxunzh84/rea-dino-reverse-engineering) - Chrome T-Rex Runner analysed with REA and Codex, reimplemented with regression tests.
- [rea-doom-term](https://github.com/schererstefan/rea-doom-term) - Terminal-only DOOM reconstruction in Rust with real WAD loading and equivalence tests.
- [rea-pinball-space-cadet](https://github.com/ibiscp/rea-pinball-space-cadet) - 3D Pinball Space Cadet rebuilt from its 1995 binary with REA and Ghidra, as a Python port and a JavaScript web version.
- [rea-radius-raid](https://github.com/RafaelOliveiraRocha/rea-radius-raid) - Portuguese. Codex and REA experiment investigating the browser game Radius Raid and changing its default weapon.
- [rea-ski-or-die-reconstruction](https://github.com/tuunanet/rea-ski-or-die-reconstruction) - The Snowball War minigame from Ski or Die (1990, MS-DOS) rebuilt in Rust and SDL2.
- [rea-subway-surfers](https://github.com/ahmedrazakhann/rea-subway-surfers) - Clean-room 3D endless runner engine reverse-engineered from Subway Surfers with REA.
- [rea-wows-water](https://github.com/z46-dev/rea-wows-water) - Reverse engineering World of Warships' water rendering with REA.
- [rustfighter](https://github.com/Mynd-labs/rustfighter) - Street Fighter 2 in Rust, with the analysis done in REA.
- [sacred-gold-ultrawide](https://github.com/Rampere-98/sacred-gold-ultrawide) - Sacred Gold (2004) on a 32:9 ultrawide: REA and Ghidra notes, a verified binary patcher, and the working fix.
- [samp-client-re](https://github.com/NathanKanaeru/samp-client-re) - Buildable clean-room reimplementation of the SA-MP 0.3.DL client, with the architecture map from REA and Ghidra.
- [th04](https://github.com/N0zoM1z0/th04) - Source reconstruction of Touhou 4 (PC-98). The bullet-ring maths is the subject of the official TH04 showcase.
- [ultima6](https://github.com/2lab-ai/ultima6) - Ultima VI for the Amiga reverse-engineered with REA and Ghidra and ported to Rust and WebAssembly. Engine only, bring your own game files.
- [UltraSunnyMoon](https://github.com/tylergraydev/UltraSunnyMoon) - Pokémon Ultra Sun decompilation with REA-led analysis, reproducible builds, and public verification tracking.

### Desktop Apps and Tools

- [60FPSVideo](https://github.com/wasim-osman/60FPSVideo) - Native macOS frame-interpolation app for Apple Silicon, with REA as the reverse-engineering toolchain.
- [AdamTerm](https://github.com/AdamLinCodes/AdamTerm) - Minimal macOS terminal built by pointing REA at Ghostty.
- [ananasar](https://github.com/andy778/ananasar) - Rust port of the public-domain Ananas Modbus/TCP tool, built with REA.
- [Ayah-Desktop](https://github.com/Coolbuster10/Ayah-Desktop) - The Ayah Quran app reverse-engineered for Linux and Windows desktops with Claude Code and REA.
- [blender-agent-sdk](https://github.com/yazzang-homelab/blender-agent-sdk) - Plain Python SDK for driving Blender from agents, grounded in REA and Ghidra analysis of Blender 5.2.
- [calendar-reconstruction](https://github.com/E2-Veera/calendar-reconstruction) - macOS Calendar rebuilt in SwiftUI from REA evidence, as a proof of concept.
- [clamp-mac](https://github.com/figtracer/clamp-mac) - Unofficial native macOS port of the Clamp clipper audio plugin, reconstructed with REA and Ghidra.
- [ClashMac-ReloadFix](https://github.com/Drafffffff/ClashMac-ReloadFix) - Unofficial local patch for a ClashMac subscription-reload bug, with REA-assisted analysis and offline regression tests.
- [claude-code-background](https://github.com/Henry-fan88/claude-code-background) - Interactive glyph-wind background lab reconstructed from a REA study of Claude Code.
- [DESIGN:OS Studio](https://github.com/jangtrinh/design-os-studio) - Independent desktop studio that reads and writes Figma .fig files and reimplements editor behaviour locally, after REA (morluto/rea 6.7.0) analysis documented in the project specs. Source-available under PolyForm Shield 1.0.0.
- [diodon-clone](https://github.com/h-gj/diodon-clone) - Chinese. The Diodon GTK clipboard manager replicated in Python from REA and Ghidra evidence.
- [DiskDude](https://github.com/heictojpgpics/DiskDude) - macOS disk space analyzer with Swift source recovered via REA's composed Ghidra workflow.
- [DiskLens](https://github.com/KarlssonChristoffer/DiskLens) - WinDirStat-style disk usage analyzer for Windows 11 in Rust, Tauri, and Svelte, started as a test of REA.
- [dji-reframe-linux](https://github.com/dhomoney/dji-reframe-linux) - Linux port of DJI's Reframe OFX plugin for DaVinci Resolve, reconstructed from the Windows binary with REA and Ghidra.
- [dsh-plugin-unreal-mcp](https://github.com/Ppppan9/dsh-plugin-unreal-mcp) - Drives Unreal Editor from DeepSeek Harness, reverse-engineered from Epic's official Claude Code Unreal plugin with REA.
- [edgestash](https://github.com/devtechedge/edgestash) - Self-hostable server speaking the Vercel Blob and Upstash Redis REST APIs, so the unmodified client libraries just work.
- [Esteban](https://github.com/H0R4T1U/Esteban) - Linux launcher modeled on Alfred 5, built from REA evidence with a GTK results box and per-compositor surface policy.
- [fastview-rea](https://github.com/dmytrobsp/fastview-rea) - Cross-platform Rust reconstruction of the Fast View 5 relay-protection oscillogram viewer, behavior proven by decompilation.
- [forest-clone](https://github.com/42-0p6180339887/forest-clone) - Chinese. Clean-room web version of the Forest focus timer built from REA-style behavior specs.
- [glide](https://github.com/michaelshimeles/glide) - Open-source Screen Studio in Rust, behavior reverse-engineered with REA and Claude.
- [goodnotes-dupe](https://github.com/atratheking/goodnotes-dupe) - Paperdesk, an unofficial Goodnotes-inspired notebook app for macOS and Windows built with REA-assisted analysis.
- [graph_view_rea](https://github.com/Chandukasireddy/graph_view_rea) - Obsidian's Graph View reverse-engineered and replicated with REA and agentic coding.
- [hexgrab](https://github.com/iammukeshm/hexgrab) - Tiny .NET 10 color picker for Windows, built from a REA study of the PowerToys Color Picker.
- [JTrac](https://github.com/Jerophin123/JTrac) - Self-hosted reimagining of the JTrac issue tracker, reverse-engineered with REA and rebuilt on Java 25 and Spring Boot 4.
- [KachraClean](https://github.com/nikhilrdeshpande/KachraClean) - Open-source macOS storage cleaner for developers, plus a clean-room case study of a commercial cleaner studied with REA.
- [kestrel](https://github.com/iamthehimansh/kestrel) - Android gaming environment for Apple Silicon Macs with a native Metal player, input mapping, and reproducible research.
- [ledger-reborn](https://github.com/lxistired/ledger-reborn) - Desktop accounting app for Mac and Windows, independently implemented after a REA and Ghidra study of QuickBooks Desktop. Posted as [Project #000001](https://github.com/morluto/rea/discussions/2198).
- [lilt](https://github.com/nitrimandylis/lilt) - Word-by-word lyrics on the macOS lock screen, an open clone of Verci rebuilt with Claude Code and REA.
- [lino](https://github.com/yruichen/lino) - File-first Markdown editor with a native macOS shell and Rust core, credits REA's application analysis tools.
- [mini-t3](https://github.com/Pawanp-23/mini-t3) - Small T3 Code-style desktop chat app that drives the Codex app-server over JSON-RPC, built after studying T3 Code with REA.
- [mucrab](https://github.com/soyrochus/mucrab) - Rust port of the Java file manager muCommander, recovered with REA and a JVM decompiler.
- [open-claude-ui](https://github.com/Caho1/open-claude-ui) - Chinese. High-fidelity recreation of the Claude design system and interaction behavior from a REA teardown.
- [open-obsidian](https://github.com/JingHao-Leon/open-obsidian) - Clean-room local-first Markdown vault with wikilinks, backlinks, graph view, and a plugin API, reverse-engineered with REA.
- [pasto](https://github.com/yingyanzhitong/pasto) - Chinese. Free, offline native macOS clipboard tool independently rewritten in Swift from REA evidence on the Paste app.
- [quicken-2002-dumper](https://github.com/bitwisecook/quicken-2002-dumper) - Public-domain Quicken 2002 data file dumper and format notes.
- [rea-capcut](https://github.com/Xiangyu-CAS/rea-capcut) - ReaCut, an open-source video editor built in Electron after REA-assisted research into CapCut's local behavior and project format.
- [rea-claude-code](https://github.com/victcn/rea-claude-code) - Static and runtime source reconstruction of Claude Code via REA.
- [rea-codex](https://github.com/victcn/rea-codex) - Static and binary source reconstruction of the OpenAI Codex CLI via REA.
- [rea-paint-clone](https://github.com/takkekatechie/rea-paint-clone) - Paint-style image editor in one HTML file, rebuilt from REA behavior analysis.
- [REA-Studio-Lab](https://github.com/tashuo111/REA-Studio-Lab) - Windows screen recorder and zoom editor prototype with mouse-follow zoom and 4K export.
- [rec-rs](https://github.com/michaelshimeles/rec-rs) - macOS screen and camera recorder in Rust, an OBS alternative studied with REA.
- [RENotepad](https://github.com/nikkoxgonzales/RENotepad) - Windows 10 Notepad rebuilt in Rust with the Windows 11 look, analysed with Ghidra through REA.
- [review](https://github.com/KingDomino/review) - Preview-style PDF and image viewer and editor for Linux in Rust, with the Preview analysis done in REA.
- [sketch](https://github.com/michaelshimeles/sketch) - Native Rust infinite-canvas design app, clean-room reimplementation studied with REA and Claude Code.
- [snipclone](https://github.com/AndroPlus/snipclone) - Clean-room Windows snipping tool built with Claude Code after studying Snipping Tool with REA.
- [taskly](https://github.com/mateusrezendeps19/taskly) - Offline desktop kanban board whose Electron shell was rebuilt from a REA analysis of the Trello desktop app.
- [tax-reborn](https://github.com/lxistired/tax-reborn) - Offline US personal tax preparation for desktop and Android, with REA tracing the original calculation resources. Posted as [Project #000002](https://github.com/morluto/rea/discussions/3110).
- [terminal](https://github.com/michaelshimeles/terminal) - Bloomberg-style trading terminal in Rust, with chart behavior studied through REA's website mode.
- [uniswap-v2-reborn](https://github.com/devtechedge/uniswap-v2-reborn) - Uniswap v2 rebuilt clean-room from mainnet bytecode, with REA-recovered specs and Solidity proven equal by tests.
- [vitals-clone](https://github.com/Samin12/vitals-clone) - SwiftUI menu-bar activity monitor rebuilt from a static REA analysis of the shipped Vitals app.
- [WH3SaveEditor](https://github.com/davehornik/WH3SaveEditor) - Total War: Warhammer 3 save editor, formats recovered with REA on top of Ghidra.
- [wispr-flow-rea-teardown](https://github.com/az9713/wispr-flow-rea-teardown) - Static teardown of Wispr Flow's voice pipeline plus a 64-line local rebuild with test receipts.
- [xenu-link-sleuth-web](https://github.com/acalero-shakers/xenu-link-sleuth-web) - Xenu's Link Sleuth rebuilt as a web app with a faithful Win95 UI and spider, reverse-engineered from the binary with REA.
- [xRAR](https://github.com/dekkaaa9/xRAR) - WinRAR-inspired file archiver in C# and WPF, reverse-engineered from the WinRAR binary with REA and Ghidra.
- [Zotion](https://github.com/jocarvalhosantos/Zotion) - Portuguese. Independent Notion-style web app with workspaces, a block editor, databases, and local meeting recording.

### Creative and Office Suites

The ArtCraft "Crafting Apps" by storytold: Adobe, Microsoft Office, and other professional tools reimplemented in pure Rust with Claude, launched in the same week REA went viral. Note that the author describes them as clean-room work without reverse engineering and the repositories do not credit REA. All are early alpha, dual-licensed MIT or Apache-2.0, and available from [getartcraft.com](https://getartcraft.com).

Adobe alternatives:

- [AniCraft](https://github.com/storytold/AniCraft) - 2D animation editor in the style of Animate.
- [DesignCraft](https://github.com/storytold/designcraft) - Page and layout design in the style of InDesign.
- [EffectCraft](https://github.com/storytold/effectcraft) - Motion graphics and compositing in the style of After Effects.
- [FilmCraft](https://github.com/storytold/filmcraft) - Nonlinear video editor in the style of Premiere Pro.
- [LightCraft](https://github.com/storytold/lightcraft) - Non-destructive photo editor in the style of Lightroom.
- [PdfCraft](https://github.com/storytold/pdfcraft) - PDF reader and editor in the style of Acrobat.
- [PhotoCraft](https://github.com/storytold/photocraft) - Photo editor in the style of Photoshop. The flagship, and the most-starred of the suite.
- [VectorCraft](https://github.com/storytold/vectorcraft) - Vector art tool in the style of Illustrator.

Microsoft Office alternatives:

- [DeckCraft](https://github.com/storytold/deckcraft) - Presentations and slide shows in the style of PowerPoint.
- [GridCraft](https://github.com/storytold/gridcraft) - Clean-room spreadsheet in the style of Excel.
- [WordCraft](https://github.com/storytold/wordcraft) - Clean-room reimplementation of Word.

Other professional tools:

- [ArtCraft](https://github.com/storytold/artcraft) - The crafting engine the suite is built around, and the project's main repository.
- [CADCraft](https://github.com/storytold/cadcraft) - Computer-aided design and drafting in the style of AutoCAD.
- [Craft Launcher](https://github.com/storytold/craft-launcher) - Installs and updates all of the apps above.
- [FigCraft](https://github.com/storytold/figcraft) - Interface design and prototyping in the style of Figma.
- [SoundCraft](https://github.com/storytold/soundcraft) - Digital audio workstation in the style of Avid Pro Tools.

### Hardware, Drivers, and Protocols

- [aklink](https://github.com/AaditPani-RVU/aklink) - Offline Linux control suite for the AJAZZ AK820 Pro keyboard: lighting, per-key RGB, the TFT screen, and profiles.
- [blackweb-mouse-config](https://github.com/moxwel/blackweb-mouse-config) - Unofficial cross-platform configurator for Blackweb gaming mice.
- [Gamemax-linux-apps](https://github.com/oxpoe/Gamemax-linux-apps) - Linux bridge and tray app for the LCD panel of GAMEMAX AIO coolers, from REA managed-code analysis and Ghidra.
- [go-brother-scan-to-network-server](https://github.com/aurimasniekis/go-brother-scan-to-network-server) - Replaces Brother's Scan to PC software with a small Go server that routes scans to SMB, FTP, S3, or a folder.
- [ha-govee-ring](https://github.com/raulpetruta/ha-govee-ring) - Home Assistant control of a Govee ceiling light's ring separately from its panel, fully local, protocol found with REA.
- [iledcolor-backpack](https://github.com/PeterkoCZ91/iledcolor-backpack) - Open-source Android app and BLE protocol documentation for iledcolor LED backpacks.
- [lsc-control](https://github.com/BLK185/lsc-control) - French. Personal Windows app for LSC smart bulbs with local and cloud commands, developed with Codex and REA.
- [mfigamepadfeeder-linux](https://github.com/Coolbuster10/mfigamepadfeeder-linux) - Linux port of mfigamepadfeeder for MFi game controllers, reverse-engineered with Claude Code and REA.
- [MiTV-Remote](https://github.com/EndLess728/MiTV-Remote) - Xiaomi TV remote for macOS, Android, and iOS, with the undocumented MiLink protocol reverse-engineered with REA.
- [open-mx870](https://github.com/Fileboss/open-mx870) - Extracting the communication protocol from an old Canon Windows driver with REA to use the printer from an ARM Mac.
- [picoprint](https://github.com/bigtower17/picoprint) - Makes the LX-D02 Bluetooth thermal printer a regular Windows printer after recovering the app's CRC16 handshake from a Hermes bundle. Write-up in [discussion #4152](https://github.com/morluto/rea/discussions/4152).
- [redragon-controller](https://github.com/taskengineassistant/redragon-controller) - Redragon peripheral controller in Python and hidapi, containerised with Docker, reverse-engineered with REA.
- [remote-me](https://github.com/jxgedouard/remote-me) - Web remote for Apple TV and LG TVs, built by reverse-engineering Apple's own remote with REA and Ghidra.
- [samsung-tv-remote](https://github.com/Duyfrom/samsung-tv-remote) - macOS menu bar remote for a 2016 Samsung Tizen TV, protocol recovered from Samsung's .NET assemblies with REA.
- [soundconnect-desktop](https://github.com/B-Howell/soundconnect-desktop) - Unofficial Windows controller for Sony Bluetooth headphones, built as a test drive of REA.
- [TVSRideCompanion](https://github.com/athulkrishna2015/TVSRideCompanion) - Companion app for TVS SmartXonnect motorcycle clusters that mirrors navigation over Bluetooth LE with no account or server.
- [vd-streamer-linux](https://github.com/cudanexus/vd-streamer-linux) - Unofficial Linux port of the Virtual Desktop Streamer for Quest, Pico, and Vive headsets, built with Claude Code and REA.
- [VSL-DSP](https://github.com/grisuno/VSL-DSP) - Linux kernel module for the PreSonus AudioBox VSL family, with some vendor-library findings from REA.
- [xid8300-linux](https://github.com/Shirozo/xid8300-linux) - Linux CUPS driver for Matica XID8300 and XID8100 card printers, reverse-engineered with REA and Claude Code.
- [yamaha-rs-232c](https://github.com/zqushair/yamaha-rs-232c) - Serial control of a Yamaha RX-V2500 receiver with MQTT and Home Assistant discovery, frames recovered from the dealer application with REA.

### Analyses, Audits, and Evaluations

- [A stripped bzip2 build on Linux](https://github.com/morluto/rea/discussions/2254) - What REA returned on a stripped binary, checked against the build and the docs.
- [adb-reversed-source](https://github.com/ammisaidkaidi/adb-reversed-source) - Reverse-engineered source of the Android Debug Bridge binary produced with the REA skill workflow and Ghidra.
- [agentic-reverse-engineering-lab](https://github.com/dnoyacouselo/agentic-reverse-engineering-lab) - Behavioral reconstruction of classic Windows Notepad with REA and Ghidra, verified by 26 message-driven tests.
- [anti-bla](https://github.com/ShambaC/anti-bla) - Read-only overlay for REA that recognises BLA-hardened artifacts and gets analysis moving again. The other side of the arms race.
- [anti-rea](https://github.com/848gaming/anti-rea) - Defensive toolkit that hardens Flutter, .NET, and Electron builds against REA-style analysis.
- [antirea](https://github.com/MockirDev/antirea) - Protects a project from REA-style agents with instruction barriers, terminal shims, and build hardening.
- [app-teardowns](https://github.com/piyush140104/app-teardowns) - Static teardowns of everyday apps: architecture, capabilities, network surface, and undocumented switches, each claim citing a file and line.
- [Benchmarks: REA on Linux](https://github.com/morluto/rea/discussions/1998) - Startup times on Node 22, 24, and 26 plus five local models.
- [bla](https://github.com/qybaihe/bla) - Blind LLM Agents, a defensive shield that hardens binaries, Electron apps, JS bundles, and WebAssembly against REA-style agents.
- [capcut-rea](https://github.com/marcosp34bpm/capcut-rea) - REA analysis of CapCut's architecture and native editor API, with reconstruction obligation ledgers.
- [die-a-rea](https://github.com/danihelenterprises/die-a-rea) - Decompiler interference engine that tests defenses against REA and GhidraMCP.
- [discord-rea-analysis](https://github.com/brkNx/discord-rea-analysis) - End-to-end architectural analysis of Discord Desktop via REA, every claim backed by evidence records and digests.
- [dramalive-analysis](https://github.com/barhomus10/dramalive-analysis) - Spanish. Documented analysis of a native APK plus Flutter PWA with ten security findings.
- [First speed results: kuna, rsleigh, and Ghidra](https://github.com/morluto/rea/discussions/3858) - Engine comparison on the same three files.
- [fmseasonhub-re](https://github.com/chilliesdev/fmseasonhub-re) - Reverse-engineering analysis of FM Season Hub with REA.
- [forward-engineer-anything](https://github.com/MarsBaseX1/forward-engineer-anything) - Chinese and English. Hardening framework for Windows and macOS desktop apps to reduce what REA-style analysis can recover.
- [game-frankenstein](https://github.com/blacksinisterx/game-frankenstein) - REA pointed at six MIT-licensed browser games after minifying them the way shipped games are, to test what it recovers.
- [gcmob-reverse-engineering](https://github.com/pradhankukiran/gcmob-reverse-engineering) - Technical report on the gCMOB Android camera client using REA and Ghidra.
- [herculesdefierro](https://github.com/Javilonte/herculesdefierro) - Reverse-engineering notes and Ghidra-decompiled analysis of the Hercules mainframe emulator, produced with REA 6.5.0.
- [how-it-works](https://github.com/DevelopersGlobal/how-it-works) - Plain-English explainers of how popular apps work, with every claim linked to REA evidence and inferences marked.
- [how-vscode-remembers-unsaved-work](https://github.com/RittikaJ/how-vscode-remembers-unsaved-work) - Hands-on tutorial investigating VS Code Hot Exit with REA, with reproducible checks and honest tool limits.
- [leanrea](https://github.com/aicodeking/leanrea) - One 8 KB skill file that replaces REA with plain CLI tools and no MCP, benchmarked as faster and cheaper. A critical alternative worth reading.
- [malware-reverse](https://github.com/CodeGeeksAI/malware-reverse) - Defensive malware analysis with REA, Ghidra, and Codex: evidence-based case studies and setup guides.
- [OpenBSD_netcat_REA](https://github.com/NullLabTests/OpenBSD_netcat_REA) - Static analysis of the netcat-openbsd binary with REA and Ghidra, documented end to end.
- [opensource-rea-lab](https://github.com/martinlofranodeoliveira/opensource-rea-lab) - Offline npm package auditing and reproducible REA analyses of published open-source artifacts.
- [Outside-in leak check of a Next.js and Stripe app](https://github.com/morluto/rea/discussions/1406) - Black-box audit of a production portal with REA's browser tools. Found one real HTTPS issue.
- [papertrade-contract-research](https://github.com/aa-matthew/papertrade-contract-research) - REA reconstructions of deployed EVM contracts, with recovered Solidity and local verification.
- [papertrade-research](https://github.com/KoNit-K/papertrade-research) - Independent REA study of Papertrade's frontend flows, contract bytecode, trading costs, and liquidations.
- [rea-agent-crash-postmortem](https://github.com/j6995693-collab/rea-agent-crash-postmortem) - How REA's 207-tool MCP server thrashed a local agent's context window, investigated to root cause and fixed.
- [rea-benchmark](https://github.com/manageryzy/rea-benchmark) - Agent benchmark for reverse engineering using REA.
- [rea-benchmarks](https://github.com/Adkid-Zephyr/rea-benchmarks) - Independent, reproducible visual reconstruction benchmarks with REA across coding models, with audits and interactive comparisons.
- [REA-demo](https://github.com/az9713/REA-demo) - REA reverse-engineering its own installed package, with the receipt.
- [rea-groundtruth](https://github.com/UnknownHacker1/rea-groundtruth) - Compares what REA reports against the actual code, with one-command repros for its blind spots.
- [rea-hardening-lab](https://github.com/Frostdev7506/rea-hardening-lab) - Next.js demo comparing REA analysis before and after hardening, with reproducible evidence.
- [rea-key-demo](https://github.com/byteguts/rea-key-demo) - An agent rebuilds a request signer from a stripped binary while a redacting MCP proxy keeps secrets out. Companion to a video.
- [rea-netron-analysis](https://github.com/binbinao/rea-netron-analysis) - Architecture analysis of the Netron model viewer that drives a Rust reimplementation.
- [rea-platform-validation-lab](https://github.com/danielobede20-pixel/rea-platform-validation-lab) - Isolated Linux validation lab for REA and Ghidra on synthetic open-source targets.
- [rea-research-lab](https://github.com/Ginderlax/rea-research-lab) - Ten reproducible reverse-engineering studies with REA: evidence, independent reconstructions, and differential tests.
- [rea-security-threat-monograph](https://github.com/techdeveloper-org/rea-security-threat-monograph) - Multi-agent security audit of REA's host execution risks, indirect prompt injection, and legal exposure.
- [rea-video-codec-study](https://github.com/qinyishcn/rea-video-codec-study) - Chinese. Which encoding parameters can be recovered from a commercial video client, checked against native transcoding experiments.
- [reap-shield](https://github.com/Teddy041/reap-shield) - Static threat inspection that unpacks archives, installers, documents, and Electron apps without running them.
- [reaproof](https://github.com/Junhan2/reaproof) - Rates how exposed a shipped app is to REA-style agents and closes what can be closed.
- [reverse-engineering-case-studies](https://github.com/TiagoAntunes-Dev/reverse-engineering-case-studies) - How features of real apps work, investigated statically with REA, with limits and independent reimplementations.
- [screenstudio-rea-research](https://github.com/Royo-Qiao/screenstudio-rea-research) - Case study of Screen Studio on Apple Silicon: Electron and Mach-O inspection and video export.
- [whisper-txt-writer-REA](https://github.com/Jaweria-Tahir/whisper-txt-writer-REA) - How whisper.cpp saves speech to a text file, studied with REA and Ghidra.
- [x6831-analysis](https://github.com/jhonneiber/x6831-analysis) - Spanish. Static analysis of the Infinix X6831 prebuilt arm64 kernel with REA and headless Ghidra in GitHub Actions.
- [zapier-teardown](https://github.com/bigA2/zapier-teardown) - How Zapier works, from public sources with REA and scripts.

## Documentation by Target

### Native Binaries

- [Binary diagnostics](https://github.com/morluto/rea/blob/main/docs/binary-diagnostics.md) - Offline ELF layout and format checks.
- [EVM bytecode](https://github.com/morluto/rea/blob/main/docs/evm-bytecode.md) - Smart contract bytecode analysis.
- Ghidra platform notes: [DOS](https://github.com/morluto/rea/blob/main/docs/ghidra-dos.md), [MIPS](https://github.com/morluto/rea/blob/main/docs/ghidra-mips.md), [PowerPC](https://github.com/morluto/rea/blob/main/docs/ghidra-ppc.md), [PSP](https://github.com/morluto/rea/blob/main/docs/ghidra-psp.md), [RISC-V](https://github.com/morluto/rea/blob/main/docs/ghidra-riscv.md), [.NET NativeAOT](https://github.com/morluto/rea/blob/main/docs/ghidra-nativeaot.md), [Windows](https://github.com/morluto/rea/blob/main/docs/windows-ghidra-p0.md).
- [Ghidra provider](https://github.com/morluto/rea/blob/main/docs/ghidra-provider.md) - Free engine path. Needs a JDK 21 or newer.
- [Go binaries](https://github.com/morluto/rea/blob/main/docs/go-binaries.md) - Symbol recovery and runtime structures in Go executables.
- [IDA provider](https://github.com/morluto/rea/blob/main/docs/ida-provider.md) - Using an existing IDA Pro install.
- [Raw binary](https://github.com/morluto/rea/blob/main/docs/raw-binary.md) - Headerless images and unknown formats.
- [Recorded crashes](https://github.com/morluto/rea/blob/main/docs/recorded-crashes.md) - Reading Linux crash recordings.
- [Rust binaries](https://github.com/morluto/rea/blob/main/docs/rust-binaries.md) - Working with Rust mangling and panics.
- [WebAssembly artifacts](https://github.com/morluto/rea/blob/main/docs/wasm-artifacts.md) - Inspecting WebAssembly modules.

### JavaScript, Electron, and Web

- [Browser observation](https://github.com/morluto/rea/blob/main/docs/browser-observation.md) - Capturing live website behavior.
- [Electron fuses](https://github.com/morluto/rea/blob/main/docs/electron-fuses.md) - What Electron fuses allow and block.
- [Electron observation](https://github.com/morluto/rea/blob/main/docs/electron-observation.md) - Attaching to packaged Electron apps.
- [JavaScript application graph](https://github.com/morluto/rea/blob/main/docs/javascript-application-graph.md) - Modules, imports, and Electron boundaries as JSON.
- [JavaScript artifact reconstruction](https://github.com/morluto/rea/blob/main/docs/javascript-artifact-reconstruction.md) - Rebuilding bundles into modules.
- [JavaScript recovery](https://github.com/morluto/rea/blob/main/docs/javascript-recovery.md) - Deminifying and recovering readable source.
- [JavaScript runtime observation](https://github.com/morluto/rea/blob/main/docs/javascript-runtime-observation.md) - Watching code execute in a Chrome-family browser.
- [Packet captures](https://github.com/morluto/rea/blob/main/docs/packet-captures.md) and [PCAP analysis](https://github.com/morluto/rea/blob/main/docs/pcap-analysis.md) - Network-level evidence.
- [Web network captures](https://github.com/morluto/rea/blob/main/docs/web-network-captures.md) - HAR and SAZ files.
- [Website module trace](https://github.com/morluto/rea/blob/main/docs/website-module-trace.md) - Following a feature through a site's scripts.
- [Website script export](https://github.com/morluto/rea/blob/main/docs/website-script-export.md) - Pulling scripts out of a live page.

### Mobile and Managed Code

- [ADB device analysis](https://github.com/morluto/rea/blob/main/docs/adb-device-analysis.md) - Working against a connected Android device.
- [Android analysis](https://github.com/morluto/rea/blob/main/docs/android-analysis.md) - APKs via JADX. Needs a JDK.
- [Apktool resource analysis](https://github.com/morluto/rea/blob/main/docs/apktool-resource-analysis.md) - Resources, manifests, and layouts.
- [Apple application analysis](https://github.com/morluto/rea/blob/main/docs/apple-application-analysis.md) - macOS and iOS app bundles.
- [Flutter analysis](https://github.com/morluto/rea/blob/main/docs/flutter-analysis.md) - Dart snapshots in Flutter apps.
- [HarmonyOS analysis](https://github.com/morluto/rea/blob/main/docs/harmony-analysis.md) - HarmonyOS packages.
- [JEB analysis](https://github.com/morluto/rea/blob/main/docs/jeb-analysis.md) - Using existing JEB projects.
- [Managed code analysis](https://github.com/morluto/rea/blob/main/docs/managed-code-analysis.md) - .NET assemblies without a native engine.

### Firmware, Hardware, and Runtime

- [Firmware analysis](https://github.com/morluto/rea/blob/main/docs/firmware-analysis.md) - Embedded images.
- [Frida instrumentation](https://github.com/morluto/rea/blob/main/docs/frida-instrumentation.md) - Dynamic hooks with Frida.
- [Process capture](https://github.com/morluto/rea/blob/main/docs/process-capture.md) - Observing a running process.
- [Signal recordings](https://github.com/morluto/rea/blob/main/docs/signal-recordings.md) - Logic-analyzer captures.
- [SQLite databases](https://github.com/morluto/rea/blob/main/docs/sqlite-databases.md) - Inspecting app data stores.

## Integrations and Agent Setup

- [A 32K local model drove REA over MCP](https://github.com/morluto/rea/discussions/3098) - Running REA with a small local model, 3 of 3 tasks with 10 tools.
- [Client configuration](https://github.com/morluto/rea/blob/main/docs/client-configuration.md) - Manual MCP registration for any agent with local MCP support.
- [Client verification](https://github.com/morluto/rea/blob/main/docs/client-verification.md) - Confirm your agent sees the REA tools.
- [MCP contracts](https://github.com/morluto/rea/blob/main/docs/mcp-contracts.md) - Tool inputs, outputs, and guarantees.
- [MCP prompts](https://github.com/morluto/rea/blob/main/docs/mcp-prompts.md) - Prompt templates REA exposes to agents.
- [morluto/rea on skills.sh](https://www.skills.sh/morluto/rea) - Install the bundled skills with `npx skills add morluto/rea`.
- [REA as a DSH plugin](https://www.dshplugin.store/plugin/morluto/rea) - Plugin store listing.
- [Reverse Engineer Anything skill on TypingMind](https://www.typingmind.com/skills/morluto-reverse-engineer-anything) - Skill packaging for other LLM frontends.

### Tools Built on REA

- [ai-reverse-engineering-agent-skill](https://github.com/dairymatrix-collab/ai-reverse-engineering-agent-skill) - Portable, evidence-first agent skill for lawful reverse engineering with REA CLI and MCP workflows.
- [anyrea](https://github.com/ahmedmetered/anyrea) - Universal MCP bridge and agent-native skill that brings REA to whichever agent you already use.
- [appbeam](https://github.com/alanhu0513-oss/appbeam) - Reverse-engineers an app with REA, rewrites it as Expo components with Gemini, and deploys it live to Vercel.
- [Auto-CLI](https://github.com/Northernator/Auto-CLI) - Point it at software and get an agent-native CLI, with REA recon in and a CLI harness out.
- [better-rea](https://github.com/ww-w-ai/better-rea) - Runs REA inside an evidence-and-limits loop where every conclusion is a checked claim.
- [binsight](https://github.com/Alessiolucini/binsight) - Offline, cross-platform static reverse-engineering intelligence for agents and the CLI, built on REA.
- [CalcoWeb](https://github.com/Edwin1719/CalcoWeb) - Spanish. Captures a web page with REA and rebuilds it over the original with editable palette and text layers.
- [CleanRoom](https://github.com/Sage-is/CleanRoom) - Python reimplementation of REA as a local MCP server and CLI with pageable evidence. AGPL-3.0.
- [coop-anything](https://github.com/cranebeaker/coop-anything) - MCP server and playbook for adding online or split-screen co-op to single-player games, paired with REA for the analysis.
- [crashlens](https://github.com/mingleiw/crashlens) - Finds why a program crashed when the logs say nothing, walking an REA-connected agent from a core dump to a cause.
- [dsh-rea-plugin](https://github.com/jiuyou-7411/dsh-rea-plugin) - Chinese. Fully Chinese workbench UI over 220 REA tools with call statistics, error translation, and one-click engine install.
- [eleven](https://github.com/Zfinix/eleven) - Agent-first reverse engineering for macOS, Windows, and Linux. Any ACP agent reads, renames, and patches binaries, with native code read by Ghidra through REA.
- [ENG.REVERSA-TOOLKIT](https://github.com/SanctusLocalHost/ENG.REVERSA-TOOLKIT) - Portuguese. Modular CLI with per-target workspaces over REA, Ghidra, decomp.wtf, and rizin engines.
- [era-agent](https://github.com/dav1dngy/era-agent) - Evidence-driven reverse-engineering agent built on REA with a controlled Improvement Lab.
- [fea](https://github.com/surajse/fea) - Forward Engineer Anything. Consumes REA's analysis as the reader and runs the verified reimplementation loop.
- [feature-heist](https://github.com/devtechedge/feature-heist) - Turns REA evidence into tested TypeScript rebuilds, capturing, hashing, and scaffolding from REA output.
- [hermes-rea-cli](https://github.com/lesterppo/hermes-rea-cli) - Token-efficient CLI front end for REA built for agents, with warm on-disk analyses.
- [marrow](https://github.com/utabk/marrow) - Desktop GUI for REA with a classic code browser, decompiler, function graph, and all REA tools. Formerly REA Studio.
- [omarchy-rea-hud](https://github.com/GPTmadeit/omarchy-rea-hud) - Animated Omarchy shell HUD showing live REA jobs from Claude Code.
- [omnirea](https://github.com/yashh1323/omnirea) - Two-tier framework combining REA tools, CPU emulation parity checks, and fast CLI recon.
- [probekit](https://github.com/lrzdeveloper/probekit) - Installs an app-security skill plus the REA MCP server into Claude Code, Codex, Cursor, and Gemini CLI.
- [pyrea](https://github.com/mustaph333/pyrea) - Reverse engineer programs you have no source for, from Python, with evidence.
- [re-agent](https://github.com/heaven-hm/re-agent) - Modular agent skills with evidence-backed static, runtime, and memory analysis for authorized legacy software maintenance.
- [rea-addons](https://github.com/majbal87/rea-addons) - PlayStation 1 reverse-engineering skill and Apple Silicon notes for REA.
- [rea-agent-skill](https://github.com/thisisntartificial/rea-agent-skill) - Agent skill implementing the REA workflow with detailed reverse-engineering prompts.
- [REA-Argonaut](https://github.com/PNWcoastie/REA-Argonaut) - Superset of REA with verified Rust reconstruction kits for Gemini and Google Antigravity.
- [rea-casebook](https://github.com/pablodiazjorge/rea-casebook) - Claude Code mod that keeps a live casebook of the evidence REA gives the agent, with Markdown export.
- [rea-comfyui-bridge](https://github.com/chengyansen-ai/rea-comfyui-bridge) - REA investigations of creative apps paired with read-only ComfyUI workflow audits.
- [rea-engine](https://github.com/0xHavoc/rea-engine) - Static and runtime investigation, evidence-backed reconstruction, and differential verification for coding agents.
- [REA-For-Web](https://github.com/sulaimwn/REA-For-Web) - Web service that explores uploaded apps, visualises their architecture, and answers questions about how they work.
- [rea-from-api](https://github.com/vitorcgo/rea-from-api) - Discovers how a website serves its data, proves it with evidence, and exports OpenAPI 3.1 with tested TypeScript and Python clients.
- [rea-ghidra-toolkit](https://github.com/ethanhunt1981/rea-ghidra-toolkit) - Evidence-oriented REA and Ghidra workflows for native Windows code, with read-only PE32 and Delphi tools.
- [rea-jev](https://github.com/juan-viox/rea-jev) - Claude Code plugin that pairs REA with a verification workflow.
- [rea-light-mcp](https://github.com/funkeyyou/rea-light-mcp) - Chinese. Lightweight stateful REA MCP for Codex that loads four tools at startup and fetches schemas on demand.
- [rea-lite-skill](https://github.com/z3275630-ops/rea-lite-skill) - Keeps all 207 REA tools but loads their definitions on demand to cut upfront context.
- [rea-on-demand](https://github.com/scp-666-hub/rea-on-demand) - Agent skill that borrows REA as an on-demand CLI instead of loading its full MCP server.
- [rea-python](https://github.com/kandada/rea-python) - Unofficial Python port of REA for Python-based agent stacks.
- [REA-Reconstruction-Companion](https://github.com/ShadowSwaps/REA-Reconstruction-Companion) - Model-independent agent skill for evidence-based software reconstruction with REA.
- [REA-RETRO-9](https://github.com/benicasa2/REA-RETRO-9) - Portuguese. REA extension adding Ghidra-backed static analysis of 6502, 65816, 8080, 6800, 6809, and Z80 binaries.
- [REA-ReverseEngineerAndroid](https://github.com/Hubupup/REA-ReverseEngineerAndroid) - Lower-context REA variant designed for Android APKs, device state, and runtime.
- [rea-rl-mcp](https://github.com/vtrsharvin-sj/rea-rl-mcp) - Text-first MCP that wraps real REA tools with local Q-learning, knowledge export, and frontend reconstruction.
- [rea-rs](https://github.com/jlien/rea-rs) - Clean-room Rust MCP toolkit for inspecting Mach-O, ELF, PE, and LE binaries.
- [rea-rust](https://github.com/nanashili/rea-rust) - Rust port of REA with CLI and MCP workflows and a native Ghidra worker.
- [rea-studio](https://github.com/theyishaik-lab/rea-studio) - Local web UI to browse REA's tools, run them on your own files, and read the evidence.
- [rea-ui](https://github.com/wyfirstname/rea-ui) - Graphical front-end for the REA CLI. Windows portable build with 153 schema-generated commands, no Node install needed.
- [rea-vm](https://github.com/bfssodifficult-design/rea-vm) - VM interface for REA that pairs static analysis with authorized dynamic evidence and graded reports.
- [rea-web](https://github.com/lordginge/rea-web) - Web UI for REA: paste a URL, get evidence-backed analysis of the page, scripts, network, console, and storage.
- [REA-Website-Rebuild](https://github.com/thedileepkumar-dk/REA-Website-Rebuild) - Portable agent skill to rebuild website workflows from REA evidence with an original UI.
- [rea-windows](https://github.com/Northernator/rea-windows) - Windows native UI provider for REA: UI Automation observation and scenario driving for GUI-only apps.
- [rea-workbench (NIU-123370)](https://github.com/NIU-123370/rea-workbench) - Local single-user software-archaeology workbench on REA 6.4.0.
- [rea-workspace-template](https://github.com/dobest1024/rea-workspace-template) - Evidence-first workspace template for REA with Claude Code and Codex.
- [ReaFuse](https://github.com/sickpyramid/ReaFuse) - Dissects two JS/TS projects with REA and fuses their capabilities into a new verified one.
- [REAgraph](https://github.com/Graphify-Labs/REAgraph) - Persistent graph memory and structural diff for REA-style findings.
- [REAstudio](https://github.com/xak1234/REAstudio) - Native Windows coding playground with bundled REA and Ghidra, evidence-backed specs, and reconstruction oracle checks.
- [REO](https://github.com/abeeropu/REO) - Reverse Engineering Orchestrator that conducts Ghidra, REA, and other tools autonomously.
- [rev-agent](https://github.com/sami-mag07/rev-agent) - German. Autonomous reverse-engineering agent for Claude Code using radare2 natively and REA for everything else.
- [reverse-engineer](https://github.com/neelesh9924/reverse-engineer) - Desktop studio for REA with Claude: 229 tools, findings with evidence and limits.
- [reverse-engineer-anything-beta-improved](https://github.com/67rb/reverse-engineer-anything-beta-improved) - Local macOS analyzer UI for JavaScript, Electron apps, and linked web pages, with optional ChatGPT explanations.
- [reverse-engineer-anything-self-learning-loop](https://github.com/Speedrunlab/reverse-engineer-anything-self-learning-loop) - Examine a product you are authorised to rebuild, build your own, and keep a learning loop across runs.
- [reverse-engineer-everything](https://github.com/gryszzz/reverse-engineer-everything) - Local workbench for evidence-backed investigation and bounded verification, built on the REA engine.
- [reverse-engineer-skill](https://github.com/Wamikmk/reverse-engineer-skill) - Codex skill for evidence-based REA investigation and clean-room reconstruction, with a beginner guide.
- [reverse-engineering-carve](https://github.com/LuckyFishOno/reverse-engineering-carve) - Companion MCP that turns REA evidence into reusable capabilities and explicit behavior contracts.
- [reverse-engineering-workbench](https://github.com/bingxijun/reverse-engineering-workbench) - Windows and .NET workbench plus Codex skill with traceable evidence and verified resume.
- [reverseport](https://github.com/laaielichter/reverseport) - CLI and MCP server that takes apart apps and games and ports them to Godot, Unity, Unreal, or three.js.
- [software-rebuild-codex](https://github.com/yurongfu-01/software-rebuild-codex) - Evidence-based understanding and independent reimplementation for Codex with REA, reverse-skill, and PentAGI adapters.
- [sprintailab](https://github.com/nezuko-afk/sprintailab) - MCP governance proxy for REA: authorized targets only, tiered tools, and a tamper-evident audit log.
- [stack-xray](https://github.com/jatingargiitk/stack-xray) - Diagram of how a startup's product is built, including which AI providers it really uses, with traffic captured through REA.
- [tracea](https://github.com/Hisernberg/tracea) - Dynamic reverse engineering for agents: hooks, syscalls, memory, and network as evidence records. The dynamic half to REA's static half.
- [tracebrief](https://github.com/dany331x/tracebrief) - Turns a REA evidence bundle into an evidence-first reverse-engineering report.
- [traceforge](https://github.com/Alps-is-Core/traceforge) - Local workbench with an evidence ledger, version diffs, dependency maps, and offline reports over REA's pinned engine.
- [trinetra](https://github.com/prathamshukla28/trinetra) - One CLI to reverse engineer, audit, and rebuild apps and binaries with REA, Semgrep, Ghidra, and Claude.
- [underhood-skill](https://github.com/Bambeek/underhood-skill) - Claude skills to mod games and apps you own: recon, reverse engineering with REA, formats, in-game verification, and release.
- [Universal-REA-Agent-Pack](https://github.com/AyzinA/Universal-REA-Agent-Pack) - Token-efficient agent pack for REA.
- [Unvibe](https://github.com/TamTunnel/Unvibe) - Move, rebuild, or reverse engineer vibe-coded apps from a URL, with REA as the bounded investigation step.
- [zx-reaper](https://github.com/ruguevara/zx-reaper) - Agent harness for byte-exact ZX Spectrum game reverse engineering.

### Packaging

- [agent-sandbox](https://github.com/lalbers/agent-sandbox) - Runs Claude Code and REA in rootless Podman or a microVM per command, with an egress proxy and mount policy.
- [docker-reverse-engineer-anything](https://github.com/psyb0t/docker-reverse-engineer-anything) - REA in Docker with JADX, Apktool, and adb built in and Ghidra on demand, behind a token-guarded HTTP endpoint.
- [Homebrew formula](https://github.com/moonfruit/homebrew-tap/blob/main/Formula/rea-agents.rb) - Community tap for rea-agents.
- [malware-detonation-lab](https://github.com/sheloab/malware-detonation-lab) - Docker lab for static and dynamic malware analysis with a Ghidra and REA workstation and an isolated fake network.
- [re-box](https://github.com/lhns/re-box) - Ghidra, REA, and ghidra-mcp behind one authenticated MCP endpoint.
- [rea-agent-docker](https://github.com/alexmi256/rea-agent-docker) - One Docker image per analysis engine (Ghidra, Hopper, IDA) with a full toolchain, MCP-ready.
- [rea-antigravity](https://github.com/womp08310-cyber/rea-antigravity) - One-command installer for REA, Ghidra, JADX, and OpenJDK 21 in Google Antigravity.
- [rea-container](https://github.com/ebirn/rea-container) - Hardened rootless Podman container for the REA MCP server.
- [rea-flake](https://github.com/Fractal-Tess/rea-flake) - REA packaged for Nix.
- [rea-ghidra-setup](https://github.com/yyds8170-ctrl/rea-ghidra-setup) - Chinese. One-click REA and Ghidra deployment on cloud desktops and Linux servers, with Homebrew and Scoop packages.
- [rea-installer](https://github.com/scottkw/rea-installer) - One-command install and clean uninstall of REA and its dependencies on macOS, Windows, and Linux.
- [rea-installer (02-dino)](https://github.com/02-dino/rea-installer) - One command gives any agent harness REA, Ghidra, a skill, and a plain-language trigger. No MCP, no paid engines.
- [rea-pixi-env](https://github.com/SilenWang/rea-pixi-env) - Pinned pixi environment with REA MCP and Ghidra for Mach-O static analysis.
- [rea-run-lab](https://github.com/ylwl1997/rea-run-lab) - GitHub Codespaces lab for REA against a bundled self-owned Electron demo.
- [rea-safe-agents](https://github.com/dagoSte/rea-safe-agents) - Contained static analysis with Claude Code and Codex: REA, Ghidra, and JADX in restricted Docker containers.
- [rea-windows-setup](https://github.com/wilcox101-maker/rea-windows-setup) - Windows script that installs Temurin JDK 21 and Ghidra for REA.
- [rea-windows-verified](https://github.com/ExinX/rea-windows-verified) - Verified Windows deployment of REA with Ghidra, jadx, apktool, WABT, pcap, and adb.
- [ReaAgents](https://github.com/JuanDiegoRuiz22/ReaAgents) - Isolated, audited, and hash-verified REA setup for Claude Code on Windows.

### Agent Adapters

- [AirGremlin](https://github.com/the033003/AirGremlin) - AirLLM-powered local agent with swappable Hugging Face models and REA MCP integration for binary analysis.
- [cognix-rea](https://github.com/cognixws/cognix-rea) - PiCode extension exposing REA's static tools.
- [dsh-mcp-rea](https://github.com/Ersith/dsh-mcp-rea) - Chinese. Thin MCP bridge exposing 21 curated REA tools with a 6.7 KB schema instead of the full 1.8 MB one.
- [dsh-plugin-rea](https://github.com/czcdr/dsh-plugin-rea) - DeepSeek Harness plugin that also prepares Node, the REA CLI, a JDK, and Ghidra.
- [dsh-rea (BJ1919810)](https://github.com/BJ1919810/dsh-rea) - One DeepSeek Harness switch for the REA MCP server and its three workflow skills together.
- [dsh-rea (caixuf)](https://github.com/caixuf/dsh-rea) - DeepSeek Harness plugin covering native, APK, and web or Electron static tools.
- [dsh-rea (Fanqi89)](https://github.com/Fanqi89/dsh-rea) - DeepSeek Harness bridge exposing all REA tools.
- [dsh-rea (zhaofeng130)](https://github.com/zhaofeng130/dsh-rea) - DeepSeek Harness adapter registering the REA skill and doctor tools.
- [dsh-rea-agents](https://github.com/appthin/dsh-rea-agents) - Pinned-version REA for DeepSeek Harness that installs rea-agents locally and upgrades on request.
- [dsh-rea-android](https://github.com/adeahejshshsh/dsh-rea-android) - REA MCP bridge for DeepSeek Harness on Android via Termux.
- [dsh-rea-mcp](https://github.com/sheilacraig/dsh-rea-mcp) - Config-only DeepSeek Harness bundle, no plugin code.
- [dsh-remote-rea](https://github.com/ccr-wer/dsh-remote-rea) - Chinese. DeepSeek Harness plugin that connects over SSH to fetch binaries or firmware from a remote host and runs REA on them.
- [dsh-reverse-mode](https://github.com/xingxue-ux/dsh-reverse-mode) - DeepSeek Harness preset that mounts REA only in a dedicated reverse-engineering mode.
- [hermes-official-plugins](https://github.com/NousResearch/hermes-official-plugins) - Nous Research's official Hermes Agent plugins, including an REA integration.
- [nodecode-rea](https://github.com/ThomShark/nodecode-rea) - REA as a Nodecode cell with its MCP server registered.
- [opencode-rea-switch](https://github.com/Eddyxyc/opencode-rea-switch) - OpenCode plugin with a master switch for REA and a toggle between the full and compact tool sets.
- [rea (moerfei)](https://github.com/moerfei/rea) - Chinese. ZCode plugin bridging the REA MCP server and skill.
- [rea-cloud](https://github.com/andresanino/rea-cloud) - REA workbench for Claude Code cloud sessions.
- [rea-dsh-plugin](https://github.com/ya123-4/rea-dsh-plugin) - DeepSeek Harness plugin bundling the MCP server and the agent skill in one install.
- [rea-mcp (Muwei-TA)](https://github.com/Muwei-TA/rea-mcp) - FastMCP server wrapping the REA CLI with schema-driven dynamic tools.
- [rea-mcp for LM Studio](https://github.com/Nowng/rea-mcp) - Wraps the REA MCP server as an LM Studio plugin.
- [rea-mcp-bridge](https://github.com/tororex250-ship-it/rea-mcp-bridge) - Spanish. Runs the REA MCP server in GitHub Codespaces for Gemini.
- [REA-Opencode](https://github.com/idrisawad/REA-Opencode) - Packages the official REA skill for OpenCode.
- [rea-reverse-engineering](https://github.com/Ydjin1984/rea-reverse-engineering) - Russian. ZCode plugin exposing a curated set of REA tools.
- [rea-vscode](https://github.com/CAUCOLabs/rea-vscode) - VS Code extension integrating REA through MCP.

## Architecture and Internals

- [Contributing](https://github.com/morluto/rea/blob/main/CONTRIBUTING.md) - How to contribute to REA itself.
- [Docs index](https://github.com/morluto/rea/blob/main/docs/index.md) - Entry point to all reference docs.
- [Does reverse engineering need a bigger model?](https://rea.tools/blog/reverse-engineering-models/) - Official blog, October 2026. Specialized versus general models, with compiler-feedback learning.
- [Migration to 6.2](https://github.com/morluto/rea/blob/main/docs/migration-6.2.md) - Breaking changes in the 6.x line.
- [Reconstruction readiness](https://github.com/morluto/rea/blob/main/docs/reconstruction-readiness.md), [coverage](https://github.com/morluto/rea/blob/main/docs/reconstruction-coverage.md), and [obligation ledgers](https://github.com/morluto/rea/blob/main/docs/reconstruction-obligation-ledgers.md) - How REA tracks what a reconstruction still owes.
- [Reverse engineering tools](https://github.com/morluto/rea/blob/main/docs/reverse-engineering-tools.md) - Engines REA can drive and how they are detected.
- [Security policy](https://github.com/morluto/rea/blob/main/SECURITY.md) - Reporting vulnerabilities in REA.
- [Testing](https://github.com/morluto/rea/blob/main/docs/testing.md) - Test layout and how to run the suite.
- [The industrial revolution in reverse engineering](https://rea.tools/blog/touhou-reconstruction/) - Official blog, October 2026. Reconstructing TH04, TH08, and TH095 with agents and verification.
- [Tool design](https://github.com/morluto/rea/blob/main/docs/tool-design.md) - Principles behind REA's MCP tool surface.

## Articles and Tutorials

- [about_rea](https://github.com/aidevksh/about_rea) - Korean. Analysis of REA's reverse-engineering process and a survey of game mashup mods.
- [ai-reverse-engineering-with-rea](https://github.com/Anjub004/ai-reverse-engineering-with-rea) - Companion to a Medium article: a safe demo app, real REA output, and a rebuild-and-verify exercise.
- [engenharia-reversa](https://github.com/daviaieta/engenharia-reversa) - Portuguese. Point an app at Claude, understand every screen and gesture, then build your own version.
- [Hacker News discussion](https://news.ycombinator.com/item?id=50028275) - Long thread on AI decompilation, preservation, and clean-room claims.
- [How to Reverse Engineer Anything](https://howtorea.com/) - Independent companion handbook, not affiliated with the project.
- [How To Use REA To Clone Any Software In Minutes](https://www.youtube.com/watch?v=FnB9tHKBJXQ) - Eric Tech. Video tutorial.
- [muse-rea-guide](https://github.com/hugolopezferrer/muse-rea-guide) - Step-by-step guide to installing REA in Muse with copy-paste prompts and evidence-based checks.
- [rea (youdoufu-shuai)](https://github.com/youdoufu-shuai/rea) - Chinese. Getting-started pack with an install guide, an MCP quick reference, and an independent research report.
- [REA explained](https://hoangyell.com/rea-explained/) - HoangYell. Plain-language introduction.
- [REA explained for AI coding agents](https://dev.to/daviddeng/rea-explained-for-ai-coding-agents-5g6j) - DEV Community. Walkthrough with advice to pin versions.
- [REA GitHub Erfolg](https://www.all-ai.de/news/news26top/rea-github-erfolg) - German. all-ai.de coverage.
- [REA Reverse Engineer Anything GitHub: Free Quick Start](https://agentos.guide/rea-reverse-engineer-anything-github) - AgentOS guide.
- [REA survey (LightSpeedC)](https://github.com/LightSpeedC/20261020-rea-reverse-engineer-anything) - Japanese. Survey of REA and related tools such as Ghidra, IDA Pro, Binary Ninja, and Hopper.
- [REA v6.4.0 verified on Windows 11 with Claude Code and Codex CLI](https://wikidocs.net/451131) - Korean. Hands-on verification notes.
- [REA 讓 AI Agent 協助拆解軟體運作](https://www.inside.com.tw/article/42615-rea-reverse-engineer-anything-open-source-mcp-ai-agent-github) - Traditional Chinese. INSIDE coverage.
- [rea-cn](https://github.com/bbylw/rea-cn) - Chinese translation of the REA documentation and README.
- [rea-deep-dive](https://github.com/neuralsun/rea-deep-dive) - Chinese. Source mechanisms, original papers, reproducible experiments, and evidence-driven behavior reconstruction.
- [rea-deploy-guide](https://github.com/JUTZUGC/rea-deploy-guide) - Chinese. One-click REA deployment that checks your Node version and installs the CLI.
- [rea-engenharia-reversa](https://github.com/inematds/rea-engenharia-reversa) - Portuguese, English, and Spanish. REA explained with links, cases, and cautions.
- [rea-evidence-first-guide](https://github.com/TUANZIDING/rea-evidence-first-guide) - Guide to REA's evidence-first workflow.
- [rea-explained (wilsonwu-ai)](https://github.com/wilsonwu-ai/rea-explained) - REA in plain English: what it does, the evidence-first method, and where the line is.
- [rea-handbook](https://github.com/sqkl520/rea-handbook) - Chinese. Unofficial manual with a getting-started guide, pitfalls, prompt templates, and three real case analyses.
- [rea-lab](https://github.com/pablodiazjorge/rea-lab) - Verifying, measuring, and visualising the tools agents use with REA and Ghidra on Windows.
- [rea-playbook](https://github.com/jinshi666888/rea-playbook) - Hands-on playbook with a minimal Electron target, an evidence extractor, and an MCP probe.
- [rea-practice](https://github.com/jkf87/rea-practice) - Korean. Hands-on practice analysing your own Electron app and C program with REA, Ghidra, and Claude Code.
- [REA-Prompts](https://github.com/JoasASantos/REA-Prompts) - Prompts for getting the most out of REA when breaking down a program.
- [rea-research](https://github.com/ringozzt/rea-research) - Chinese. Deep technical survey of REA with sources graded as primary or secondary.
- [rea-tutorial](https://github.com/AIwithhassan/rea-tutorial) - Video walkthrough and install guide for REA, with a dependency-free Google Sheets clone as the worked example.
- [rea-tutorial (CluoPrints)](https://github.com/CluoPrints/rea-tutorial) - Hands-on test and tutorial notes for REA.
- [rea-vscode-cline](https://github.com/hugolopezferrer/rea-vscode-cline) - English and Spanish. Step-by-step guide to REA with VS Code and Cline on low-resource computers.
- [REA-zh](https://github.com/greatworks/REA-zh) - Chinese translation of the REA agent skill.
- [rea.run](https://rea.run/) - Unofficial bilingual community docs, source in [ylwl1997/rea-run](https://github.com/ylwl1997/rea-run).
- [REA: Let Your AI Agent Reverse Engineer the App Features You Wish You Had](https://dev.to/arshtechpro/rea-let-your-ai-agent-reverse-engineer-the-app-features-you-wish-you-had-3en7) - DEV Community.
- [REA: Reverse Engineer Anything With AI Agents](https://www.kunalganglani.com/blog/rea-reverse-engineer-anything-agents) - Kunal Ganglani. Overview and setup.
- [REA: reverse engineering for coding agents](https://elsolitario.org/en/2026/10/10/rea-reverse-engineering-for-coding-agents/) - El Solitario. Getting-started guide.
- [REA: Teaching AI Agents to Reverse Engineer Binaries Through MCP](https://starlog.is/articles/ai-agents/morluto-rea) - Starlog. Architecture-focused overview.
- [reatool](https://github.com/ZooHero500/reatool) - Unofficial tutorials and comparisons for installing REA with different coding agents.
- [Reverse Engineering with AI: Trace Electron and Native Apps](https://www.sitepoint.com/reverse-engineering-with-ai-rea-electron-tracing/) - SitePoint. Install, run `rea doctor`, and trace a feature from UI into native code.
- [Reverse-Engineer-Anything](https://github.com/valorisa/Reverse-Engineer-Anything) - French. Unofficial teaching guide to analyzing apps and binaries with REA.
- [What is REA (Reverse Engineer Anything)?](https://apidog.com/blog/what-is-rea-reverse-engineer-anything/) - Apidog. Covers the star surge and the FAQ note on what reaches your model provider.

## Reviews and Critical Takes

- [REA: Reverse Engineer Anything](https://www.eigent.ai/blog/rea-reverse-engineer-anything) - Eigent. Argues the tool mostly wires existing RE tools together.
- [rea: reverse engineering tools for agents](https://gittested.com/reviews/morluto-rea/) - GitTested. Tested 6.2.0 and found plain shell tools matched it on small programs. Verdict: adopt with care.
- [Reverse Engineer Anything GitHub repo](https://www.geeky-gadgets.com/reverse-engineer-anything-github-repo/) - Geeky Gadgets. Raises IP and DRM concerns.
- [Reverse Engineer Anything MCP: hands-on](https://www.mindstudio.ai/blog/reverse-engineer-anything-mcp/) - MindStudio. Rebuilt parts of macOS Preview with and without REA and compared.

## Community

- [@reatools on X](https://x.com/reatools) - Official account.
- [Contributors](https://rea.tools/contributors/) - People behind the project.
- [Discord](https://discord.gg/GkcryMnJDM) - Official server.
- [GitHub Discussions](https://github.com/morluto/rea/discussions) - Q&A, show and tell, ideas.
- [Reverse Engineering 101 with REA + Ghidra](https://github.com/morluto/rea/discussions/3791) - Community learning resource.
- [Reverse Engineering toolkit](https://github.com/morluto/rea/discussions/3845) - Community-shared toolkit.

## Translations

Official README translations in the repo: [简体中文](https://github.com/morluto/rea/blob/main/docs/readme/README_zh.md), [繁體中文](https://github.com/morluto/rea/blob/main/docs/readme/README_zh-TW.md), [日本語](https://github.com/morluto/rea/blob/main/docs/readme/README_ja.md), [한국어](https://github.com/morluto/rea/blob/main/docs/readme/README_ko.md), [Deutsch](https://github.com/morluto/rea/blob/main/docs/readme/README_de.md), [Español](https://github.com/morluto/rea/blob/main/docs/readme/README_es.md), [Français](https://github.com/morluto/rea/blob/main/docs/readme/README_fr.md), [Português (Brasil)](https://github.com/morluto/rea/blob/main/docs/readme/README_pt-BR.md), [Русский](https://github.com/morluto/rea/blob/main/docs/readme/README_ru.md), [Italiano](https://github.com/morluto/rea/blob/main/docs/readme/README_it.md), [Polski](https://github.com/morluto/rea/blob/main/docs/readme/README_pl.md), [Türkçe](https://github.com/morluto/rea/blob/main/docs/readme/README_tr.md), [Українська](https://github.com/morluto/rea/blob/main/docs/readme/README_uk.md), [Tiếng Việt](https://github.com/morluto/rea/blob/main/docs/readme/README_vi.md), [ไทย](https://github.com/morluto/rea/blob/main/docs/readme/README_th.md), [Bahasa Indonesia](https://github.com/morluto/rea/blob/main/docs/readme/README_id.md), [العربية](https://github.com/morluto/rea/blob/main/docs/readme/README_ar.md), [فارسی](https://github.com/morluto/rea/blob/main/docs/readme/README_fa.md), [Ελληνικά](https://github.com/morluto/rea/blob/main/docs/readme/README_el.md).

## Case Trackers and Other Lists

- [awesome-ai-reverse-engineering](https://github.com/zhuyansen/awesome-ai-reverse-engineering) - AI reverse-engineering tools for coding agents, each read and security-graded.
- [awesome-ai-reverse-engineering (DiscoverBox)](https://github.com/DiscoverBox/awesome-ai-reverse-engineering) - Chinese. MCP servers, skills, plugins, and agents for AI-assisted reverse engineering.
- [awesome-ai-rewrite](https://github.com/qqxhb/awesome-ai-rewrite) - Chinese. The AI clean-room rewrite wave, from the Adobe suite to Claude Code and REA.
- [awesome-rea (git-sanbu)](https://github.com/git-sanbu/awesome-rea) - English and Chinese. REA use cases and case studies with primary sources.
- [awesome-rea (kaixinbaba)](https://github.com/kaixinbaba/awesome-rea) - Open-source reimplementations and compatible alternatives with licenses and honest limits.
- [Awesome-REA (reacher-z)](https://github.com/reacher-z/Awesome-REA) - Tools, projects, case studies, and research papers across websites, games, apps, binaries, firmware, and protocols.
- [awesome-rea (StandonJoyner)](https://github.com/StandonJoyner/awesome-rea) - Finished results only: reimplemented engines, byte-matching decompilations, formats, protocols, and ports.
- [awesome-rea (yibie)](https://github.com/yibie/awesome-rea) - AI-assisted decompilation, recompilation, and native ports, each with its acceptance test. Not REA-specific.
- [awesome-REA-cases](https://github.com/songshikang0111/awesome-REA-cases) - Chinese. Tracks public REA and AI reverse-engineering cases six times a day, deduplicated and categorised.
- [awesome-REA-cases (beyondchenlin)](https://github.com/beyondchenlin/awesome-REA-cases) - REA and AI reverse-engineering cases: game preservation, hardware interoperability, and app reconstruction with sources.
- [awesome-rea-flisk-cases](https://github.com/flisk-sh/awesome-rea-flisk-cases) - Apps reverse-engineered with REA and rebuilt with the Flisk CLI.
- [awesome-rea-games](https://github.com/HaozheH3/awesome-rea-games) - Game decompilations, recompilations, demos, and ports gathered in one place.
- [awesome-reverse-engineer-anything](https://github.com/AIshihzong/awesome-reverse-engineer-anything) - AI reverse engineering and rebuilds, noting which ones really used REA.
- [awesome-reverse-engineer-anything (maluramichael)](https://github.com/maluramichael/awesome-reverse-engineer-anything) - Trending open projects that reverse engineered apps, games, consoles, protocols, and devices, with the tools they used.
- [awesome-reverse-engineered](https://github.com/alexgaoth/awesome-reverse-engineered) - Over 16,000 open-source tools built by reverse engineering closed apps, APIs, devices, protocols, and formats.
- [awesome-reverse-engineered-games](https://github.com/heaven-hm/awesome-reverse-engineered-games) - Games decompiled and rebuilt with AI models and agents.
- [awesome-reverse-engineering](https://github.com/morluto/awesome-reverse-engineering) - By REA's author. General reverse-engineering tools and learning resources.
- [awsome-REA](https://github.com/Asymmetrical-1024/awsome-REA) - Chinese. REA case collection with original posts, official evidence, and verification limits.
- [awsome-rea (jiaqiwang969)](https://github.com/jiaqiwang969/awsome-rea) - Evidence-backed REA projects, research, and compatibility tools. English and Chinese.
- [rea-case-rankings](https://github.com/miles990/rea-case-rankings) - Daily scored ranking of REA cases, apps, and write-ups.
- [rea-casebook (aliaihub)](https://github.com/aliaihub/rea-casebook) - REA case studies, reconstructions, demos, and the evidence behind each result.
- [rea-gems](https://github.com/sqwu/rea-gems) - Auto-updated gallery of REA cases, refreshed daily by GitHub Actions.

## Related Tools

Engines and runtimes REA drives or complements.

- [Frida](https://github.com/frida/frida) - Dynamic instrumentation toolkit used for runtime hooks.
- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) - Free software reverse engineering suite from the NSA. REA's default native engine.
- [GhidraMCP](https://github.com/LaurieWired/GhidraMCP) - Peer MCP server for Ghidra. REA drives Ghidra directly instead.
- [Hopper](https://www.hopperapp.com/) - macOS and Linux disassembler. REA setup can install it with approval.
- [IDA Pro](https://hex-rays.com/ida-pro) - Commercial disassembler and decompiler.
- [ida-free-mcp](https://github.com/0xshlomil/ida-free-mcp) - Native MCP bridge for IDA Free.
- [ida-mcp](https://github.com/HexRaysSA/ida-mcp) - Hex-Rays' official MCP server for IDA.
- [ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) - MCP server for IDA Pro, used by REA's IDA profile.
- [JADX](https://github.com/skylot/jadx) - Dex to Java decompiler used for Android targets.
- [kuna](https://github.com/Noelo-Lab/kuna) - Agent-first decompiler in Rust, ported from Ghidra, usable as an REA engine.
- [Model Context Protocol](https://modelcontextprotocol.io/) - The protocol REA speaks to agents.

## Related Awesome Lists

- [awesome](https://github.com/sindresorhus/awesome) - The root list.
- [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - Other MCP servers.
- [awesome-reversing](https://github.com/tylerha97/awesome-reversing) - General reverse engineering resources.

