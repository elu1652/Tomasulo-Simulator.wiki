# Architecture

This page describes the main components and data structures used by the Tomasulo simulator.

The simulator is centered around a cycle loop. The parser creates a static instruction list, while the simulator creates dynamic instruction instances as the program runs. This distinction matters for loops: the same static instruction can be issued multiple times, but each issued instance receives a unique dynamic instruction ID.

---

## High-Level Execution Flow

```mermaid
flowchart LR
    Parser["Parser"] --> StaticProgram["Static Program<br/>vector<Instruction>"]

    StaticProgram --> Issue["Issue Stage<br/>one instruction per cycle"]

    Issue --> Active["ActiveInstruction entries<br/>in-flight instruction list"]
    Issue --> ROB["ROBEntry<br/>speculative result storage"]
    Issue --> Rename["regProducer<br/>register renaming"]
    Issue --> Status["InstructionStatus<br/>debug/timing row"]

    Active --> Execute["Functional Units<br/>INT / MUL / FP_ADD / FP_MUL / MEM"]
    Execute --> Result["ExecutionResult"]

    Result --> CDB["CDB Queue / Broadcast"]
    CDB --> Active
    CDB --> ROB

    ROB --> Commit["In-order Commit"]
    Commit --> RegFile["Register File"]
    Commit --> Memory["Memory"]

    Issue --> Predictor["BranchPredictor"]
    Predictor --> Issue

    Execute --> BranchResolve["Branch Resolution"]
    BranchResolve --> Predictor
    BranchResolve --> Flush["Flush Younger Instructions"]

    Flush --> Active
    Flush --> ROB
    Flush --> CDB
    Flush --> Rename
    Flush --> Status
```

---

## Main Data Structures

| Structure / Component | Important Fields | Purpose |
|---|---|---|
| `Instruction` | `opcode`, registers, immediate/offset, `branchTarget`, `rawText` | Static decoded instruction from the input file |
| `ActiveInstruction` | `instructionIndex`, `remainingCycles`, `executing`, `vj`, `vk`, `qj`, `qk`, prediction fields | Dynamic in-flight instruction tracked until completion |
| `InstructionStatus` | static PC, raw text, issue/execute/writeback/commit cycles, flushed flag, branch fields | Records timing/debug information for each dynamic instruction |
| `BranchPredictor` | predictor type, 1-bit table, 2-bit table, GShare table, global history | Predicts branch direction |
| `ROBEntry` | `robTag`, `instructionId`, `ready`, destination register, result value, memory address/value, write flags | Holds speculative instruction results in a reusable physical ROB slot until in-order commit |
| `ReorderBuffer` | `entries`, `head`, `tail`, `count` | Circular ROB structure that allocates, commits, and reuses physical ROB slots |
| `CDBMessage` | `producerTag`, `robTag`, destination register, value, raw instruction text | Represents one pending CDB broadcast; carries both dynamic instruction ID and physical ROB tag |
| `regProducer` | register index to physical ROB tag mapping | Tracks which physical ROB slot will produce each register |

---

## Static vs Dynamic Instructions

The parser creates static instructions once:

```text
vector<Instruction> program
```

Each static instruction has a fixed program counter. For example:

```asm
5: ADD R3, R3, R4
6: SUB R2, R2, R5
7: BNE R2, R0, inner
```

When loops execute, the same static instruction can issue multiple times. Each issued instance gets a new dynamic instruction ID:

```text
I7  = first dynamic BNE at static PC 7
I11 = second dynamic BNE at static PC 7
I14 = third dynamic BNE at static PC 7
```

This is why the instruction status table shows both:

```text
ID = dynamic instruction ID
PC = static program counter
```

---

## Issue Stage

The issue stage attempts to issue at most one instruction per cycle.

Before issuing, the simulator checks:

```text
1. Program has not finished.
2. Circular ROB has a free physical slot.
3. Correct reservation station type has capacity.
4. The instruction can allocate a ROB entry.
```

At issue, the simulator:

```text
1. Reads the static instruction at PC.
2. Creates an ActiveInstruction.
3. Allocates a physical ROB slot and creates a ROBEntry.
4. Creates an InstructionStatus row.
5. Reads operands or records producer tags.
6. Updates regProducer if the instruction writes a register.
7. Uses the BranchPredictor if the instruction is BEQ/BNE.
8. Updates the PC based on normal sequencing or branch prediction.
```

