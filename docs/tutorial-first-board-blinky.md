# Your first board: an LED and resistor ("blinky")

A step-by-step walkthrough of designing a real (if tiny) PCB in Zener — a red
LED driven through a current-limiting resistor off a power rail — then building
it and generating a KiCad layout. By the end you'll understand the four core
ideas (**nets, components, modules, the board**) that every larger design is
built from.

> **Before you start:** have `pcb` and KiCad 10 installed. If not, see
> [Running `pcb` on macOS with Claude Code](mac-claude-code-tutorial.md). All
> commands here were verified against `pcbc` 0.4.105 and KiCad 10.
>
> This mirrors the shipped [`examples/blinky.zen`](../examples/blinky.zen).

---

## The mental model

A Zener design is just code that *describes* a circuit. Four building blocks:

| Concept | What it is | Created with |
|---------|-----------|--------------|
| **Net** | An electrical node — a wire that connects pins | `Net()`, `Power()`, `Ground()` |
| **Component / Module** | A physical part (or a reusable sub-circuit) | `Module("@stdlib/...")` then instantiate |
| **Board** | The thing that gets manufactured | `Board(...)` |

You connect parts by handing the **same net** to two different pins. That's the
whole wiring model — no drawing, no click-and-drag. "R1's pin P2 and the LED's
anode are the same net" *is* the wire between them.

What we're building:

```
VCC ──[ R1  1kΩ ]── LED_ANODE ──|>|── GND
                                 LED (D1)
```

---

## Step 1 — Create the file

Make a project directory and a `blinky.zen`:

```bash
mkdir -p ~/boards/blinky && cd ~/boards/blinky
```

Start the file with a workspace header. This block tells `pcb` the file is its
own self-contained workspace and which toolchain lane to use — it's what lets
you build a single file without a separate `pcb.toml`:

```python
# ```pcb
# [workspace]
# pcb-version = "0.4"
# ```
```

> For a *real* project you'd normally run `pcb new board <Name> <repo-url>`,
> which scaffolds a git repo and `pcb.toml` for you. The single-file header is
> the fastest way to learn.

---

## Step 2 — Import the parts

`pcb` ships a standard library (`@stdlib`) of generic passives and discretes.
Import each as a **Module**:

```python
Resistor = Module("@stdlib/generics/Resistor.zen")
Led = Module("@stdlib/generics/Led.zen")
```

`Module(...)` gives you a *type* you instantiate later — like importing a class.
You don't need to list `@stdlib` as a dependency; it's managed by the toolchain.

> **Discover, don't guess.** To see any part's real inputs, run
> `pcb list -m -json @stdlib` to find the stdlib source directory, then read the
> `.zen` file. For example, `Resistor.zen` declares `value` (required),
> `package` (default `"0603"`), and the pins `P1` / `P2`; `Led.zen` declares
> `package`, `color`, and the pins `A` (anode) / `K` (cathode).

---

## Step 3 — Declare the nets

Nets are the electrical nodes. Three kinds matter here:

```python
VCC = Power()        # a power rail
GND = Ground()       # the ground reference
LED_ANODE = Net()    # a plain internal node, between the resistor and the LED
```

`Power` and `Ground` are specialized nets that carry extra meaning (and enable
rail checks); `Net()` is the generic node for everything else. By convention,
net names are UPPERCASE.

---

## Step 4 — Place and wire the components

Instantiate each module. Every instance needs a **`name`**, its **config**
values (like `value`, `package`, `color`), and its **pins** wired to nets:

```python
Resistor(name="R1", value="1kohm", package="0402", P1=VCC, P2=LED_ANODE)
Led(name="D1", package="0402", color="red", A=LED_ANODE, K=GND)
```

Read the wiring off the pin arguments:

- `R1.P1 → VCC` and `R1.P2 → LED_ANODE`: the resistor sits between the rail and
  the mid-node.
- `D1.A → LED_ANODE` and `D1.K → GND`: the LED's anode shares that same
  `LED_ANODE` net (so it connects to R1), and its cathode goes to ground.

Because `R1.P2` and `D1.A` are handed the **same `LED_ANODE` net**, they are
electrically connected. Current flows `VCC → R1 → LED → GND`.

> **There are no separate wiring statements.** All connections happen through
> the net arguments above. Do **not** add lines like `R1.P1 → VCC` — `→` is not
> Zener syntax (it only appears in the ASCII schematic earlier, which is a
> *picture*, not code), and it causes `Parse error: invalid input →`.

Note on values: `"1kohm"` is parsed into a real `Resistance` quantity (units are
tracked), and `package="0402"` picks the physical footprint size.

> **Why a resistor at all?** An LED needs its current limited. By Ohm's law,
> `R = (V_supply − V_forward) / I_led`. For a ~2 V red LED on a 3.3 V rail at a
> few mA, a value in the ~470 Ω–1 kΩ range is typical; this example uses 1 kΩ.
> Step 9 shows how to make the board compute this for you.

---

## Step 5 — Declare the board

Finally, declare the thing that gets manufactured:

```python
Board(name="blinky", layers=4, layout_path="layout/blinky")
```

- `name` — the board name.
- `layers=4` — copper layer count (standard stackup defaults exist for 2/4/6/8/10).
- `layout_path` — where the KiCad files are written.

---

## Step 6 — Build it

Compile and validate the design:

```bash
pcb build blinky.zen
```

Expected:

```
✓ blinky.zen (2 components)
```

`pcb build` evaluates the code, resolves every part, checks the connections, and
reports diagnostics. It does **not** need KiCad. If it reports something
fixable, `pcb fix` can apply it; `pcb fmt` reformats your `.zen`.

---

## Step 7 — Generate the layout

Turn the design into a KiCad board:

```bash
pcb layout blinky.zen              # generates and opens KiCad 10
# or, headless:
pcb layout --no-open blinky.zen
```

Expected:

```
✓ blinky.zen layout created (.../layout/blinky/blinky.kicad_pcb)
```

This writes `layout/blinky/blinky.kicad_pcb` (plus the `.kicad_pro` project and
`fp-lib-table`) with R1 and D1 placed. Open it in KiCad to position parts and
route the copper — that physical work lives in KiCad and is preserved across
rebuilds.

> **Requires KiCad 10.** On KiCad 9 this step fails at footprint import
> (`Failed to load footprint …`) because the footprints use the v10 format.

---

## Step 8 — Inspect the result

```bash
pcb bom blinky.zen                 # bill of materials (add -f json for machine-readable)
pcb layout --check blinky.zen      # validate the layout and run KiCad DRC
pcb dfm blinky.zen                 # design-for-manufacturing checks
```

---

## Step 9 — Going further

A few small extensions show how real designs grow.

**Let the board size the resistor.** Expose the target current as a `config`
and compute the value instead of hard-coding it. Physical types and E-series
snapping come from the stdlib:

```python
load("@stdlib/units.zen", "Voltage", "Current")
load("@stdlib/utils.zen", "e24")   # snap to the nearest standard E24 value

