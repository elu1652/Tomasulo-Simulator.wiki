# Reorder Buffer

The reorder buffer (ROB) lets the simulator execute and write back instructions out of order while still committing results in program order.

This is important because the architectural register file and memory should only be updated when an instruction is safe to commit.

The simulator now uses a **true circular ROB** with reusable physical slots.

---

## Purpose

The ROB is used to model:

- out-of-order execution
- out-of-order writeback
- in-order commit
- delayed register updates
- delayed store updates
- precise architectural state
- branch speculation recovery

Instructions may finish execution in any order, but only the oldest ready instruction in the ROB can commit.

---

## ROB Entry

Each ROB entry stores one in-flight instruction result.

```cpp
struct ROBEntry {
    bool busy = false;
    bool ready = false;

    int robTag = -1;          // physical ROB slot
    int instructionId = -1;   // dynamic instruction ID / status table index

    std::string rawText;

    bool writesRegister = false;
    int destinationRegister = -1;
    int value = 0;

    bool writesMemory = false;
    int memoryAddress = -1;
    int memoryValue = 0;
};
```

Important fields:

```text
busy = whether this physical ROB slot is currently allocated
ready = whether the instruction has finished execution/writeback
robTag = physical ROB slot, such as ROB0 or ROB1
instructionId = dynamic instruction ID, such as I12
rawText = original instruction string
writesRegister = true if it commits to the register file
writesMemory = true if it commits to memory
```

---

## Circular ROB Model

The simulator uses a circular ROB structure:

```cpp
struct ReorderBuffer {
    std::vector<ROBEntry> entries;
    int head = 0;
    int tail = 0;
    int count = 0;

    explicit ReorderBuffer(int capacity)
        : entries(capacity) {}

    bool full() const {
        return count == static_cast<int>(entries.size());
    }

    bool empty() const {
        return count == 0;
    }

    int capacity() const {
        return static_cast<int>(entries.size());
    }
};
```

The meaning of each field is:

```text
entries = physical ROB slots
head = oldest uncommitted instruction
tail = next free slot for allocation
count = number of active ROB entries
```

The ROB is circular, so `head` and `tail` wrap around when they reach the end of the vector.

Example with capacity 4:

```text
ROB slots: ROB0, ROB1, ROB2, ROB3
```

If `tail` is at `ROB3`, the next allocation wraps around to `ROB0`.

---

## Dynamic Instruction ID vs Physical ROB Tag

The simulator separates dynamic instruction identity from physical ROB storage.

```text
I#    = dynamic instruction ID
ROB#  = physical circular ROB slot
```

Dynamic instruction IDs are used for:

```text
debug output
instruction status table
branch prediction summary
flush age comparison
```

Physical ROB tags are used for:

```text
register renaming
regProducer
qj / qk dependency tracking
CDB wakeup
ROB writeback
commit storage
```

Example:

```text
I17 may occupy ROB0
I18 may occupy ROB1
I19 may occupy ROB2
```

After `I17` commits, `ROB0` can later be reused:

```text
I21 may occupy ROB0
```

This is why the simulator must not assume:

```text
dynamic instruction ID == ROB index
```

That was the old model. The current model uses physical reusable ROB slots.

---

## ROB Allocation

When an instruction issues, it allocates the physical slot at `tail`.

```cpp
int allocateROB(ReorderBuffer& rob, int instructionId, const std::string& rawText) {
    if (rob.full()) return -1;

    int tag = rob.tail;
    ROBEntry& entry = rob.entries[tag];

    entry = ROBEntry{};
    entry.busy = true;
    entry.ready = false;
    entry.robTag = tag;
    entry.instructionId = instructionId;
    entry.rawText = rawText;

    rob.tail = (rob.tail + 1) % rob.capacity();
    rob.count++;

    return tag;
}
```

For example, if dynamic instruction `I4` is allocated into physical slot `ROB0`:

```text
I4 -> ROB0
```

then the active instruction stores:

```cpp
newInstr.robTag = 0;
```

If the instruction writes a register, the register producer table also stores the physical ROB tag:

```text
R2 <- ROB0
```

---

## ROB Capacity

The simulator uses a circular ROB capacity from the active architecture configuration. The default capacity may be project-dependent, and older examples on this page use capacity 4 for readability.

Before issue, the simulator checks:

```cpp
if (circularROB.full()) {
    std::cout << "Issue stalled: "
              << instrToIssue.rawText
              << " | ROB full\n";
}
```

If the ROB is full, issue stalls for that cycle.

Older instructions can still execute, write back, and commit. Once an instruction commits, its physical slot becomes reusable.

---

## Writeback to the ROB

Register-writing instructions do not write directly to the register file when they finish execution.

Instead, they queue a result for the CDB.

A CDB message stores both:

```text
producerTag = dynamic instruction ID, used for debug/status tracking
robTag = physical ROB slot, used for ROB writeback and dependency wakeup
```

When the CDB broadcasts the result, it writes the value into the matching physical ROB slot.

Example:

```text
CDB Broadcast: I23 SUB R2, R2, R5
  Broadcast: I23
  ROB Write: ROB1 / I23 value = 3 -> R2
  Wakeup: I24 qj resolved by ROB1 / I23 with value 3
```

Then the ROB entry becomes ready:

```text
ROB1 | I23 | SUB R2, R2, R5 | ready: yes | R2 = 3
```

The register file is still not updated yet. The value only becomes architectural when the instruction commits.

---

## Store Instructions

Stores do not use the CDB because they do not produce a register value.

When a store finishes execution, it stores its address and value in its physical ROB entry.

Example:

```text
Execution complete: I4 SD R5, 16(R0)
  Store result ready in ROB: Mem[16] = 2
  No CDB broadcast
```

Memory is updated only when the store reaches the circular ROB head and commits:

```text
ROB Commit: I4 SD R5, 16(R0)
  Memory Commit: Mem[16] = 2
```

This prevents wrong-path stores from modifying memory before they are known to be safe.

---

## Branch Instructions

Branches also enter the ROB.

A branch does not write a register or memory, but it still needs to commit in program order.

When a branch resolves, its ROB entry is marked ready:

```text
Execution complete: I17 BNE R2, R0, inner
  Branch resolved: not taken
  Branch misprediction detected
  ROB entry ready
```

The branch itself is not flushed. It remains in the ROB and later commits normally from the head.

Wrong-path younger instructions are flushed.

---

## In-Order Commit

The ROB commits at most one instruction per cycle.

Only the `head` entry can commit.

If the head entry is ready, it commits.

If the head entry is not ready, commit stalls.

Example:

```text
ROB: 3/4 | head: ROB0 | tail: ROB3
  ROB0 | I10 | MUL R1, R3, R5 | ready: no
  ROB1 | I11 | ADD R2, R3, R5 | ready: yes | R2 = 7
  ROB2 | I12 | ADD R4, R3, R5 | ready: yes | R4 = 7

ROB Commit: stalled at I10 not ready
```

Even though `I11` and `I12` are ready, they cannot commit before `I10`.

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

For branches:

```text
no register or memory write
branch simply commits once ready
```

After commit, the simulator records the commit cycle using the dynamic instruction ID:

```cpp
statusTable[entry.instructionId].commitCycle = cycle;
```

Then the physical ROB slot is cleared and the head advances circularly:

```cpp
entry = ROBEntry{};

rob.head = (rob.head + 1) % rob.capacity();
rob.count--;
```

This makes the physical slot reusable for a future instruction.

---

## Register Producer Cleanup

When a register-writing instruction commits, the producer table is cleared only if the committing instruction is still the latest producer of that register.

```cpp
if (regProducer[entry.destinationRegister] == entry.robTag) {
    regProducer[entry.destinationRegister] = -1;
}
```

This prevents an older instruction from clearing a newer rename.

Example:

```asm
ADD R1, R3, R5   // I0 in ROB0
MUL R1, R3, R5   // I1 in ROB1
```

When `I0` commits, the producer table may already say:

```text
R1 <- ROB1
```

So `I0` must not clear `R1`.

Only when `I1` commits should the simulator clear the producer entry if it still says:

```text
R1 <- ROB1
```

---

## ROB Flush on Branch Misprediction

When a branch misprediction is detected, younger wrong-path instructions must be removed.

The simulator flushes:

```text
younger active instructions
younger CDB messages
younger circular ROB entries
register producers created by flushed instructions
instruction status table rows
```

The circular ROB flush checks each active ROB entry and removes entries whose dynamic instruction ID is younger than the branch:

```text
entry.instructionId > branchInstructionId
```

After flushing, the ROB repairs its `count` and `tail` so future allocation continues from the correct circular position.

The branch itself is kept and marked ready. It later commits normally.

---

## Example Circular ROB State

Example after the ROB has wrapped around:

```text
ROB: 4/4 | head: ROB1 | tail: ROB1
  ROB1 | I1 | ADDI R3, R0, 0  | ready: yes | R3 = 0
  ROB2 | I2 | ADDI R4, R0, 10 | ready: no
  ROB3 | I3 | ADDI R5, R0, 1  | ready: no
  ROB0 | I4 | ADDI R2, R0, 4  | ready: no
```

This shows that physical slot `ROB0` has wrapped around and is now being used by dynamic instruction `I4`.

---

## Example: Out-of-Order Completion, In-Order Commit

```asm
MUL R1, R3, R5
ADD R2, R3, R5
ADD R4, R3, R5
```

The `ADD` instructions may finish before the `MUL`.

However, they cannot commit before the `MUL` because the ROB commits in order.

Example ROB state:

```text
ROB: 3/4 | head: ROB0 | tail: ROB3
  ROB0 | I0 | MUL R1, R3, R5 | ready: no
  ROB1 | I1 | ADD R2, R3, R5 | ready: yes | R2 = 7
  ROB2 | I2 | ADD R4, R3, R5 | ready: yes | R4 = 7
```

Commit stalls because `I0` is still not ready.

---

## Summary

The ROB currently provides:

```text
out-of-order execution support
out-of-order writeback support
in-order commit
delayed register updates
delayed store updates
precise architectural state
branch speculation recovery
physical ROB slot reuse
```

The key design distinction is:

```text
I#    = dynamic instruction ID for debugging/status tracking
ROB#  = physical circular ROB slot for renaming, wakeup, writeback, and commit storage
```

This allows the simulator to reuse physical ROB slots safely while still keeping clear debug output and precise instruction timing.
