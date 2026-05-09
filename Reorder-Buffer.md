# Reorder Buffer

The reorder buffer (ROB) lets the simulator execute and write back instructions out of order while still committing results in program order.

This is important because the architectural register file and memory should only be updated when an instruction is safe to commit.

---

## Purpose

The ROB is used to model:

- out-of-order execution
- out-of-order writeback
- in-order commit
- delayed register updates
- delayed store updates

Instructions may finish execution in any order, but only the oldest ready instruction in the ROB can commit.

---

## ROB Entry

Each ROB entry stores one in-flight instruction.

```cpp
struct ROBEntry {
    bool busy = false;
    bool ready = false;

    int tag = -1;
    std::string rawText;

    bool writesRegister = false;
    int destinationRegister = -1;
    int value = 0;

    bool writesMemory = false;
    int memoryAddress = -1;
    int memoryValue = 0;
};
````

Important fields:

```text
ready = whether the instruction has finished execution
tag = instruction / ROB tag
rawText = original instruction string
writesRegister = true if it commits to the register file
writesMemory = true if it commits to memory
```

---

## Current ROB Model

The simulator currently uses:

```cpp
std::vector<ROBEntry> rob(instructions.size());
std::queue<int> robQueue;
```

The vector stores the ROB entries.

The queue stores active entries in commit order.

```text
rob[3] stores instruction I3
robQueue stores which instructions are currently in the ROB
```

In the current implementation:

```text
tag == instruction index == ROB index
```

For example:

```text
I3 -> rob[3]
```

This is simple and easy to debug, but it does not reuse ROB slots yet.

---

## ROB Allocation

When an instruction issues, it gets a ROB entry.

```cpp
int tag = pc;

rob[tag].busy = true;
rob[tag].ready = false;
rob[tag].tag = tag;
rob[tag].rawText = newInstr.instr.rawText;

robQueue.push(tag);
```

The tag is also used by the register producer table.

For example:

```asm
ADD R1, R3, R5
```

If this is instruction `I0`, then:

```text
rob[0] stores I0
regProducer[1] = 0
```

---

## ROB Capacity

The simulator uses a logical ROB capacity:

```cpp
const int ROB_CAPACITY = 4;
```

Before issue, the simulator checks:

```cpp
if (robQueue.size() >= ROB_CAPACITY) {
    std::cout << "Issue stalled: "
              << instrToIssue.rawText
              << " | ROB full\n";
}
```

If the ROB is full, issue stalls for that cycle, acting as a structural hazard.

Older instructions can still execute, write back, and commit.

---

## Writeback to the ROB

Register-writing instructions do not write directly to the register file when they finish execution.

Instead, they queue a result for the CDB.

When the CDB broadcasts the result, it writes the value into the ROB.

Example:

```text
CDB Broadcast: I3 LD R1, 0(R0)
  ROB Write: I3 value = 99 -> R1
```

Then the ROB entry becomes ready:

```text
I3 | LD R1, 0(R0) | ready: yes | R1 = 99
```

The register file is still not updated yet.

---

## Store Instructions

Stores do not use the CDB because they do not produce a register value.

When a store finishes execution, it stores its address and value in the ROB.

Example:

```text
Execution complete: I4 SD R5, 16(R0)
  Store result ready in ROB: Mem[16] = 2
  No CDB broadcast
```

Memory is updated only when the store commits:

```text
ROB Commit: I4 SD R5, 16(R0)
  Memory Commit: Mem[16] = 2
```

---

## In-Order Commit

The ROB commits at most one instruction per cycle.

Only the front of `robQueue` can commit.

If the oldest instruction is not ready, commit stalls.

Example:

```text
ROB:
  I0 | MUL R1, R3, R5 | ready: no
  I1 | ADD R2, R3, R5 | ready: yes | R2 = 7

ROB Commit: stalled at I0 not ready
```

Even though `I1` is ready, it cannot commit before `I0`.

---

## Commit Behavior

If the head ROB entry is ready, it commits.

For register-writing instructions:

```cpp
rf.write(entry.destinationRegister, entry.value);
```

For store instructions:

```cpp
mem.store(entry.memoryAddress, entry.memoryValue);
```

After commit:

```cpp
statusTable[tag].commitCycle = cycle;
entry.busy = false;
robQueue.pop();
```

This removes the instruction from the active ROB.

---

## Register Producer Cleanup

When a register-writing instruction commits, the producer table is cleared only if the committing instruction is still the latest producer.

```cpp
if (regProducer[entry.destinationRegister] == entry.tag) {
    regProducer[entry.destinationRegister] = -1;
}
```

This prevents an older instruction from clearing a newer rename.

Example:

```asm
ADD R1, R3, R5
MUL R1, R3, R5
```

When the `ADD` commits, it should not clear `R1` if `R1` is already waiting for the younger `MUL`.

---

## Example

```asm
MUL R1, R3, R5
ADD R2, R3, R5
ADD R4, R3, R5
```

The `ADD` instructions may finish before the `MUL`.

However, they cannot commit before the `MUL` because the ROB commits in order.

Example ROB state:

```text
ROB: 3/4
  I0 | MUL R1, R3, R5 | ready: no
  I1 | ADD R2, R3, R5 | ready: yes | R2 = 7
  I2 | ADD R4, R3, R5 | ready: yes | R4 = 7
```

Commit stalls because `I0` is still not ready.

---

## Current Limitation

The current ROB uses instruction indices as tags and vector positions.

This means ROB slots are not reused yet.

A future improvement would be a true circular ROB where physical ROB slots are reused after commit.

