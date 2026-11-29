# Running `pcb` on macOS with Claude Code

A practical, end-to-end guide to standing up this PCB design toolchain on an
Apple Silicon Mac (MacBook Pro, Mac Studio, etc.) and driving it with
[Claude Code](https://claude.com/claude-code). Every command below was verified
on an Apple Silicon Mac against `pcbc` 0.4.105 and KiCad 10.0.8.

> **Scope.** This covers the local setup and the AI-assisted authoring loop.
> For the language itself see [`spec.mdx`](pages/spec.mdx); for packages and
> workspaces see [`packages.mdx`](pages/packages.mdx).

---

## 1. What you're setting up

`pcb` is a command-line tool. It compiles **Zener** (a Starlark-based hardware
description language) into a schematic, then into a **KiCad** board layout. The
pieces:

| Tool | Role | Required for |
|------|------|--------------|
| `pcb` / `pcbc` | Compiler + driver | Everything |
| **KiCad 10** | Board editor + layout engine (`pcbnew`) | `pcb layout`, DRC/ERC |
| **ngspice** | SPICE engine | `pcb sim` / `pcb simulate` |
| **Claude Code** + skills | AI authoring assistant | Optional, recommended |

There is **no GUI called "pcb."** You work from the terminal (or let Claude Code
run the commands); the only window that opens is KiCad, which `pcb layout`
launches for the physical layout step.

---

## 2. Prerequisites

- An **Apple Silicon** Mac (`uname -m` → `arm64`).
- [Homebrew](https://brew.sh).
- A terminal.

Install the supporting tools:

```bash
brew install ngspice          # SPICE engine for pcb sim
brew install --cask kicad     # see §4 — KiCad 10 is required for layouts
```

---

## 3. Install `pcb`

Use the prebuilt launcher — no Rust toolchain needed. The compiler (`pcbc`) and
the standard library download automatically on first use.

```bash
curl -fsSL https://raw.githubusercontent.com/diodeinc/pcb/main/install.sh | bash
```

This installs `pcb` to `~/.local/bin` and adds that directory to your `PATH`
(via your shell rc file). Open a **new terminal**, then confirm:

```bash
pcb --version      # first run downloads the toolchain, then prints e.g. "pcbc 0.4.105"
pcb --help         # full command list
```

> **Building from source instead?** Only needed if you want to modify `pcb`
> itself. Install Rust (`curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`),
> then run `./install.sh --local` from a clone of this repo. The first build is
> heavy but works fine on Apple Silicon.

---

## 4. KiCad 10 is required for layouts

**This is the one hard requirement people trip on.** The bundled footprints use
the KiCad 10 file format (version token `20260206`). KiCad **9** compiles and
generates the project/netlist but its `pcbnew` **cannot parse the footprints**,
so `pcb layout` fails at footprint import with:

```
ERROR: Failed ImportNetlist: Failed to load footprint '...' from library '...'
```

If you hit that, upgrade:

```bash
brew upgrade --cask kicad     # or download KiCad 10 from https://kicad.org
```

`pcb` auto-discovers `/Applications/KiCad/KiCad.app` — no extra configuration.
Confirm the version:

```bash
/Applications/KiCad/KiCad.app/Contents/MacOS/kicad-cli --version   # want 10.x
```

> **Building and simulating don't need KiCad at all** — only `pcb layout`,
> `pcb dfm`, and DRC/ERC do.

---

## 5. Verify the toolchain

Create a minimal board and run it through compile → layout. `blinky.zen` embeds
its own `[workspace]` header, so it builds as a standalone workspace:

```bash
mkdir -p ~/boards/blinky && cd ~/boards/blinky
cp ~/GitHub/pcb/examples/blinky.zen .

pcb build blinky.zen            # → ✓ blinky.zen (2 components)
pcb layout --no-open blinky.zen # → ✓ layout created  (drop --no-open to open KiCad)
```

The layout lands in `layout/blinky/blinky.kicad_pcb` with both footprints
placed. If both commands succeed, the whole pipeline works.

---

## 6. Wire up Claude Code

This repo ships five agent **skills** that teach Claude Code how to work with
Zener accurately (so it reads real APIs instead of guessing). Install them at
the user level so they're available in every project:

```bash
for s in zener-language librarian spice-sim registry-search importing-kicad-projects; do
  cp -R ~/GitHub/pcb/skills/$s ~/.claude/skills/pcb-$s
done
```

| Skill | What it does |
|-------|--------------|
| `zener-language` | Read/edit Zener HDL, package APIs, dependencies |
| `registry-search` | Find reusable modules and component packages |
| `librarian` | Create/repair component & module packages |
| `spice-sim` | Add/run an ngspice testbench with `pcb sim` |
| `importing-kicad-projects` | Import existing KiCad designs into Zener |

Start (or restart) Claude Code in a board directory and it will pull in the
relevant skill automatically based on what you ask.

---

## 7. The AI-assisted workflow

In a board project, describe what you want in plain English. Claude Code uses
the skills to author Zener, resolve parts, and run the `pcb` commands. Example
opening prompt:

> *"Create a blinky-style board: a 3.3 V supply, a current-limiting resistor,
> and a red LED. Build it and generate the layout."*

A typical loop:

1. **Describe** the circuit → Claude writes/edits `.zen`.
2. `pcb build` → fix diagnostics (Claude can run `pcb fix` for fixable ones).
3. `pcb layout` → opens KiCad 10 for physical placement/routing.
4. `pcb sim` → validate behavior against an ngspice testbench.

Claude is instructed to confirm real behavior with `pcb <cmd> --help` and
`pcb list -m -json @stdlib` rather than inventing flags — trust those over any
example that looks out of date.

---

## 8. Command reference (verified)

```bash
pcb new board <NAME> <REPO_URL>   # scaffold a new board repo (git init)
pcb build <file.zen>              # compile a design
pcb layout <file.zen>             # generate + open the KiCad board (--no-open to skip)
pcb layout --check <file.zen>     # validate existing layout + run DRC
pcb sim <file.zen>                # run a SPICE testbench (alias: pcb simulate; -v for verbose)
pcb test <file.zen>               # run tests in .zen files
pcb list -m -json @stdlib         # inspect a package's local source + API
pcb bom <file.zen>                # bill of materials
pcb dfm <file.zen>                # design-for-manufacturing checks
pcb fmt                           # format .zen files
pcb fix                           # apply fixable build diagnostics
```

Run `pcb <command> --help` for the authoritative, version-correct options.

---

## 9. Replicate on a second Mac (e.g. Mac Studio)

Same three installs, no source build or extra config:

```bash
# 1. pcb
curl -fsSL https://raw.githubusercontent.com/diodeinc/pcb/main/install.sh | bash
# 2. KiCad 10 + ngspice
brew install --cask kicad && brew install ngspice
# 3. Skills (from a clone of this repo)
for s in zener-language librarian spice-sim registry-search importing-kicad-projects; do
  cp -R ~/GitHub/pcb/skills/$s ~/.claude/skills/pcb-$s
done
```

---

## 10. (Optional) Local models with Claude Code

Claude Code talks to any Anthropic-compatible endpoint via `ANTHROPIC_BASE_URL`
+ `ANTHROPIC_AUTH_TOKEN`. Local models don't speak that API natively, so you run
a translation proxy ([`claude-code-router`](https://github.com/musistudio/claude-code-router)
or [LiteLLM](https://github.com/BerriAI/litellm)) in front of Ollama / LM Studio
/ llama.cpp.

Recommended topology for a two-Mac setup: run the model on the machine with the
most unified memory (e.g. a Mac Studio) and expose it on the LAN; point Claude
Code on your laptop at it.

> **Reality check.** Claude Code and these skills are built around
> frontier-model tool-calling and long agentic loops. Locally runnable models
> are meaningfully weaker at that — expect solid results on narrow, well-scoped
> Zener edits and rough results on multi-step autonomous design.

---

## 11. Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| `Failed to load footprint '…'` during `pcb layout` | KiCad 9 installed; footprints are v10. Upgrade to KiCad 10 (§4). |
| `No workspace package contains <file>` | The `.zen` isn't inside a workspace. Either build a file with an embedded `[workspace]` header (like `blinky.zen`), or run inside a dir with a `pcb.toml`. |
| `pcb: command not found` in a new shell | Open a new terminal, or ensure `~/.local/bin` is on `PATH`. |
| `pcb sim` can't find ngspice | `brew install ngspice`. |
| A `pcb-launcher` dialog pops up | `pcb-launcher` is only the `diode://` URL handler — not a GUI. It runs automatically when you click a `diode://` link; you never launch it by hand. |

---

*Generated with [Claude Code](https://claude.com/claude-code).*
