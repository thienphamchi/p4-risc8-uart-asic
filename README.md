# P4: RISC8 CPU + UART, RTL to GDSII on Sky130

An 8-bit RISC CPU with a memory-mapped UART, taken through the full open-source
flow: synthesis, SDC, LEC, STA, floorplan, placement, CTS, routing, DRC, LVS,
signoff and GDSII (Yosys, OpenSTA, LibreLane, Sky130 HD).

After reset the chip prints `OK!` on `uart_tx`, then echoes every byte it
receives on `uart_rx`.

## Results

| Stage | Tool | Result |
|---|---|---|
| RTL simulation | Icarus Verilog | TEST PASSED (ends at 9.65 µs) |
| Synthesis | Yosys | 1,239 cells (305 flip-flops), 14,139.8 µm², 0 problems |
| Pre-layout STA, 200 MHz, tt | OpenSTA | setup +1.313 ns, hold +0.115 ns |
| LEC, RTL vs netlist | Yosys `equiv` | 306 / 306 proven equal |
| Gate-level simulation (1736 clocks/bit) | Icarus Verilog | TEST PASSED |
| Gate-level simulation, routed netlist | Icarus Verilog | TEST PASSED |
| Layout and signoff | LibreLane 3.0.17 | `ALL TARGETS MET` at the typical corners |

Layout signoff (200 MHz, typical corners):

| Item | Result | Target |
|---|---|---|
| Setup worst slack | +0.852 ns | ≥ 0 |
| Hold worst slack | +0.308 ns | ≥ 0 |
| Clock skew (real) | 0.032 ns | ≤ 0.100 ns |
| Routing / Magic / KLayout DRC | 0 / 0 / 0 | 0 |
| LVS errors, antenna violations | 0 / 0 | 0 |
| Instances | 3,520 | |
| Core area, utilization | 27,705 µm², 0.864 | |
| Die | 178.46 × 189.18 µm | |
| Power | 5.3 mW | |

At the slow corner (ss, 100 °C, 1.6 V) setup misses by 2.758 ns, so the chip
would run at about 129 MHz there (5 ns + 2.758 ns = 7.76 ns). Signoff is at the typical corners, which is
LibreLane's default; the ss numbers are for information only.

## The design

Chip pins: `clk` (200 MHz), `rst_n` (active-low reset), `uart_rx`, `uart_tx`, `halted`.

| Address | Name | Access | Meaning |
|---|---|---|---|
| 0x00–0x0F | RAM | read/write | 16 bytes of data RAM |
| 0xF0 | TXDATA | write | send this byte on `uart_tx` |
| 0xF1 | STATUS | read | bit0 = TX busy, bit1 = RX byte waiting |
| 0xF2 | RXDATA | read | received byte (reading clears bit1) |

Instruction set: 16-bit instructions, 8 registers r0–r7 (r0 = 0).

| Op | Instruction | Meaning |
|---|---|---|
| 0 | NOP | do nothing |
| 1–5 | ADD / SUB / AND / OR / XOR rd, rs1, rs2 | rd = rs1 op rs2 |
| 6–7 | SHL / SHR rd, rs1 | rd = rs1 shifted by 1 |
| 8 | LDI rd, imm | rd = imm |
| 9 | ADDI rd, imm | rd = rd + imm |
| A | LD rd, [rs1] | rd = memory[rs1] |
| B | ST rd, [rs1] | memory[rs1] = rd |
| C / D | BEQZ / BNEZ rd, addr | branch if rd == 0 / != 0 |
| E | JMP addr | pc = addr |
| F | HALT | stop |

Each instruction takes 3 clocks: FETCH (read ROM), DECODE (read registers),
EXECUTE (ALU, memory, branch, write back).

UART: 115200 baud, 8N1, `CLKS_PER_BIT = 200 MHz / 115200 = 1736`. The receiver
uses a 2-flip-flop synchronizer. RTL simulation uses 16 clocks per bit to run
about 100 times faster; gate-level simulation uses the real 1736.

The program (`programs/boot_echo.asm`) prints `OK!\r\n`, computing each
character with a different ALU operation, then loops forever echoing UART
bytes through the data RAM.

## Repository layout

