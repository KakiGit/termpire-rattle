<h1 align="center">✦ termpire-rattle</h1>

<p align="center"><em>A pure-Rattle, auto-playing bullet-heaven survivor demo inspired by <a href="https://github.com/KakiGit/Termpire">Termpire</a>.</em></p>

<p align="center">
  <img src="assets/termpire-rattle.gif" alt="termpire-rattle demo recording: a golden hero kites slimes and bats while orbiting blades and auto-fired bolts clear the swarm, ending on a pink DELVE CLEARED loot card." width="1000">
</p>

A single-file, dependency-free Rattle program that runs a complete 15-second Delve: a kiting hero, chasing slimes/bats/wisps, two orbiting blades, an auto-fired bolt, dropped pickups, a live 256-colour HUD, and a loot/result card at the end.

The GIF above is a real recording of the compiled Rattle binary (100 × 24 terminal cells, 1000 × 480 px, 20 fps), not a mock-up.

> **Rattle is a research preview from Anthropic.** This is an independent community demo, not affiliated with or endorsed by Anthropic. Rattle currently targets x86-64 Linux only.

## ▶ Run it

Rattle has no official binary releases yet. The demos were built, proved in Rust-dialect safety mode, and tested with the prebuilt community toolchain [rattleup](https://github.com/mikamika06/rattleup) pinned to upstream commit `3237c1496`:

```sh
# Install the prebuilt compiler/runtime (unofficial, x86-64 Linux)
curl -fsSL https://raw.githubusercontent.com/mikamika06/rattleup/main/install.sh | sh
export PATH="$HOME/.rattle/bin:$PATH"

# Run the demo (~18 seconds, 30 fps, needs a 100 × 24 terminal)
rattle-run --release .

# Check the Rattle safety verdict first, then run
rattle-run --proved --release .
```

You can also build Rattle from source with the [official instructions](https://github.com/anthropics/rattle/tree/main/rattle#building-from-source) and use its `rattle` compiler/Bazel rules. `src/main.rt` is the entire demo.

## 🎮 What happens in the Delve

The demo is **auto-playing** — no keyboard input is needed, because single-file Rattle has no termios raw-input access. The hero follows a scripted kiting path while the simulation does the rest:

- **The Delve** — 15 seconds of escalating waves. Spawn rate and enemy health ramp up; slimes, fast bats, and tanky wisps chase the hero.
- **Auto-attacking gear** — two golden blades orbit the hero and carve through anything they touch; a bolt fires at the nearest enemy every 0.42s. Hits flash, spawn particles, and sometimes drop pickups.
- **Survival** — contact with the swarm deals damage on a short cooldown. Gems add score, hearts restore health. If the hero falls the run ends in a defeat card; otherwise the Delve is cleared.
- **Loot card** — the run freezes on a paper-style result screen with kills, score, time survived, and the loot line: `Dreaming Bow (Epic) · Eternal Chime (Legendary)`.
- **Terminal rendering** — a 100 × 44 pixel world is packed into 100 × 22 half-block cells, quantized to the xterm 6×6×6 colour cube, and updated at 30 fps with alternate screen, hidden cursor, and cursor-addressed redraws. The endless ground blends between a dusk meadow and a crystal field as the camera follows the hero.

## 🧩 How it relates to Termpire

[Termpire](https://github.com/KakiGit/Termpire) is the real Rust survivor game with a 4×3 Depot, procedural gear, adjacency auras, eight endless biomes, mouse/kite controls and a GPU/CPU Termforge engine.

This repository is a **from-scratch Rattle sketch of the gameplay loop**, not a port or binding:

- No raw keyboard/mouse input, Depot UI, gear-generation detail, save file or Kitty graphics — Rattle's single-file toolchain does not ship those facilities.
- It is deliberately deterministic and compact: one file, std only, auto-playing, and verified in Rattle's Rust-dialect safety mode.
- The accompanying engine sketch is [termforge-rattle](https://github.com/KakiGit/termforge-rattle).

## 🗂 Project layout

```text
src/main.rt        the complete Rattle survivor demo
assets/termpire-rattle.gif recording captured from the compiled Rattle binary
MODULE.bazel       optional Bazel module (edit the Rattle checkout path)
BUILD.bazel        optional rattle_binary target
```

## 📜 License

Demo code: MIT. Rattle itself is Copyright 2026 Anthropic PBC and licensed under Apache-2.0.
