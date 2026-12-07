<p align="center">
  <img src=".github/banner.png" alt="StreamCraft" width="820">
</p>

# StreamCraft Releases

Public download mirror for **StreamCraft** — real-time **webcam, screen share, and voice** in
Minecraft, rendered on in-world blocks via LiveKit WebRTC. Talk to nearby players, watch shared
screens together, and stream your camera above your head.

- 🌐 **Website:** https://streamcraft.live
- 📦 **Modrinth:** https://modrinth.com/mod/streamcraft-live
- 🟠 **CurseForge:** https://www.curseforge.com/minecraft/mc-mods/streamcraft-live
- 📥 **GitHub Releases (this repo):** https://github.com/slashdaemon/StreamCraft-Releases/releases

The source repo is private; this repo mirrors the release artifacts so anyone can download builds
directly without a launcher.

## Where to get it

| Channel | Best for |
|---------|----------|
| [Modrinth](https://modrinth.com/mod/streamcraft-live) | Prism / launcher install with auto-update (Fabric + Quilt + NeoForge + Forge 1.20.1) |
| [CurseForge](https://www.curseforge.com/minecraft/mc-mods/streamcraft-live) | CurseForge App |
| [GitHub Releases](https://github.com/slashdaemon/StreamCraft-Releases/releases) | Manual install / pinning a specific build |

## Supported Minecraft versions

- **Fabric** (also loads under **Quilt**): 1.20.1, 1.20.5, 1.21.1, 1.21.2, 1.21.4, 1.21.6, 1.21.9,
  1.21.11, **26.1.x**, **26.2** (Vulkan line), and **26.3**.
- **NeoForge:** 1.20.6, 1.21.1, 1.21.2/1.21.3, 1.21.4, 1.21.6/1.21.8, 1.21.9/1.21.10, 1.21.11,
  **26.1.x**, **26.2**, and **26.3**.
- **Forge (MinecraftForge 47.x):** **1.20.1 only** — the Forge modpack LTS line. That same file also
  loads on NeoForge 1.20.1.

> **On a server, install StreamCraft on the server and on every player's game.** Single-player and
> LAN worlds work too. When you update, **update the players first, then the server**: a newer game
> can join an older server, but an older game may be refused by a newer server.

## Which file do I download?

Pick the files for your Minecraft version and loader (`-neoforge` in the name for NeoForge, `-forge`
for Forge 1.20.1, neither for Fabric), then:

| Your computer | File |
|---------------|------|
| **Windows, Mac with Apple Silicon, Linux (x86_64)** | the main file, with no OS in its name — e.g. `streamcraft-0.43.0+mc1.21.1.jar` |
| **Mac with an Intel chip** | `streamcraft-mac-x64-…` |
| **Linux on ARM64** | `streamcraft-linux-arm64-…` |

The main file is the one the Modrinth and CurseForge apps install, so on Windows, Apple Silicon Macs
and Linux x86_64 the apps pick the right file. If you put the main file on an Intel Mac or Linux on
ARM, StreamCraft tells you which file you need.

This applies to every Minecraft version from **v0.39.0** (Minecraft 1.21.1 from v0.38.1).

<details>
<summary>Older releases: one file per operating system</summary>

Before that, each file was built for one OS, and the OS is the first thing in the file name (from
v0.24.0; older releases put it at the end):

| Your OS | File starts with |
|---------|------------------|
| **Windows** | `streamcraft-pc-…` — e.g. `streamcraft-pc-0.24.0+mc1.21.1.jar` |
| **Linux (x86_64)** | `streamcraft-linux-x64-…` |
| **Linux (ARM64)** | `streamcraft-linux-arm64-…` |
| **macOS (Apple Silicon)** | `streamcraft-mac-arm64-…` |
| **macOS (Intel)** | `streamcraft-mac-x64-…` |

On those releases the Modrinth and CurseForge apps always install the **Windows** (`pc`) file, so
Mac and Linux players have to download their OS's file by hand.

</details>

## What's in a release

**70 JARs** per release (from v0.39.0):

- 22 (Minecraft version × loader) combinations: 11 Fabric (1.20.1 → 26.3), 10 NeoForge
  (1.20.6 → 26.3) and Forge 1.20.1
- × 3 files each: the main file, `mac-x64` and `linux-arm64`
- plus 4 Android files (`streamcraft-android-arm64-…` and `-x64-…` for 26.1.2 and 26.2 Fabric), for
  the TBS Android launcher

Sizes, from v0.39.0: the main file is about 61–65 MB, `mac-x64` about 25–29 MB, `linux-arm64` about
18–22 MB. (v0.38.1's 1.21.1 main file was about 88–91 MB; v0.39.0 removed Gesture Detection and
the library it ran on.)

Releases before v0.39.0 attached 5 files per combination (110 JARs plus Android; 1.21.1 had the
main file from v0.38.1).

## License & terms

StreamCraft is proprietary. The mod is free and fully usable; an optional paid hosted service
(see [streamcraft.live](https://streamcraft.live)) covers the real-time relay infrastructure. Use
is governed by the published terms:

- **Terms of Service:** https://streamcraft.live/terms
- **Privacy Policy:** https://streamcraft.live/privacy
- **Acceptable Use Policy:** https://streamcraft.live/acceptable-use
