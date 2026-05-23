# Register Renaming

Register renaming is used to track which in-flight instruction will produce the next value for each architectural register.

Instead of forcing dependent instructions to read directly from the architectural register file, the simulator uses producer tags. These tags allow instructions to wait for the correct future value, even when multiple instructions write to the same register.

In the current simulator, producer tags are **physical ROB tags** such as `ROB0`, `ROB1`, `ROB2`, and so on up to the configured ROB capacity.

---

## Register Producer Table

The simulator uses a register producer table:

```cpp
std::vector<int> regProducer(32, -1);
````

Each entry stores the physical ROB tag of the most recent in-flight instruction that will produce that register.

For example:

```text
regProducer[5] = 2
```

means:

```text
Register R5 is waiting for physical slot ROB2 to produce its next value.
```

If a register has no pending producer, the table stores `-1`.

```text
regProducer[R5] = -1
```

means:

```text
R5 can be read directly from the architectural register file.
```

---

## Tags

The simulator separates dynamic instruction IDs from physical ROB tags.

```text
I#    = dynamic instruction ID used for debug output and instruction status tracking
ROB#  = physical circular ROB slot used for register renaming and dependency tracking
```

For example:

```text
I12 may occupy ROB3
I13 may occupy ROB0
```

after the circular ROB wraps around.

The same physical ROB slot can later be reused by a newer dynamic instruction after the old entry commits.

So if:

```text
regProducer[1] = 3
```

then the simulator knows that the newest value for `R1` will come from:

```cpp
robEntries[3]   // ROB3
```

This is different from saying the value comes from dynamic instruction `I3`.

Dynamic instruction IDs are useful for debugging and the instruction status table. Physical ROB tags are used for actual dependency tracking.

---

## Reservation Station Operand Fields

Each active instruction stores either operand values or producer tags.

```cpp
int vj;
int vk;

int qj;
int qk;
```

The meaning is:

```text
vj / vk = actual operand values
qj / qk = physical ROB producer tags if the values are not ready yet
```

The convention is:

```text
qj == -1 means vj is valid
qj != -1 means wait for physical ROB slot qj

qk == -1 means vk is valid
qk != -1 means wait for physical ROB slot qk
```

Example:

```text
I5: ADD R5, R5, R1 | vj: - | vk: 99 | qj: ROB0 | qk: -
```

This means:

```text
The first source operand is waiting for ROB0.
The second source operand is already ready with value 99.
```

---

## Issue-Time Operand Read

When an instruction is issued, source operands are checked before the destination register is renamed.

This ordering is important.

For each source register:

1. If the register has no producer, read from the register file.
2. If the register has a producer and that producer's ROB slot is already ready, read from the ROB.
3. Otherwise, store the physical ROB tag in `qj` or `qk` and wait for a CDB broadcast.

Only after reading the source dependencies does the simulator update the destination register's producer.

This avoids false self-dependencies in instructions such as:

```asm
ADD R1, R1, R2
```

For this instruction, the old value of `R1` should be read as a source before `R1` is renamed as the destination.

---

## Source Operand Logic

For the first source register:

```cpp
if (newInstr.instr.rs1 != -1) {
    int producerTag = regProducer[newInstr.instr.rs1];

    if (producerTag == -1) {
        newInstr.vj = rf.read(newInstr.instr.rs1);
        newInstr.qj = -1;
    }
    else if (robEntries[producerTag].ready && robEntries[producerTag].writesRegister) {
        newInstr.vj = robEntries[producerTag].value;
        newInstr.qj = -1;
    }
    else {
        newInstr.qj = producerTag;
    }
}
```

For the second source register:

```cpp
if (newInstr.instr.rs2 != -1) {
    int producerTag = regProducer[newInstr.instr.rs2];

    if (producerTag == -1) {
        newInstr.vk = rf.read(newInstr.instr.rs2);
        newInstr.qk = -1;
    }
    else if (robEntries[producerTag].ready && robEntries[producerTag].writesRegister) {
        newInstr.vk = robEntries[producerTag].value;
        newInstr.qk = -1;
    }
    else {
        newInstr.qk = producerTag;
    }
}
```

Here, `producerTag` is a physical ROB slot index.

For example:

```text
producerTag = 2
```

means:

```text
Wait for ROB2.
```

---

## Why Check the ROB During Issue?

An instruction may be issued after its producer has already broadcast on the CDB, but before that producer has committed.

In that case, the value is no longer on the CDB, but it is already stored in the ROB.

Example:

```asm
LD  R1, 0(R0)
ADD R5, R5, R1
```

If the load has already broadcast, then `R1` may still have a producer tag:

```text
regProducer[R1] = ROB3
```

but the ROB entry is already ready:

```text
ROB3 | I12 | LD R1, 0(R0) | ready: yes | R1 = 99
```

Without checking the ROB, the `ADD` would wait for `ROB3` to broadcast again. That would cause a deadlock, because each result only broadcasts once.

The fix is:

```cpp
else if (robEntries[producerTag].ready && robEntries[producerTag].writesRegister) {
    newInstr.vk = robEntries[producerTag].value;
    newInstr.qk = -1;
}
```

This means:

```text
The producer exists, but it already finished.
Use the value from the ROB immediately instead of waiting for the CDB.
```

---

## Destination Register Renaming

After source operands are read, the destination register is renamed.

```cpp
if (writesRegister(newInstr.instr)) {
    regProducer[newInstr.instr.rd] = newInstr.robTag;
}
```

Example:

```asm
ADD R1, R3, R5
```

If this dynamic instruction is placed in physical slot `ROB0`, then issue sets:

```text
R1 <- ROB0
```

Any future instruction that reads `R1` will now depend on `ROB0`.

---

## Handling Multiple Writes to the Same Register

Register renaming allows multiple instructions to write to the same register without conflict.

Example:

```asm
ADD R1, R3, R5
MUL R1, R3, R5
ADD R2, R1, R3
```

The first instruction writes `R1`, but the second instruction writes a newer value to `R1`.

The third instruction should use the newer `R1` from the `MUL`, not the older `R1` from the `ADD`.

The producer table handles this:

```text
After I0 issues in ROB0:
R1 <- ROB0

