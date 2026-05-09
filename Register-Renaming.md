# Register Renaming

Register renaming is used to track which in-flight instruction will produce the next value for each architectural register.

Instead of forcing dependent instructions to read directly from the architectural register file, the simulator uses producer tags. These tags allow instructions to wait for the correct future value, even when multiple instructions write to the same register.

---

## Register Producer Table

The simulator uses a register producer table:

```cpp
std::vector<int> regProducer(32, -1);
````

Each entry stores the instruction tag of the most recent in-flight instruction that will produce that register.

For example:

```text
regProducer[5] = 4
```

means:

```text
Register R5 is waiting for instruction I4 to produce its next value.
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

In the current implementation, the instruction index is used as the tag.

```text
I0 -> instruction 0
I1 -> instruction 1
I2 -> instruction 2
```

The same tag is also used as the current ROB index:

```text
I3 -> rob[3]
```

So if:

```text
regProducer[1] = 3
```

then the simulator knows that the newest value for `R1` will come from:

```cpp
rob[3]
```

This is a simple tag model. It works because the current ROB uses:

```cpp
std::vector<ROBEntry> rob(instructions.size());
```

and each instruction gets a permanent ROB location based on its program index. 

The ROB queue tracks which ROB entries are currently active and in commit order:

```cpp
std::queue<int> robQueue;
```

So the vector stores the entries, while the queue stores the active commit order.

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
qj / qk = producer tags if the values are not ready yet
```

The convention is:

```text
qj == -1 means vj is valid
qj != -1 means wait for instruction qj

qk == -1 means vk is valid
qk != -1 means wait for instruction qk
```

Example:

```text
I5: ADD R5, R5, R1 | vj: - | vk: 99 | qj: I4 | qk: -
```

This means:

```text
The first source operand is waiting for I4.
The second source operand is already ready with value 99.
```

---

## Issue-Time Operand Read

When an instruction is issued, source operands are checked before the destination register is renamed.

This ordering is important.

For each source register:

1. If the register has no producer, read from the register file.
2. If the register has a producer and that producer is already ready in the ROB, read from the ROB.
3. Otherwise, store the producer tag in `qj` or `qk` and wait for a CDB broadcast.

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
    int producer = regProducer[newInstr.instr.rs1];

    if (producer == -1) {
        newInstr.vj = rf.read(newInstr.instr.rs1);
        newInstr.qj = -1;
    }
    else if (rob[producer].ready && rob[producer].writesRegister) {
        newInstr.vj = rob[producer].value;
        newInstr.qj = -1;
    }
    else {
        newInstr.qj = producer;
    }
}
```

For the second source register:

```cpp
if (newInstr.instr.rs2 != -1) {
    int producer = regProducer[newInstr.instr.rs2];

    if (producer == -1) {
        newInstr.vk = rf.read(newInstr.instr.rs2);
        newInstr.qk = -1;
    }
    else if (rob[producer].ready && rob[producer].writesRegister) {
        newInstr.vk = rob[producer].value;
        newInstr.qk = -1;
    }
    else {
        newInstr.qk = producer;
    }
}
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
regProducer[R1] = I3
```

but the ROB entry is already ready:

```text
I3 | LD R1, 0(R0) | ready: yes | R1 = 99
```

Without checking the ROB, the `ADD` would wait for `I3` to broadcast again. That would cause a deadlock, because each result only broadcasts once.

The fix is:

```cpp
else if (rob[producer].ready && rob[producer].writesRegister) {
    newInstr.vk = rob[producer].value;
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
    regProducer[newInstr.instr.rd] = pc;
}
```

Example:

```asm
ADD R1, R3, R5
```

If this is instruction `I0`, then issue sets:

```text
regProducer[1] = 0
```

Any future instruction that reads `R1` will now depend on `I0`.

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
After I0 issues:
R1 <- I0

After I1 issues:
R1 <- I1

When I2 issues:
R1 depends on I1
```

So `I2` waits for `I1`, not `I0`.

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
if (regProducer[entry.destinationRegister] == entry.tag) {
    regProducer[entry.destinationRegister] = -1;
}
```

This check is necessary because a younger instruction may have already renamed the same destination register.

Example:

```asm
ADD R1, R3, R5   // I0
MUL R1, R3, R5   // I1
```

When `I0` commits, the producer table may already say:

```text
R1 <- I1
```

So `I0` must not clear `R1`.

Only when `I1` commits should the simulator clear:

```text
R1 <- I1
```

---

## Relationship to the CDB

The CDB is responsible for waking instructions that are already waiting in reservation stations.

When a result broadcasts, the simulator checks all active instructions:

```cpp
if (other.qj == producerTag) {
    other.qj = -1;
    other.vj = value;
}

if (other.qk == producerTag) {
    other.qk = -1;
    other.vk = value;
}
```

This means instructions already waiting for that tag can capture the result.

However, the CDB only broadcasts a result once. If a younger instruction is issued after the broadcast already happened, it cannot rely on the CDB. That is why issue-time ROB lookup is needed.

---

## Summary

Register renaming in this simulator is implemented using:

```text
Register Producer Table: architectural register -> producer tag
Reservation Station Tags: qj / qk
Reservation Station Values: vj / vk
ROB Lookup: used when a producer has already completed
CDB Wakeup: used when a producer broadcasts
```

This allows the simulator to:

```text
Track RAW dependencies
Handle repeated writes to the same register
Avoid false self-dependencies
Allow out-of-order execution
Avoid waiting for CDB broadcasts that already happened
Commit results in order through the ROB
```

```
```
