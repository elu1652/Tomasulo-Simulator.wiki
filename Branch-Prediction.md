# Branch Prediction

This simulator supports branch speculation using selectable branch predictor modes.

Branches are issued speculatively based on the configured predictor. When a branch resolves, the simulator compares the predicted direction against the actual result. If the prediction was wrong, younger wrong-path instructions are flushed and the PC is redirected.

---

## Supported Predictor Modes

| Predictor | Description |
|---|---|
| Always Not Taken | Predicts every branch as not taken |
| Always Taken | Predicts every branch as taken |
| 1-bit Predictor | Tracks the last outcome of each static branch PC |
| 2-bit Predictor | Uses a counter for each static branch PC |

The predictor is indexed by the branch instruction's static PC, so different branch instructions maintain separate prediction state.

---

## 1-bit Predictor

The 1-bit predictor stores the most recent outcome of each branch.

| State | Prediction |
|---|---|
| 0 | Not taken |
| 1 | Taken |

After the branch resolves:

```text
if actual branch is taken:
    state = 1
else:
    state = 0
```
This predictor learns quickly, which results in it changing directions easily. For loops, it often mispredicts the first and last iterations.

---

## 2-bit Predictor

The 2-bit predictor uses a counter for each branch.

| State | Meaning | Prediction |
|---|---|---|
| 0 | Strongly not taken | Not taken |
| 1 | Weakly not taken | Not taken | 
| 2 | Weakly taken | Taken |
| 3 | Strongly taken | Taken |

After the branch resolves:
```text
if actual branch is taken:
    state = min(state + 1, 3)
else:
    state = max(state - 1, 0)
```
This predictor is more stable than the 1-bit predictor. A single unexpected outcome does not immediately flip the prediction direction if the predictor was strongly biased.

For loops, this is useful because the final not-taken loop exit only moves the predictor from strongly taken to weakly taken. The next loop execution can still predict taken correctly.

---

## Prediction Flow

At issue time:
```text
1. Check whether the instruction is BEQ or BNE.
2. Use the branch predictor to predict taken or not taken.
3. Store the predicted direction in the instruction status entry.
4. If predicted taken, set PC to the branch target.
5. If predicted not taken, continue to PC + 1.
```

At branch resolution:
```text
1. Compute the actual branch result.
2. Update the predictor using the actual result.
3. Compare predicted direction against actual direction.
4. If prediction was correct, continue normally.
5. If prediction was wrong, redirect PC and flush younger wrong-path instructions.
```

---

## Misprediction Recovery

When a misprediction is detected, the simulator:
```text
1. Redirects the PC to the correct path.
2. Flushes younger active instructions from reservation stations.
3. Removes younger entries from the circular ROB and repairs tail/count state.
4. Removes younger pending CDB messages.
5. Clears register producer entries whose physical ROB tags belong to flushed instructions.
6. Marks flushed instructions in the instruction status table.
```

The branch itself is not flushed. It marks its own ROB entry ready using its physical `ROB#` tag and later commits normally from the circular ROB head.

---

## Branch Prediction Summary Table

At the end of execution, the simulator prints a branch prediction summary.
Example:

```text
Branch Prediction Summary:
ID    PC    Instruction                 StateBefore  Predicted   Actual    StateAfter  Result
----------------------------------------------------------------------------------------------
I7    7     BNE R2, R0, inner           1            NT          T         2           Miss
I11   7     BNE R2, R0, inner           2            T           T         3           Hit
I14   7     BNE R2, R0, inner           3            T           T         3           Hit
I17   7     BNE R2, R0, inner           3            T           NT        2           Miss
```

Columns:

| Column | Meaning |
|--|--|
| ID | Dynamic instruction ID |
| PC | Static program counter of the branch |
| Instruction | Original branch instruction text | 
| StateBefore | Predictor state before the prediction |
| Predicted | Predicted branch direction |
| Actual | Actual branch direction after execution |
| StateAfter | Predictor state after update |
| Result | Hit or miss |

---

## Accuracy Reporting

The simulator also prints total prediction accuracy:
```text
Branch prediction accuracy: 9/15 correct = 60.00%
```
This is useful for comparing predictor behavior and performance, but automated tests should mainly focus on architectural correctness, such as final register/memory state and whether wrong-path instructions were prevented from committing.