After I1 issues in ROB1:
R1 <- ROB1

When I2 issues:
R1 depends on ROB1
```

So `I2` waits for the physical ROB slot containing `I1`, not the older slot containing `I0`.

Expected final result with:

```text
R3 = 5
R5 = 2
```

is:

```text
I0: ADD R1, R3, R5 -> R1 = 7
I1: MUL R1, R3, R5 -> R1 = 10
I2: ADD R2, R1, R3 -> R2 = 15
```

Final architectural state:

```text
R1 = 10
R2 = 15
```

---

## Clearing Register Producers at Commit

When an instruction commits, the simulator may clear the producer table entry for its destination register.

However, it must only clear the entry if the committing instruction is still the latest producer of that register.

```cpp
if (regProducer[entry.destinationRegister] == entry.robTag) {
    regProducer[entry.destinationRegister] = -1;
}
```

This check is necessary because a younger instruction may have already renamed the same destination register.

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

Only when `I1` commits should the simulator clear:

```text
R1 <- ROB1
```

This preserves the newest producer mapping.

---

## Relationship to the CDB

The CDB is responsible for waking instructions that are already waiting in reservation stations.

A CDB message carries both identifiers:

```text
producerTag = dynamic instruction ID, used for debug/status tracking
robTag      = physical ROB tag, used for ROB writeback and dependency wakeup
```

When a result broadcasts, the simulator checks all active instructions:

```cpp
if (other.qj == cdb.robTag) {
    other.qj = -1;
    other.vj = cdb.value;
}

if (other.qk == cdb.robTag) {
    other.qk = -1;
    other.vk = cdb.value;
}
```

This means instructions already waiting for that physical ROB tag can capture the result.

Example:

```text
I24: BNE R2, R0, inner | qj: ROB1
```

If the CDB broadcasts:

```text
ROB Write: ROB1 / I23 value = 3 -> R2
```

then `I24` wakes up:

```text
Wakeup: I24 qj resolved by ROB1 / I23 with value 3
```

However, the CDB only broadcasts a result once. If a younger instruction is issued after the broadcast already happened, it cannot rely on the CDB. That is why issue-time ROB lookup is needed.

---

## Relationship to the Circular ROB

The ROB is a circular buffer with reusable physical slots.

A dynamic instruction receives a physical ROB slot at issue:

```text
I17 -> ROB0
```

After `I17` commits, `ROB0` can be reused by a later instruction:

```text
I21 -> ROB0
```

This is why dependency tracking must use the physical ROB slot currently stored in `regProducer`, `qj`, and `qk`.

The instruction status table can still use dynamic instruction IDs because it is only for debug and timing information.

---

## Summary

Register renaming in this simulator is implemented using:

```text
Register Producer Table: architectural register -> physical ROB tag
Reservation Station Tags: qj / qk store physical ROB tags
Reservation Station Values: vj / vk
ROB Lookup: used when a producer has already completed
CDB Wakeup: used when a producer broadcasts
Circular ROB: reuses physical ROB slots after commit
```

This allows the simulator to:

```text
Track RAW dependencies
Handle repeated writes to the same register
Avoid false self-dependencies
Allow out-of-order execution
Avoid waiting for CDB broadcasts that already happened
Commit results in order through the circular ROB
Reuse physical ROB slots safely
```

