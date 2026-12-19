<h1 align="center">✦ termpire-rattle</h1>

<p align="center"><em>A pure-Rattle bullet-heaven survivor sketch inspired by <a href="https://github.com/KakiGit/Termpire">Termpire</a>, with camp/help/quit flows, held WASD/arrow movement, and click/drag steering.</em></p>

<p align="center">
  <img src="assets/termpire-rattle.gif" alt="termpire-rattle demo recording: a golden hero kites slimes and bats while orbiting blades and auto-fired bolts clear the swarm, ending on a pink DELVE CLEARED loot card." width="1000">
</p>

A pure-Rattle program that opens in Nightfall Camp, starts a complete 15-second Delve on demand, and puts you in control: held WASD/arrow movement with diagonals, mouse click/drag walk-to-target, pause/flee, chasing slimes/bats/wisps, two orbiting blades, an auto-fired bolt, dropped pickups, a live HUD, and a loot/result card. The scene renders in **truecolor RGB** using **HD 2×2 quadrant cells** over an infinite **8-biome Voronoi-blended world** with biome decor, shadows, glows, and pixel-art sprites. Terminal I/O uses the bundled [`ratterm`](https://github.com/KakiGit/ratterm) layer (`src/ratterm.rt`): raw mode, alternate screen, mouse capture, keyboard enhancement flags, synchronized updates, buffered ANSI command encoding, keyboard/mouse/resize events, and a held-direction input helper.

The GIF above is a highlight recording of the compiled Rattle binary in a 100 × 24 terminal (camp → Delve controls → jump cut → result card), not a mock-up.

> **Rattle is a research preview from Anthropic.** This is an independent community demo, not affiliated with or endorsed by Anthropic. Rattle currently targets x86-64 Linux only.

## ▶ Run it

Rattle has no official binary releases yet. This demo was built and tested with the prebuilt community toolchain [rattleup](https://github.com/mikamika06/rattleup) pinned to upstream commit `3237c1496`:

```sh
# Install the prebuilt compiler/runtime (unofficial, x86-64 Linux)
curl -fsSL https://raw.githubusercontent.com/mikamika06/rattleup/main/install.sh | sh
export PATH="$HOME/.rattle/bin:$PATH"

# Run it (needs a 100 × 24 terminal)
rattle-run --release .
```

> **Build note:** `ratterm` enables raw mode with `TCSETS` through Rattle's `ioctl_tcgets` wrapper, whose current proof contract only allows `TCGETS`. The interactive demo therefore uses an unproved build (`rattle-run --release .`); `--proved` rejects the raw-mode ioctl. See the [ratterm README](https://github.com/KakiGit/ratterm#build-note-raw-mode-needs-an-unproved-build).

You can also build Rattle from source with the [official instructions](https://github.com/anthropics/rattle/tree/main/rattle#building-from-source) and use its `rattle` compiler/Bazel rules.

## 🎮 Controls and operations

The game opens in **Nightfall Camp**. All operations are handled through `ratterm` events:

| Input | Operation |
| --- | --- |
| `Enter` / `B` | Camp: start a Delve run |
| `W` `A` `S` `D` / arrows | Delve: held movement (independent holds/releases on key-release terminals; repeat/chord diagonals on legacy terminals) |
| Mouse click / drag | Delve: walk to the clicked world position; keyboard input clears the target immediately |
| `P` | Delve: pause / resume |
| `Esc` | Delve: flee to camp · Result: return to camp · Help: back |
| `Enter` / `Space` / `B` / `D` | Result: return to camp |
| `H` / `?` | Camp/Help: toggle the help screen |
| `Q` / `Ctrl-C` | Open quit confirmation (`Y`/`Enter` quits, `N`/`Esc` returns) |

The HUD/footer always shows the current operation hints, the HP bar, enemy count, and a `PAUSED` banner while paused. Resizing below 100 × 24 shows a clear "Terminal too small" screen; resizing back redraws the active screen.

## 🎮 What happens in the Delve

- **The Delve** — 15 seconds of escalating waves. Spawn rate and enemy health ramp up; slimes, fast bats, and tanky wisps chase the hero. The hero holds position with no input; move with held keys or click/drag to kite.
- **Auto-attacking gear** — two golden blades orbit the hero and carve through anything they touch; a bolt fires at the nearest enemy every 0.42s. Hits flash, spawn particles, and sometimes drop pickups.
- **Survival** — contact with the swarm deals damage on a short cooldown. Gems add score, hearts restore health. If the hero falls the run ends in a defeat card; otherwise the Delve is cleared.
- **Loot card** — the run freezes on a paper-style result screen with kills, score, time survived, and the loot line: `Dreaming Bow (Epic) · Eternal Chime (Legendary)`. Press `Enter`/`Esc`/`Space` to return to camp.
- **Terminal rendering** — a 200 × 44 truecolor subpixel framebuffer is packed into 100 × 22 HD 2×2 quadrant cells (best two-color partition per cell, `▘▝▀▖▌▞▛▗▚▐▜▄▙▟█`). Terrain samples 8 Voronoi-blended biomes at full subpixel resolution with biome-specific flowers, tufts, snow, reeds and crystals; sprites, shadows, glows, particles, blade trails and the camp scene are drawn in 24-bit RGB. Each frame is wrapped in synchronized updates through `ratterm`, with truecolor `SetColors` commands and cursor-addressed cell updates at 30 fps. The HUD names the biome under the hero as the camera follows them.
- **Pixel-art UI** — the camp screen combines a night-sky pixel banner, an animated-style campfire scene with the hunter, framed panels, truecolor typography and a confirmation dialog; the result card uses a paper-and-confetti pixel backdrop with a framed loot panel.

## 🔄 Interaction comparison with Rust Termpire

[Termpire](https://github.com/KakiGit/Termpire) runs on Rust `crossterm` + the Termforge engine. The Rattle sketch mirrors its input/operations model in miniature:

| Operation | Rust Termpire / Termforge | termpire-rattle + ratterm |
| --- | --- | --- |
| Terminal session | Raw mode, alternate screen, mouse capture, hidden cursor, Kitty keyboard flags if supported, RAII cleanup | Raw mode, alternate screen, mouse capture, hidden cursor, Kitty enhancement flags push/pop, cleanup on exit (`RawMode` + execute) |
| Input transport | Dedicated `InputReader` thread, timestamped events, poll timeout | Single-threaded `EventReader` poll/get with buffered `VecDeque`, non-blocking `try_read` during frame waits |
| Held movement | `DirectionInput`: independent holds with release events; legacy repeat/chord fallback; no ghost holds/opposite replace | Same state machine ported into `ratterm::DirectionInput`, including adaptive reliable-release detection and self-tests |
| Mouse steering | Battle left click/drag maps cell coordinates through the camera to a world target; keyboard clears target | Same camera-to-world mapping and target marker; keyboard clears target |
| Menu/state operations | `Camp`, `Help`, `ConfirmQuit`, `ConfirmNew`, `Depot`, `Battle`, `Recover` | `Camp`, `Help`, `ConfirmQuit`, `Battle`, `Result`; Enter/B start, H/? help, Q/Ctrl-C confirm, Esc flee/back, P pause, result return |
| Resize / minimum size | Live size query on each frame; minimum 50 × 13 with too-small message | Live size query + SIGWINCH event; minimum 100 × 24 with too-small message and redraw |
| Gear / Depot / saves | 4×3 Depot, procedural items, equip/discard/swap, hero reroll, save/load/recovery | Not part of this compact sketch; no Depot, gear generation, save file, or recovery screen |
| Run and rendering | 45-second Delve, gear-driven weapons, adaptive pacing, diff-cell encoder, GPU/Canvas/Kitty graphics | 15-second Delve, two blades + bolt, 30 fps truecolor 2×2 quadrant renderer through `ratterm` commands, 8 biome palettes, pixel-art sprites and pixelated camp/result backdrops |
| Engine extras | F3 debug metrics, adaptive frame budgeting, Termforge shared renderer | Built-in input-state/parser self-test in `ratterm`; deterministic seeds per run |

## 🧩 How it relates to Termpire

[Termpire](https://github.com/KakiGit/Termpire) is the real Rust survivor game with a 4×3 Depot, procedural gear, adjacency auras, eight endless biomes, mouse/kite controls and a GPU/CPU Termforge engine.

This repository is a **from-scratch Rattle sketch of the gameplay loop**, not a port or binding:

- Implemented: camp/help/quit-confirm/result flows, held WASD/arrow movement with diagonals, click/drag steering with world target, pause/flee, resize guard, mouse capture, keyboard enhancement flags, and cleanup.
- Deliberately omitted: the 4×3 Depot, procedural gear/auras, saves/recovery, hero reroll, debug overlay, Kitty native-image layers, diff-cell output encoding, adaptive frame budgeting, and Termforge's threaded engine loop (cell rendering is a full-frame 30 fps redraw).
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