supply   = config(Voltage, default="3.3V")
led_i    = config(Current, default="5mA")
led_vf   = config(Voltage, default="2.0V")   # red LED forward drop

# R = (Vsupply - Vf) / I, snapped to a standard value
r_value = e24((supply - led_vf) / led_i)

Resistor(name="R1", value=r_value, package="0402", P1=VCC, P2=LED_ANODE)
```

Now `pcb build blinky.zen --config supply=5V` recomputes the resistor for a 5 V
rail without touching the topology.

**Add a decoupling cap.** Same pattern — import the generic, wire it across the
rail:

```python
Capacitor = Module("@stdlib/generics/Capacitor.zen")
Capacitor(name="C1", value="100nF", package="0402", P1=VCC, P2=GND)
```

**Reuse as a module.** Any `.zen` with `io(...)` inputs becomes an instantiable
block you can drop into a bigger board with `Module("./Blinky.zen")` — that's
how you build hierarchy. See the `zener-language` skill and the richer
[`examples/`](../examples) packages (e.g. `LEDCircuit`, `VoltageDivider`,
`RCFilter`) for the pattern.

---

## Doing it with Claude Code

With the PCB skills installed (see the setup tutorial), you can skip the manual
authoring and describe the board in plain English:

> *"In ~/boards/blinky, create a blinky board: a 3.3 V rail, a 1 kΩ 0402
> resistor, and a red 0402 LED in series to ground. Build it and generate the
> layout."*

Claude Code pulls in the `zener-language` skill, writes the `.zen`, and runs
`pcb build` / `pcb layout` for you — reading the real stdlib APIs rather than
guessing. Then iterate: *"size the resistor from a 5 mA target current"* or
*"add a 100 nF decoupling cap."*

---

## The complete file

```python
# ```pcb
# [workspace]
# pcb-version = "0.4"
# ```

Resistor = Module("@stdlib/generics/Resistor.zen")
Led = Module("@stdlib/generics/Led.zen")

VCC = Power()
GND = Ground()
LED_ANODE = Net()

Resistor(name="R1", value="1kohm", package="0402", P1=VCC, P2=LED_ANODE)
Led(name="D1", package="0402", color="red", A=LED_ANODE, K=GND)

Board(name="blinky", layers=4, layout_path="layout/blinky")
```

```bash
pcb build blinky.zen          # ✓ blinky.zen (2 components)
pcb layout --no-open blinky.zen
```

---

## Where to go next

- **Language reference:** [`docs/pages/spec.mdx`](pages/spec.mdx)
- **Packages & workspaces:** [`docs/pages/packages.mdx`](pages/packages.mdx)
- **Worked examples:** [`examples/`](../examples)
- **Simulation:** add an ngspice testbench and run `pcb sim` (see the
  `spice-sim` skill)
- **Discover any API:** `pcb list -m -json @stdlib`, then read the `.zen` source

---

*Generated with [Claude Code](https://claude.com/claude-code).*