---

## Reservation Stations and Active Instructions

The simulator tracks issued instructions in:

```text
vector<ActiveInstruction> activeInstructions
```

`activeInstructions` is best understood as the in-flight issued instruction list. It contains issued instructions until they complete, even after they have logically left a reservation station and started running in a functional unit or FP pipeline.

A waiting instruction occupies a reservation station. Once it starts execution, it is tracked by the matching FU or FP pipeline state. It can still remain in `activeInstructions` until completion so the simulator can track execution, CDB writeback, branch recovery, and status.

Each issued instruction belongs to one reservation station or buffer type:

| RS Type | Instructions |
|---|---|
| `INT` | `ADD`, `ADDI`, `SUB`, `BEQ`, `BNE` |
| `MUL` | `MUL` |
| `FP_ADD` | `FADD`, `FSUB` |
| `FP_MUL` | `FMUL`, `FDIV` |
| `LOAD` | `LD` |
| `STORE` | `SD` |

Each active instruction stores either ready operand values or producer tags:

| Field | Meaning |
|---|---|
| `vj` | Ready value for source operand 1 |
| `vk` | Ready value for source operand 2 |
| `qj` | Producer tag for source operand 1 if not ready |
| `qk` | Producer tag for source operand 2 if not ready |

If `qj == -1`, then `vj` is ready.

If `qk == -1`, then `vk` is ready.

The producer tags in `qj` and `qk` are physical ROB tags such as `ROB0`, not dynamic instruction IDs.

An instruction can begin execution only when both operands are ready and a matching functional unit is available.

RS occupancy counts only waiting, not-yet-executing instructions. Executing instructions are shown in FU or pipeline state, not in the RS table. This is why the visualizer can show fewer RS entries while `activeInstructions` still contains executing instructions.

---

## Register Renaming

Register renaming is handled by the `regProducer` table.

```text
regProducer[R] = physical ROB slot that will produce register R
regProducer[R] = -1 means the architectural register file has the latest value
```

When an instruction writes to a register, the simulator records its physical ROB slot as the newest producer:
```text
R3 <- ROB2
```

When a later instruction reads `R3`, the simulator checks `regProducer[3]`.

If there is no producer, the value comes from the register file.

If there is a producer and the ROB slot already has the value, the value is forwarded from the ROB.

If there is a producer but the value is not ready, the instruction records the physical ROB tag in `qj` or `qk` and waits for the CDB broadcast.

---

## Functional Units

Functional units model execution resources.

The simulator currently has:

```text
INT functional units
MUL functional units
FP_ADD functional units
FP_MUL functional units
MEM functional units
```

The instruction/resource mapping is:

| Instructions | Reservation Station / Buffer | Functional Unit |
|---|---|---|
| `ADD`, `ADDI`, `SUB`, `BEQ`, `BNE` | INT RS | INT FU |
| `MUL` | MUL RS | MUL FU |
| `FADD`, `FSUB` | FP_ADD RS | FP_ADD FU |
| `FMUL`, `FDIV` | FP_MUL RS | FP_MUL FU |
| `LD` | Load Buffer | MEM FU |
| `SD` | Store Buffer | MEM FU |

The FP-style instructions currently use the same integer register/value model as the rest of the teaching ISA. They are not true IEEE floating-point operations yet. Their purpose is to model separate FP reservation stations, separate FP functional units, latency differences, structural hazards, and out-of-order scheduling behavior.

Default operation latencies are:

| Instructions | Latency |
|---|---:|
| `ADD`, `ADDI`, `SUB`, `BEQ`, `BNE` | 1 cycle |
| `MUL` | 3 cycles |
| `FADD`, `FSUB` | 3 cycles |
| `FMUL` | 5 cycles |
| `FDIV` | 10 cycles |
| `LD`, `SD` | 2 cycles |

Default FP resources are:

| Resource | Default configuration |
|---|---|
| `FP_ADD` | 1 pipeline, 3 stages, `FADD`/`FSUB` latency 3 |
| `FP_MUL` | 2 pipelines, 5 stages each, `FMUL` latency 5 |
| `FDIV` | Shares `FP_MUL` resources and uses a longer latency |

