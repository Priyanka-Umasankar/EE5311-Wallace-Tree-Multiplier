# 6×6 Unsigned Wallace Tree Multiplier (SkyWater 130 nm)

EE5311 (Digital IC Design) end-semester project: a 6×6 unsigned multiplier
built as a Wallace tree, taken from schematic to DRC/LVS-clean layout, with
pre- and post-layout timing of the critical path.

See [`Report.pdf`](Report.pdf) for schematics, waveforms, layout and the
DRC/LVS screenshots.

## Design

- **Partial products:** 36 two-input NAND gates. They produce complemented
  partial products, and the inverting full adders restore the polarity from
  one stage to the next.
- **Reduction:** three Wallace stages of full adders. Half adders are full
  adders with one input tied to the constant that means 0 for that stage's
  polarity.
- **Vector merge:** a carry-bypass adder over columns 4–11, in 3-3-2 bit
  blocks. Only the middle block needs a bypass multiplexer: the first block's
  carry-in is 0, and the last block's carry-out is never used, since
  63 × 63 = 3969 fits in 12 bits.
- **Cells:** the course library's full adder, NAND2, NAND4, XOR2, inverter and
  2:1 multiplexer.

## Results

| Check | Result |
|---|---|
| Functional (all 4096 input pairs) | Correct |
| Magic DRC / KLayout DRC | Clean |
| LVS (Magic + netgen) | Circuits match uniquely (1058 devices) |

**Critical path:** A = 54, B = 35 → 39 (B3 rising). The carry generated in
column 7 ripples through the bypassed block to output Z10. Measured at
50% of VDD (0.9 V), tt corner, 1.8 V, inverter loads on all outputs:

| Delay to Z10 | Pre-layout | Post-layout (RC extracted) |
|---|---:|---:|
| t<sub>HL</sub> (B3 rises → Z10 falls) | 2.415 ns | 4.095 ns |
| t<sub>LH</sub> (B3 falls → Z10 rises) | 1.439 ns | 2.335 ns |
| Average t<sub>pd</sub> | 1.927 ns | 3.215 ns |

## Files

| File | Contents |
|---|---|
| `stage_4.sch`, `stage_4.sym` | Full multiplier schematic and its symbol |
| `sch_sym_files/`, `mux2_files/` | Library cell schematics and symbols |
| `tb_2x3`, `tb_63x50`, `tb_7x9`, `tb_42x21` (`.sch`) | Functional testbenches |
| `tb_critical_col7.sch` | Critical-path delay testbench (post-layout) |
| `stage_4.gds` | Layout |
| `comp.out`, `magic_drc.out`, `sky130_drc.txt`, `*.lvsdb` | LVS and DRC reports |
| `stage_4_extracted.spice` | RC-extracted netlist used for post-layout timing |
| `*.spice` | Netlists generated from the schematics |

**Tools:** xschem, ngspice, KLayout, Magic and netgen, with the SkyWater
SKY130 PDK.

## Opening the schematics on another machine

The schematics refer to their symbols by absolute paths from the course's
Docker setup, for example:

```text
/home/student/ee5311/Project/sch_sym_files/sch_sym_files/fa.sym
```

Everything after `/home/student/ee5311/Project/` is in this repository, so
replace that prefix with the folder you cloned into. On Linux, run this from
the repository root:

```bash
sed -i "s#/home/student/ee5311/Project/#$(pwd)/#g" *.sch
```

xschem also needs the SKY130 PDK installed, for the transistor symbols and
`corner.sym`. The GDS layout and `Report.pdf` open without any changes.