```
p4-risc8-uart-asic/
├── src/                  RTL (Verilog-2005)
│   ├── risc8_uart_top.v    top: CPU + ROM + RAM + UART, address decode
│   ├── risc8_core.v        CPU: FETCH / DECODE / EXECUTE state machine
│   ├── alu.v               8-bit ALU
│   ├── regfile.v           8 x 8-bit registers, r0 = 0
│   ├── prog_rom.v          program ROM (generated from programs/*.asm)
│   ├── data_ram.v          16-byte RAM (flip-flops)
│   ├── uart_tx.v           UART transmitter 8N1
│   └── uart_rx.v           UART receiver 8N1 with 2-FF synchronizer
├── tb/tb_risc8_uart.v    self-checking testbench (RTL, gate level, -DJITTER)
├── programs/boot_echo.asm  the program in the ROM
├── constraints/risc8_uart.sdc   200 MHz timing constraints
├── config.json           LibreLane configuration
├── scripts/              run_sim, run_synth, run_sta, run_lec, run_gls,
│                         jitter scripts, asm8.cpp, signoff_summary.cpp
├── p4-schematics/        .dot / .json / .svg schematics (ALU, hierarchy)
├── reference/            reports from the course's verified run
├── Makefile              one-word commands
└── runs/                 LibreLane run output (not committed)
```

## Requirements

- Windows with WSL2 (Ubuntu 24.04) and Docker Desktop (WSL integration on)
- Icarus Verilog, GTKWave, `build-essential` (in WSL)
- LibreLane 3.0.17 in a Python venv, with the Sky130 PDK (`ciel`)

```bash
python3 -m venv ~/ll-venv && source ~/ll-venv/bin/activate
pip install --upgrade librelane
librelane --dockerized --smoke-test     # first time only: downloads tools and PDK
```

## How to run

Where each command runs matters. **WSL** is a normal Ubuntu terminal. The
**tool shell** is the Docker shell opened by `librelane --dockerized`.

| Step | Command | Where |
|---|---|---|
| Build C++ helpers | `make tools` | WSL |
| RTL simulation | `bash scripts/run_sim.sh` (expect `TEST PASSED`) | WSL |
| Waveform | `gtkwave sim/tb_risc8_uart.vcd &` | WSL |
| Synthesis | `bash scripts/run_synth.sh` | tool shell |
| Pre-layout STA | `bash scripts/run_sta.sh` | tool shell |
| LEC | `bash scripts/run_lec.sh` (expect `LEC PASSED`) | tool shell |
| Gate-level simulation | `bash scripts/run_gls.sh` | tool shell |
| Layout | `librelane config.json` (15–30 min) | tool shell |
| Signoff table | `make summary` | WSL |

Open the tool shell and use absolute paths inside it:

```bash
source ~/ll-venv/bin/activate
librelane --dockerized
cd /home/<user>/p4-risc8-uart-asic
```

The GDSII ends up in `runs/<run>/final/gds/risc8_uart_top.gds`. To view it:
`librelane --last-run --flow OpenInKLayout config.json`, or open the `.gds`
in KLayout directly.

Gate-level simulation of the final routed netlist:
`bash scripts/run_gls.sh runs/<run>/final/nl/risc8_uart_top.nl.v`.

To change the program: edit `programs/boot_echo.asm`, then `make rom` (WSL).

## Jitter experiments

- `scripts/run_sim_jitter.sh` runs the RTL simulation with a jittery clock
  (`-DJITTER`, each half period gets 0–0.30 ns of random extra delay). It still
  passes, because simulation checks function, not timing.
- `scripts/run_sta_jitter.sh` sweeps setup and hold clock uncertainty in STA
  and shows how the worst slack falls.

## Troubleshooting

- `liberty file not found`: the PDK is downloaded but not enabled. Run
  `ciel enable --pdk-family sky130 <hash>` (the hash is the folder under
  `~/.ciel/ciel/sky130/versions/`), then check `~/.ciel/sky130A` exists.
- `cd ~/...` fails inside the tool shell: there `~` is `/var/empty`. Use
  `/home/<user>/...`.
- `make` is not installed in the tool shell. Run `make` targets in WSL.
- `No compatible container engine found`: start Docker Desktop and wait for
  "Engine running".
- `librelane: command not found`: the venv is not active in this terminal.
- The C++ helper `signoff_summary` built in WSL does not run inside the tool
  shell; run it in WSL.

## Notes

- The memory is built from flip-flops (no SRAM macro) to keep the layout flow simple.
- `reference/` holds the course's reference reports (2,085 instances, 0.718
  utilization). The numbers above come from this repository's own run and
  differ slightly, as expected from different tool versions.
