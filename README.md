# 16-Bit Custom RISC Processor in Verilog

I built this 16-bit RISC processor in Verilog to get hands-on practice with digital architecture, instruction decoding, ALU design, and Finite State Machines (FSMs). Everything is simulated and verified in Xilinx Vivado using custom hexadecimal machine code.

---

## What It Does

* **16-Bit Datapath:** Includes 32 General-Purpose Registers (`GPR[0]` to `GPR[31]`), separate 16-word Instruction and Data memories, and external `din`/`dout` buses.
* **32-Bit Multiplication Support:** Splits 32-bit multiplication results across `GPR[rdst]` (lower 16 bits) and a Special-Purpose Register `SGPR` (upper 16 bits).
* **Condition Flags:** Automatically updates `Zero`, `Carry`, `Sign`, and `Overflow` flags after ALU operations.
* **6-State Control FSM:** Manages the full instruction lifecycle (`idle` -> `fetch_inst` -> `dec_exec_inst` -> `delay_next_inst` -> `next_inst` -> `sense_halt`), including conditional jumps and `HALT`.

---

## Instruction Format (`IR[31:0]`)

Every instruction is 32 bits wide and decoded into the following fields:

| Bits | Field | Purpose |
| :--- | :--- | :--- |
| `[31:27]` | `oper_type` | 5-bit opcode (`00000` – `11011`) |
| `[26:22]` | `rdst` | Destination register (`GPR[0]` – `GPR[31]`) |
| `[21:17]` | `rsrc1` | First source register (`GPR[0]` – `GPR[31]`) |
| `[16]` | `imm_mode` | `1` for immediate operand (`isrc`), `0` for register (`rsrc2`) |
| `[15:11]` | `rsrc2` | Second source register (when `imm_mode = 0`) |
| `[15:0]` | `isrc` | 16-bit immediate value, memory address, or jump target |

---

## Supported Instructions (27 Opcodes)

* **Move & Arithmetic:** `MOVSGPR` (`00000`), `MOV` (`00001`), `ADD` (`00010`), `SUB` (`00011`), `MUL` (`00100`)
* **Bitwise Logic:** `ROR` (`00101`), `RAND` (`00110`), `RXOR` (`00111`), `RXNOR` (`01000`), `RNAND` (`01001`), `RNOR` (`01010`), `RNOT` (`01011`)
* **Memory & I/O:** `STOREREG` (`01101`), `STOREDIN` (`01110`), `SENDDOUT` (`01111`), `SENDREG` (`10001`)
* **Jumps & Control:** `JUMP` (`10010`), `JCARRY` (`10011`), `JNOCARRY` (`10100`), `JSIGN` (`10101`), `JNOSIGN` (`10110`), `JZERO` (`10111`), `JNOZERO` (`11000`), `JOVERFLOW` (`11001`), `JNOOVERFLOW` (`11010`), `HALT` (`11011`)

---


## Running the Simulation (Vivado)

1. Open Xilinx Vivado and create a new RTL project.
2. Add `top.v` as a Design Source, `proc_tb.v` as a Simulation Source, and `cpu1.mem` as a Memory File.
3. Run Behavioral Simulation for `1500 ns` and observe `PC`, `IR`, `GPR[4]`, `jmp_flag`, `zero`, and `stop` in the waveform viewer.

---

## What's Next

* Refactor the combinational datapath writes (`GPR`, `data_mem`, `PC`) into clocked `always @(posedge clk)` blocks so the design is fully synthesizable on an FPGA/ASIC.
* Build a self-checking SystemVerilog testbench with assertions and functional coverage.
