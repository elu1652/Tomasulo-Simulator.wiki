# Setup Directives

Setup directives initialize simulator state before cycle 1.

```asm
.REG R10 0
.REG R11 4
.REG R13 3
.REG R4 0

.MEM 0 10
.MEM 4 20
```

`.REG` initializes a register before cycle 1.

`.MEM` initializes memory before cycle 1.

These are setup directives, not real instructions:

- they do not consume cycles
- they do not enter the ROB
- they do not enter reservation stations
- they do not broadcast on the CDB
- they do not appear in the instruction timing/status timeline
- they do not receive executable static PCs

Static PCs are assigned only to real executable instructions. The frontend should not show `.REG` or `.MEM` as executable PC lines.

---

## Example

```asm
.REG R10 0
.REG R11 4
.REG R13 3
.REG R4 0

.MEM 0 10
.MEM 4 20
.MEM 8 30
.MEM 12 40

loop:
LD R1, 0(R10)
LD R2, 0(R11)
FMUL R3, R1, R2
FADD R4, R4, R3
ADDI R10, R10, 4
ADDI R11, R11, 4
ADDI R13, R13, -1
BNE R13, R0, loop
```

In this example, the `.REG` and `.MEM` lines only prepare the initial register and memory state. The first executable static PC belongs to `LD R1, 0(R10)`.

