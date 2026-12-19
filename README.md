<h1 align="center">✦ termpire-rattle</h1>

<p align="center"><em>A pure-Rattle bullet-heaven survivor sketch inspired by <a href="https://github.com/KakiGit/Termpire">Termpire</a>, with camp/help/quit flows, held WASD/arrow movement, and click/drag steering.</em></p>

<p align="center">
  <img src="assets/termpire-rattle.gif" alt="termpire-rattle demo recording: a golden hero kites slimes and bats while orbiting blades and auto-fired bolts clear the swarm, ending on a pink DELVE CLEARED loot card." width="1000">
</p>

A pure-Rattle program that opens in Nightfall Camp, manages a 4×3 **Depot** of procedurally generated gear, starts a complete 15-second Delve on demand, and puts you in control: held WASD/arrow movement with diagonals, mouse click/drag walk-to-target, pause/flee, chasing slimes/bats/wisps, auto-attacking blades and bolts, dropped pickups, a live HUD, and a loot/result card. The scene renders at **60 fps** in **truecolor RGB** using **HD 2×2 quadrant cells** over an infinite **8-biome Voronoi-blended world** with biome decor, shadows, glows, and pixel-art sprites that scale proportionally with the terminal. Terminal I/O uses the bundled [`ratterm`](https://github.com/KakiGit/ratterm) layer (`src/ratterm.rt`): raw mode, alternate screen, mouse capture, keyboard enhancement flags, synchronized updates, a diffing `Canvas`/`Screen` renderer, keyboard/mouse/resize events, and a held-direction input helper.

The GIF above is a highlight recording of the compiled Rattle binary in a 100 × 24 terminal (camp → Depot → Delve controls → jump cut → result card), not a mock-up.

> **Rattle is a research preview from Anthropic.** This is an independent community demo, not affiliated with or endorsed by Anthropic. Rattle currently targets x86-64 Linux only.

## ▶ Run it

Rattle has no official binary releases yet. This demo was built and tested with the prebuilt community toolchain [rattleup](https://github.com/mikamika06/rattleup) pinned to upstream commit `3237c1496`:

```sh
# Install the prebuilt compiler/runtime (unofficial, x86-64 Linux)
curl -fsSL https://raw.githubusercontent.com/mikamika06/rattleup/main/install.sh | sh
export PATH="$HOME/.rattle/bin:$PATH"

# Run it (needs at least a 50 × 13 terminal; 100 × 24 shown in the GIF)
rattle-run --release .
```

> **Build note:** `ratterm` enables raw mode with `TCSETS` through Rattle's `ioctl_tcgets` wrapper, whose current proof contract only allows `TCGETS`. The interactive demo therefore uses an unproved build (`rattle-run --release .`); `--proved` rejects the raw-mode ioctl. See the [ratterm README](https://github.com/KakiGit/ratterm#build-note-raw-mode-needs-an-unproved-build).

You can also build Rattle from source with the [official instructions](https://github.com/anthropics/rattle/tree/main/rattle#building-from-source) and use its `rattle` compiler/Bazel rules.

## 🎮 Controls and operations

The game opens in **Nightfall Camp**. All operations are handled through `ratterm` events:

| Input | Operation |
| --- | --- |
| `Enter` / `B` | Camp: start a Delve run |
| `D` / `I` | Camp: open the Depot |
| `W` `A` `S` `D` / arrows | Delve: held movement (independent holds/releases on key-release terminals; repeat/chord diagonals on legacy terminals) · Depot: move cursor |
| Mouse click / drag | Delve: walk to the clicked world position; keyboard input clears the target immediately |
| `P` | Delve: pause / resume |
| `Esc` | Delve: flee to camp · Depot: leave (or put a held item back) · Result: return to camp · Help: back |
| `Enter` / `Space` | Depot: pick up / place / swap · Result: return to camp |
| `E` | Depot: wear / remove the selected item |
| `X` / `Delete` / `Backspace` | Depot: discard the selected item |
| `B` | Result: return to camp · Depot: back |
| `H` / `?` | Camp/Help: toggle the help screen |
| `Q` / `Ctrl-C` | Open quit confirmation (`Y`/`Enter` saves and quits, `N`/`Esc` returns) |

The HUD/footer always shows the current operation hints, the HP bar, enemy count, and a `PAUSED` banner while paused.

### Live window resizing

Terminal size is queried live on every frame (the same fix Termforge 0.1.1 made, where the terminal returned its cached last-presented size instead of the current size). When the dimensions change:

- `ratterm::Screen` detects the new `Canvas` size and clears/redraws at the new cell grid.
- `SIGWINCH` arrives through the `EventReader` signalfd to wake static screens immediately.
- Every screen scales **proportionally**, not just by adding empty margin:
  - Camp/Help switch from the banner + side-by-side panels to a compact single-panel layout; the banner and camp scene fit/scale to their panels, panels stretch with the window and add contextual sections when tall.
  - Depot scales the 4×3 cubby grid and detail panel to fill the window, and item icons scale to fit their cubbies.
  - Battle header/footer collapse or expand their labels and HP bar; the world uses a scaled art factor so sprites, decor, shadows and effects stay proportional to the view as the window grows, and renders into a virtual framebuffer that downsamples for small terminals.
  - Result card, confirmation dialog and text panels scale/center with fractional layout ratios.
- Resizing below 50 × 13 shows a centered "Terminal too small" screen; resizing back immediately restores the active screen with its state intact.

### Frame pacing and synchronized output

- Battle simulation runs fixed 1/60 s steps driven by a real-time accumulator, rendered at 60 fps with absolute-deadline pacing (no cumulative drift) and **synchronized update markers** (`CSI ?2026h/l`) around every frame.
- `ratterm::EventReader` rounds poll timeouts up to the next millisecond instead of truncating, removing deadline undersleep jitter.
- Rendering writes directly to a reusable output buffer (no per-frame `Command` objects or buffer allocations).
- The `Screen` diff encoder emits only changed cells with cached SGR state. Cell colours in pixel scenes are rounded to 7 bits/channel so neighbouring cells coalesce into longer style runs with no visible banding; this roughly halves frame bytes at large sizes.
- An adaptive byte budget (10 MB/s, matching Termforge's cell budget) stretches the frame interval smoothly if the terminal output rate would exceed it, avoiding input lag and tearing backlogs while keeping simulation time real.

## 🎮 What happens in the Delve

- **The Delve** — 15 seconds of escalating waves. Spawn rate and enemy health ramp up; slimes, fast bats, and tanky wisps chase the hero. The hero holds position with no input; move with held keys or click/drag to kite.
- **Auto-attacking gear** — two golden blades orbit the hero and carve through anything they touch; a bolt fires at the nearest enemy every 0.42s. Hits flash, spawn particles, and sometimes drop pickups.
- **Survival** — contact with the swarm deals damage on a short cooldown. Gems add score, hearts restore health. If the hero falls the run ends in a defeat card; otherwise the Delve is cleared.
- **Loot card** — the run freezes on a paper-style result screen with kills, score, time survived, and the loot line: `Dreaming Bow (Epic) · Eternal Chime (Legendary)`. Press `Enter`/`Esc`/`Space` to return to camp.
- **Terminal rendering** — a virtual truecolor subpixel framebuffer is packed into HD 2×2 quadrant cells (best two-color partition per cell, `▘▝▀▖▌▞▛▗▚▐▜▄▙▟█`). Terrain samples 8 Voronoi-blended biomes from a cached site grid at full subpixel resolution with biome-specific flowers, tufts, snow, reeds and crystals; sprites, shadows, glows, particles, blade trails and the camp scene are drawn in 24-bit RGB with a proportional art scale. Frames are built on `ratterm::Canvas` and presented through `ratterm::Screen`, which emits **only changed cells** with cached SGR state inside synchronized updates. Idle battle frames stay around ~4–5 KB; the camp animates stars/fireflies and the result card animates confetti/sparkles at 20 fps with tiny cell diffs. The HUD names the biome under the hero as the camera follows them.
- **Pixel-art UI** — the camp screen combines a night-sky pixel banner, an animated campfire scene with the hunter, framed panels, truecolor typography and a confirmation dialog; the Depot shows a 4×3 cubby grid with procedural item icons, rarity markers, worn hearts and a detail panel; the result card uses a paper-and-confetti pixel backdrop with a framed loot panel.
- **Gear, loot and persistence** — each Delve rolls procedural gear into the Depot; worn weapons add orbiting blades, weapon speed and bolt damage, while worn decor adds HP/defense/speed. Runs, victories, loot seed and Depot contents save with an FNV-1a checksum and `.bak` copy; a corrupt main save recovers automatically from the backup. Set `TERMPIRE_RATTLE_SAVE` to choose the save directory, otherwise `$XDG_DATA_HOME/termpire-rattle` or `$HOME/.local/share/termpire-rattle` is used.

## 🔄 Interaction comparison with Rust Termpire

[Termpire](https://github.com/KakiGit/Termpire) runs on Rust `crossterm` + the Termforge engine. The Rattle sketch mirrors its input/operations model in miniature:

| Operation | Rust Termpire / Termforge | termpire-rattle + ratterm |
| --- | --- | --- |
| Terminal session | Raw mode, alternate screen, mouse capture, hidden cursor, Kitty keyboard flags if supported, RAII cleanup | Raw mode, alternate screen, mouse capture, hidden cursor, Kitty enhancement flags push/pop, cleanup on exit (`RawMode` + execute) |
| Input transport | Dedicated `InputReader` thread, timestamped events, poll timeout | Single-threaded `EventReader` poll/get with buffered `VecDeque`, non-blocking `try_read` during frame waits |
| Held movement | `DirectionInput`: independent holds with release events; legacy repeat/chord fallback; no ghost holds/opposite replace | Same state machine ported into `ratterm::DirectionInput`, including adaptive reliable-release detection and self-tests |
| Mouse steering | Battle left click/drag maps cell coordinates through the camera to a world target; keyboard clears target | Same camera-to-world mapping and target marker; keyboard clears target |
| Menu/state operations | `Camp`, `Help`, `ConfirmQuit`, `ConfirmNew`, `Depot`, `Battle`, `Recover` | `Camp`, `Help`, `ConfirmQuit`, `Depot`, `Battle`, `Result`; Enter/B start, D/I Depot, H/? help, Q/Ctrl-C confirm, Esc flee/back, P pause, result return |
| Resize / minimum size | Live size query on each frame; minimum 50 × 13 with too-small message | Live size query + SIGWINCH event + `Canvas::resize`/`Screen` clear-redraw; proportional full/compact layouts and scaled sprites/icons/scenes; minimum 50 × 13 |
| Gear / Depot / saves | 4×3 Depot, procedural items, equip/discard/swap, hero reroll, save/load/recovery | 4×3 Depot with 8×3 procedural forms, rarity markers, stats, worn gear affecting blades/HP/speed/bolt, loot drops, FNV checksum saves + backup recovery; no hero reroll, aura adjacency or separate recovery screen |
| Run and rendering | 45-second Delve, gear-driven weapons, adaptive pacing, diff-cell encoder, GPU/Canvas/Kitty graphics | 15-second Delve, gear-driven blade count/bolt/HP/speed, 60 fps synchronized truecolor 2×2 quadrant renderer through `ratterm` `Canvas`/`Screen`, 8 biome palettes, proportional layout/sprite scaling, adaptive 10 MB/s byte budget, animated pixel-art camp/Depot/result backdrops |
| Engine extras | F3 debug metrics, adaptive frame budgeting, Termforge shared renderer | Built-in parser/encoder/input/Canvas/Screen/Kitty self-test in `ratterm`; deterministic seeds per run; real-time fixed-step loop, adaptive byte-budget pacing and `TerminalSession` RAII cleanup |

## 🧩 How it relates to Termpire

[Termpire](https://github.com/KakiGit/Termpire) is the real Rust survivor game with a 4×3 Depot, procedural gear, adjacency auras, eight endless biomes, mouse/kite controls and a GPU/CPU Termforge engine.

This repository is a **from-scratch Rattle sketch of the gameplay loop**, not a port or binding:

- Implemented: camp/help/quit-confirm/Depot/result flows, held WASD/arrow movement with diagonals, click/drag steering with world target, pause/flee, live proportional responsive layouts down to 50 × 13, 60 fps synchronized updates with fixed-step real-time pacing and adaptive byte budget, mouse capture, keyboard enhancement flags, cleanup, 4×3 Depot with procedural gear/wear/swap/discard, loot generation, checksummed saves with automatic backup recovery, diff-cell rendering through `ratterm::Screen`, and animated camp/result backdrops.
- Deliberately omitted: hero reroll, Depot adjacency aura bonuses and item-art variety beyond 8×3 forms, save-file selection UI, F3 debug metrics, Kitty native-image scene layers in the app (raw Kitty image commands exist in `ratterm`), GPU/EGL rasterization, and Termforge's threaded engine loop.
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