`FP_ADD` and `FP_MUL` are modeled as pipelined functional units. Pipeline stages are used for resource and visual tracking, and each stage stores the dynamic instruction ID for visualization. Full instruction state remains in the in-flight instruction list.

Multiple `FMUL` instructions can overlap in the `FP_MUL` pipeline. If multiple `FP_MUL` pipelines are available, multiple ready `FMUL` instructions can start in the same cycle.

The frontend Architecture Config can change FP pipeline count, pipeline depth, and latency per run.

A ready instruction can start execution only if the matching functional unit has available capacity.

Structural hazards happen when a reservation station contains ready instructions but all matching functional units are busy.

When an instruction starts execution, it records an execution start cycle. When its remaining latency reaches zero, it produces an `ExecutionResult`.

---

## Common Data Bus

Register-writing instructions do not write directly to the register file when they finish execution.

Instead, they create a `CDBMessage`:

```text
producerTag  = dynamic instruction ID for debug/status tracking
robTag       = physical ROB slot for ROB writeback and wakeup
destinationRegister
value
rawText
```

The CDB broadcasts at most one result per cycle.

A broadcast does two major things:

```text
1. Writes the value into the matching ROB entry.
2. Wakes up active instructions waiting on that producer tag.
```

For example, if an instruction is waiting with:

```text
qj = ROB2
```

and the CDB broadcasts a result for `ROB2`, then:

```text
vj = broadcast value
qj = -1
```

That instruction may become ready to execute.

---

## Reorder Buffer

The ROB allows instructions to execute out of order while committing in order.

The simulator now uses a circular ROB:

```text
entries = physical ROB slots
head    = oldest uncommitted instruction
tail    = next free allocation slot
count   = number of active ROB entries
```

Each issued instruction gets a physical ROB slot such as `ROB0`, `ROB1`, and so on up to the configured ROB capacity.

A ROB entry stores:

```text
physical ROB tag
dynamic instruction ID
ready flag
destination register
computed value
whether it writes a register
whether it writes memory
memory address/value for stores
raw instruction text
```

The ROB commits from the `head` slot.

If the head entry is ready, it commits and the slot becomes reusable.

If the head entry is not ready, commit stalls.

After commit, `head` advances circularly. After allocation, `tail` advances circularly.
---

## Commit Stage

Commit updates architectural state in program order.

For register-writing instructions:

```text
ROB value -> register file
```

For stores:

```text
ROB memory value -> memory
```

For branches:

```text
no register or memory write
branch simply commits once ready
```

The register file and memory are only updated at commit. This helps preserve precise architectural state.

---

## Branch Predictor

The branch predictor is used when issuing `BEQ` or `BNE`.

Supported modes:

| Predictor | Behavior |
|---|---|
| Always Not Taken | Always predicts fall-through |
| Always Taken | Always predicts branch target |
| 1-bit | Stores last branch outcome for each static PC |
| 2-bit | Stores a saturating counter for each static PC |
| GShare | Uses `PC XOR GHR` to select a 2-bit saturating counter |

The 1-bit and 2-bit predictors are indexed by static PC, so different branch instructions have independent predictor states. GShare combines the static PC with the global history register before selecting its counter.

GShare uses a global history register, `PC XOR GHR` indexing, and 2-bit saturating counters. It updates the selected counter before updating global history. The index uses the static branch PC, not the dynamic instruction ID.

At issue time, the simulator records:

```text
predicted direction
predicted target
predictor state before prediction
```

If the branch is predicted taken, the PC is set to the branch target.

If the branch is predicted not taken, the PC advances to `pc + 1`.

---

## Branch Resolution and Misprediction Recovery

Branches execute in the integer functional unit.

When a branch finishes execution, the simulator computes the actual direction:

```text
BEQ: taken if operands are equal
BNE: taken if operands are not equal
```

Then it compares:

```text
predicted direction vs actual direction
```

If the prediction was correct, execution continues normally.

If the prediction was wrong, the simulator:

