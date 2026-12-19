<h1 align="center">✦ termpire-rattle</h1>

<p align="center"><em>A pure-Rattle, auto-playing bullet-heaven survivor demo inspired by <a href="https://github.com/KakiGit/Termpire">Termpire</a>.</em></p>

<p align="center">
  <img src="assets/termpire-rattle.gif" alt="termpire-rattle demo recording: a golden hero kites slimes and bats while orbiting blades and auto-fired bolts clear the swarm, ending on a pink DELVE CLEARED loot card." width="1000">
</p>

A pure-Rattle program that runs a complete 15-second Delve: a kiting hero, chasing slimes/bats/wisps, two orbiting blades, an auto-fired bolt, dropped pickups, a live 256-colour HUD, and a loot/result card at the end. Terminal I/O uses the bundled [`ratterm`](https://github.com/KakiGit/ratterm) layer (`src/ratterm.rt`): raw mode, alternate screen, synchronized updates, buffered ANSI command encoding, and keyboard controls.

The GIF above is a real recording of the compiled Rattle binary (100 × 24 terminal cells, 1000 × 480 px, 20 fps), not a mock-up.

> **Rattle is a research preview from Anthropic.** This is an independent community demo, not affiliated with or endorsed by Anthropic. Rattle currently targets x86-64 Linux only.

## ▶ Run it

Rattle has no official binary releases yet. This demo was built and tested with the prebuilt community toolchain [rattleup](https://github.com/mikamika06/rattleup) pinned to upstream commit `3237c1496`:

```sh
# Install the prebuilt compiler/runtime (unofficial, x86-64 Linux)
curl -fsSL https://raw.githubusercontent.com/mikamika06/rattleup/main/install.sh | sh
export PATH="$HOME/.rattle/bin:$PATH"

# Run the demo (~18 seconds, 30 fps, needs a 100 × 24 terminal)
rattle-run --release .

# Keys while running: p / Space pause, q / Esc / Ctrl-C quit
```

> **Build note:** `ratterm` enables raw mode with `TCSETS` through Rattle's `ioctl_tcgets` wrapper, whose current proof contract only allows `TCGETS`. The interactive demo therefore uses an unproved build (`rattle-run --release .`); `--proved` rejects the raw-mode ioctl. See the [ratterm README](https://github.com/KakiGit/ratterm#build-note-raw-mode-needs-an-unproved-build).

You can also build Rattle from source with the [official instructions](https://github.com/anthropics/rattle/tree/main/rattle#building-from-source) and use its `rattle` compiler/Bazel rules.

## 🎮 What happens in the Delve

The demo is **auto-playing** — the hero follows a scripted kiting path while the simulation does the rest. Keyboard input only pauses or quits:

- **The Delve** — 15 seconds of escalating waves. Spawn rate and enemy health ramp up; slimes, fast bats, and tanky wisps chase the hero.
- **Auto-attacking gear** — two golden blades orbit the hero and carve through anything they touch; a bolt fires at the nearest enemy every 0.42s. Hits flash, spawn particles, and sometimes drop pickups.
- **Survival** — contact with the swarm deals damage on a short cooldown. Gems add score, hearts restore health. If the hero falls the run ends in a defeat card; otherwise the Delve is cleared.
- **Loot card** — the run freezes on a paper-style result screen with kills, score, time survived, and the loot line: `Dreaming Bow (Epic) · Eternal Chime (Legendary)`.
- **Terminal rendering** — a 100 × 44 pixel world is packed into 100 × 22 half-block cells, quantized to the xterm 6×6×6 colour cube, and updated at 30 fps through `ratterm` with alternate screen, hidden cursor, synchronized updates, combined foreground/background colour commands, and cursor-addressed redraws. The endless ground blends between a dusk meadow and a crystal field as the camera follows the hero.

## 🧩 How it relates to Termpire

[Termpire](https://github.com/KakiGit/Termpire) is the real Rust survivor game with a 4×3 Depot, procedural gear, adjacency auras, eight endless biomes, mouse/kite controls and a GPU/CPU Termforge engine.

This repository is a **from-scratch Rattle sketch of the gameplay loop**, not a port or binding:

- No mouse-driven controls, Depot UI, gear-generation detail, save file or Kitty graphics; keyboard input is limited to pause/quit.
- It is deliberately deterministic and compact: a small std-only game plus the bundled single-file `ratterm` terminal layer. The pre-ratterm version was verified in Rattle's Rust-dialect safety mode; the interactive build trades that proof for raw-mode input (see the build note above).
- The accompanying engine sketch is [termforge-rattle](https://github.com/KakiGit/termforge-rattle).

## 🗂 Project layout

```text
src/main.rt        the complete Rattle survivor demo (game + ratterm event loop)
src/ratterm.rt     bundled single-file terminal layer copied from KakiGit/ratterm
assets/termpire-rattle.gif recording captured from the compiled Rattle binary
MODULE.bazel       optional Bazel module (edit the Rattle checkout path)
BUILD.bazel        optional rattle_binary target
```

## 📜 License

Demo code and bundled `ratterm`: MIT. Rattle itself is Copyright 2026 Anthropic PBC and licensed under Apache-2.0.
