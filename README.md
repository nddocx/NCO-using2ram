# NCO-using2ram: SRAM-based Sine Generator, RTL-to-GDSII on SkyWater sky130

**English** | [Tiếng Việt](README.vi.md)

Physical implementation of a small numerically controlled oscillator (NCO) style sine generator. The design uses two OpenRAM SRAM macros as a sine lookup table. It was taken from netlist to GDSII with **OpenLane 2 / OpenROAD** on the **SkyWater sky130A** PDK.

The final run meets timing at **192 MHz (5.2 ns)** in all analyzed corners, with **0 setup/hold violations, 0 routing DRC, 0 antenna violations, and clean LVS**.

<!-- Add a screenshot of the final layout here, for example:
![Final layout](docs/layout.png)
-->

---

## Contents

- [Design overview](#design-overview)
- [Interface](#interface)
- [Implementation flow](#implementation-flow)
- [Key configuration](#key-configuration)
- [Results](#results)
- [Design iterations](#design-iterations)
- [Known limitations and next steps](#known-limitations-and-next-steps)
- [How to run](#how-to-run)
- [Repository structure](#repository-structure)

---

## Design overview

```mermaid
flowchart LR
    CLK[clk] --> CNT["9-bit phase counter<br/>tcout"]
    CNT -- "tcout[7:0] (read address)" --> RAM0["mem_i0<br/>ram_256x16"]
    CNT -- "tcout[7:0] (read address)" --> RAM1["mem_i1<br/>ram_256x16"]
    RAM0 -- dout1 --> MUX{"tcout[8]"}
    RAM1 -- dout1 --> MUX
    MUX --> REG["sine_out[15:0]<br/>(registered)"]
```

- A **9-bit phase counter** (`tcout`) increments by 1 every clock cycle.
- Two **OpenRAM 256×16 dual-port SRAMs** (`mem_i0`, `mem_i1`) together store a **512-sample, 16-bit sine table**.
  - Port 1 (read): addressed by `tcout[7:0]`.
  - Port 0 (write): loads the table through `addr0x`, `din0x` and `csb0x`.
- `tcout[8]` selects which RAM drives the output, so one period runs through all 256 entries of `mem_i0`, then all 256 entries of `mem_i1`.
- Output: `sine_out[15:0]`, registered.

With the fixed phase step of +1, the output frequency is `f_out = f_clk / 512`, about 375 kHz at 192 MHz.

## Interface

| Port | Dir | Width | Description |
|---|---|---|---|
| `clk` | in | 1 | System clock (target 192 MHz) |
| `rst` | in | 1 | Reset |
| `csb00`, `csb01` | in | 1 | Write-port chip select for `mem_i0` / `mem_i1` (active low) |
| `addr00`, `addr01` | in | 8 | Write address for `mem_i0` / `mem_i1` |
| `din00`, `din01` | in | 16 | Write data (sine table samples) |
| `sine_out` | out | 16 | Sine sample output |

## Implementation flow

| Item | Value |
|---|---|
| Flow | OpenLane 2 (v2.3.3), OpenROAD, Yosys, Netgen |
| PDK | SkyWater `sky130A` |
| Standard cells | `sky130_fd_sc_hd` |
| Macros | 2 × OpenRAM `ram_256x16` (GDS, LEF, Liberty TT 1.8 V 25 °C) |

Flow steps: lint → synthesis → floorplan → manual macro placement → tap/endcap insertion → PDN generation → global/detailed placement → CTS → timing repair → global/detailed routing (with antenna repair) → post-route STA → LVS → GDSII.

## Key configuration

From [`counter.json`](counter.json):

| Parameter | Value | Note |
|---|---|---|
| `CLOCK_PERIOD` | 5.2 ns | ≈ 192 MHz |
| `DIE_AREA` | 0 0 550 750 µm | Absolute sizing (`FP_SIZING: absolute`) |
| `MACRO_PLACEMENT` | `mem_i0` @ (50, 50) N, `mem_i1` @ (50, 400) N | Macros on the left edge; core center left open for standard cells |
| `PDN_MACRO_CONNECTIONS` | `mem_i.* vccd1 vssd1 vccd1 vssd1` | Connects both SRAMs to the core power grid |
| `STA_CORNERS` | `min/nom/max_ss_100C_1v60` | Slow corners for setup, plus default `nom_tt_025C_1v80` |
| `GRT_ANTENNA_ITERS` / `GRT_ANTENNA_MARGIN` | 10 / 15 | Antenna repair during global routing |
| `RUN_HEURISTIC_DIODE_INSERTION` | true | Diode insertion for antenna |

Timing constraints are in [`counter.sdc`](counter.sdc): propagated clock, I/O delay = 50% of the clock period, max transition 0.75 ns, max capacitance 0.2 pF, max fanout 10.

## Results

Final run: `runs/RUN_2025-03-04_18-59-06` (2-RAM version). Values come from `final/metrics.json`.

### Area

| Metric | Value |
|---|---|
| Die / core area | 412,500 µm² / 391,196 µm² |
| Instances | 2,060 (2,058 standard cells + 2 macros) |
| Macro area | 247,031 µm² |
| Standard-cell area | 4,422 µm² |
| Utilization (incl. macros) | 64.3 % |
| Tap / fill cells | 1,530 / 10,188 |

### Timing (post-route, 5.2 ns clock)

| Corner | Worst setup slack (ns) | Worst hold slack (ns) |
|---|---|---|
| nom_tt_025C_1v80 | +1.396 | +0.453 |
| nom_ss_100C_1v60 | +0.123 | +0.920 |
| min_ss_100C_1v60 | +0.210 | +0.914 |
| max_ss_100C_1v60 | **+0.068** | +0.924 |

Setup and hold WNS/TNS are **0** in every corner, with no violating paths.

### Clock tree

| Metric | Value |
|---|---|
| Clock sinks | 29 |
| CTS buffers inserted | 5 |
| Worst skew (setup / hold) | −0.28 ns / −0.25 ns |

### Routing and verification

| Check | Result |
|---|---|
| Routing DRC (OpenROAD detailed router) | 74 → 20 → 19 → **0** over 4 iterations |
| Wirelength / vias | 31,235 µm / 1,900 |
| Antenna | **0** violating nets, **0** violating pins |
| LVS (Netgen) | **Clean** (0 device / net differences) |
| Flow errors | 0 |

## Design iterations

The project went through 14 flow runs between Feb 26 and Mar 4, 2025:

1. **1-RAM version** (`RUN_2025-02-26_06-21-21`): one 256×16 SRAM, 560 × 370 µm die, 969 instances. Timing-clean across 9 corners (ss/tt/ff).
2. **Scaling to 2 RAMs**: the die grew to 550 × 750 µm to fit a second SRAM and a 512-sample table.
3. **PDN failure**: run `RUN_2025-03-04_15-08-23` stopped at PDN generation with `[PDN-0235] Design has unplaced macros`, because the new macros had no location.
4. **Fix**: added manual macro placement and macro power-grid connections, then re-ran.
5. **Final run** (`RUN_2025-03-04_18-59-06`): the full flow completed with clean timing, routing DRC, antenna and LVS.

## Known limitations and next steps

| Item | Status | Planned fix |
|---|---|---|
| SDC port names | `counter.sdc` constrains `addr0`, `din0`, `csb0`, but the top ports are `addr00/addr01`, `din00/din01`, `csb00/csb01`. STA warns `STA-0366 port not found`, so those inputs are not constrained. | Constrain `[all_inputs]` except `clk`, or use the correct port names, then re-run STA. |
| Signoff DRC | Magic and KLayout DRC were disabled. Only the router DRC was checked. | Enable `RUN_MAGIC_DRC` / `RUN_KLAYOUT_DRC`. |
| Electrical DRVs | 88 max-slew, 8 max-fanout and 1 max-cap violations remain. | Lower max fanout and add buffering / repair-design iterations. |
| IR drop | The IR report is not valid because `VSRC_LOC_FILES` (power source locations) was not set. | Define voltage source locations and re-run static IR analysis. |
| Setup margin | Only +0.068 ns at `max_ss_100C_1v60`. | Acceptable at 192 MHz. Explore placement and sizing for more margin. |
| Frequency control | Phase step is fixed at +1. | Add a phase accumulator with a frequency tuning word: `f_out = f_clk × FTW / 2^N`. |

## How to run

Requires [OpenLane 2](https://openlane2.readthedocs.io) and the sky130 PDK.

```bash
git clone https://github.com/nddocx/NCO-using2ram.git
cd NCO-using2ram
openlane --dockerized counter.json
```

Open the result in KLayout:

```bash
openlane --dockerized --last-run --flow OpenInKLayout counter.json
```

## Repository structure

```
.
├── counter.v              # Top-level RTL (phase counter + 2 SRAM instances)
├── counter.json           # OpenLane 2 configuration
├── counter.sdc            # Timing constraints
├── mem_file.dat           # Memory data file
├── ram_256x16/            # OpenRAM macro: GDS, LEF, Liberty, Verilog model
└── runs/                  # OpenLane run directories (final run: RUN_2025-03-04_18-59-06)
```

## Author

**Duong Nguyen**: Physical Design / IC Layout Engineer