```text
1. Redirects the PC to the correct path.
2. Flushes younger active instructions.
3. Removes younger entries from the circular ROB and repairs tail/count.
4. Removes younger CDB messages.
5. Clears register producer entries whose physical ROB slots belong to flushed instructions.
6. Marks flushed instructions in the instruction status table.
```

The branch itself is not flushed. It marks its ROB entry ready and later commits normally.

---

## Flush Example

Suppose this branch was predicted not taken:

```asm
BNE R2, R0, inner
SUB R1, R1, R5
```

If the branch is actually taken, then `SUB R1, R1, R5` is on the wrong path.

The simulator flushes the younger wrong-path instruction and redirects the PC to `inner`.

This prevents wrong-path instructions from committing architectural state.

---

## Instruction Status Table

The instruction status table records one row per dynamic instruction.

It includes:

```text
ID
static PC
raw instruction text
issue cycle
execution start cycle
execution end cycle
writeback cycle
commit cycle
flush status
```

For branch instructions, the simulator also tracks prediction information:

```text
predictor state before
predicted direction
actual direction
predictor state after
hit/miss result
```

This makes it easier to debug loops and branch prediction behavior.

---

## Cycle-Level Interaction Summary

A simplified cycle looks like this:

```text
1. Issue one instruction if possible.
2. Start or advance ready active instructions.
3. Print current debug state.
4. Commit one ready circular ROB head entry.
5. Broadcast one old CDB result.
6. Complete newly finished instructions.
7. Queue new CDB results or mark store/branch ROB entries ready.
8. Advance to the next cycle.
```

This order means a result produced at the end of one cycle cannot be broadcast until the next cycle.

The visual trace snapshot is captured around the cycle decision/debug point rather than as pure end-of-cycle cleanup. This makes displayed state match cycle events such as ROB-full issue stalls and instructions visible in the final FP pipeline stage before disappearing. Some events still describe actions that happen later in the same cycle; this is intentional for visual clarity.

---

## Setup Directives

The parser supports setup directives that initialize state before cycle 1:

```asm
.REG R10 0
.MEM 0 10
```

`.REG` initializes a register and `.MEM` initializes memory. These are setup directives, not executable instructions: they do not consume cycles, enter the ROB, occupy reservation stations, broadcast on the CDB, or appear in the instruction timing/status timeline. Static PCs are assigned only to real executable instructions.

See [[Setup Directives]] for a longer loop example.

---

## Architecture Configuration

Architecture values are now configurable per simulation run from the frontend Architecture Config tab. The frontend sends an `architectureConfig` object to the backend, the backend passes it to the C++ simulator, and the trace records the actual configuration used.

Configurable values include ROB capacity, RS and buffer capacities, FU counts, FP pipeline counts and depths, and operation latencies. Existing tests and CLI/default behavior still use defaults unless a config is supplied. CDB bandwidth is still one broadcast per cycle unless multi-CDB support is explicitly added later.

See [[Architecture Configuration]] for the full list.

---

## Performance Statistics

The simulator now reports run-level performance statistics, including cycles, committed instructions, IPC, stall counters, CDB activity, branch accuracy, instruction mix, and max occupancy. Cycle-based stall stats count at most once per cycle, while event-based stall stats count individual observed waiting events.

See [[Performance Statistics]] for details.

---

## Current Limitations / Future Work

The current design intentionally keeps some parts simple:

```text
- The ROB is now circular and physical slots are reused.
- Dynamic instruction IDs (`I#`) are separate from physical ROB tags (`ROB#`).
- Architecture parameters can be configured per run from the frontend, but not every possible microarchitectural feature is configurable yet.
- CDB bandwidth is still fixed to one broadcast per cycle unless multi-CDB support is added later.
- FP instructions still use integer values, not IEEE floating-point.
- The ISA is a small teaching ISA, not full RISC-V.
- The load-store queue is still simplified compared with a full processor memory system.
- The Flask backend is intended for local development.
- Automated tests focus mostly on architectural correctness and selected commit counts; timing validation is still limited.
```

Possible future work includes more architecture presets, a static hosted demo with sample traces, more detailed charts and per-cycle cumulative performance stats, true FP register/value support, multi-CDB support, stronger automated timing validation, and additional branch predictors such as tournament prediction.
