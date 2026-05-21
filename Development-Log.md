# Development Log

## 2026-05-06

### Completed
- Initialized the project repository.
- Added instruction representation.
- Implemented parser support for basic R-type instructions.
- Added parser support for load and store instructions.
- Implemented register file and memory.
- Implemented sequential execution baseline.
- Added cycle tracking and instruction timing tracking.
- Implemented in-order issue with out-of-order execution.
- Added basic RAW dependency detection.
- Added structural hazard detection.
- Fixed RAW detection issues.

### Verified
- Basic arithmetic instructions parse and execute.
- Load/store instruction parsing works.
- Register file and memory state can be updated and printed.
- Instructions can be tracked across cycles.
- RAW dependencies result in stalls instead of incorrect executions.
- Structural hazards prevent overusing functional units.

---

## 2026-05-07

### Completed
- Fixed cycle timing behavior.
- Added Common Data Bus support.
- Improved cycle-by-cycle debug output.
- Added source operand tag tracking.
- Improved debug lines for active instructions and dependency state.

### Verified
- CDB broadcasts wake up dependent reservation station entries.
- Source operands now show whether they are ready values or waiting on producer tags.
- Debug output is detailed enough to trace instruction issue, execution, writeback, and commit behavior.

### Notes
- Single CDB broadcast per cycle is modeled.
- Out-of-order writeback behavior is now easier to observe.

---

## 2026-05-09

### Completed
- Added more simulator test files.
- Implemented ROB capacity checks.
- Added ROB debug output showing current ROB usage and entries.
- Implemented the Reorder Buffer for in-order commit.
- Separated reservation station behavior for load and store operations.

### Verified
- ROB full conditions now stall issue correctly.
- ROB state is visible in cycle-by-cycle debug output.
- Store behavior goes through the ROB instead of directly modifying memory.

### Notes
- ROB capacity is currently logical; physical ROB slots are not reused yet.
- ROB tags are still based on dynamic instruction IDs.

---

## 2026-05-10

### Completed
- Implemented static always-not-taken branch prediction.
- Removed unresolved-branch issue stall.
- Added branch misprediction detection.
- Added PC redirect on taken branch.
- Implemented wrong-path flush from active instructions, ROB queue, CDB queue, and register producer table.
- Added flushed instruction marking in the instruction status table.
- Refactored branch predictor into selectable predictor modes.
- Added static always-not-taken and always-taken baselines.
- Added 1-bit predictor indexed by static PC.
- Added 2-bit saturating-counter predictor indexed by static PC.
- Added branch prediction summary table.
- Added predictor state before/after each branch resolution.
- Added branch prediction accuracy reporting.
- Verified predictor behavior using nested-loop branch tests.
- Confirmed wrong-path instructions are flushed correctly on both taken and not-taken mispredictions.

### Verified
- Backward branch loop correctly redirects PC on taken branches.
- Wrong-path fall-through instructions are flushed and do not commit.
- Final not-taken branch allows the correct fall-through instruction to commit.
- Final register state matches expected values.

### Notes
- Predictor type is still selected in `Simulator.cpp`.
- Automated tests focus on architectural correctness, not prediction accuracy.
- Next likely architecture milestone is circular ROB or a command-line predictor selection option.

---

## 2026-05-11

### Completed
- Refactored the ROB into a true circular buffer with reusable physical slots.
- Added separate dynamic instruction IDs (`I#`) and physical ROB tags (`ROB#`).
- Updated ROB allocation, commit, CDB writeback, dependency wakeup, and branch flush logic to use physical ROB tags.
- Updated `regProducer`, `Qj`, and `Qk` to track physical ROB slots instead of dynamic instruction IDs.
- Updated debug output to show circular ROB head/tail state and distinguish `I#` from `ROB#`.
- Updated README documentation for the circular ROB design.

### Verified
- Physical ROB slots wrap around and are reused correctly.
- CDB writeback wakes dependent instructions using `ROB#` tags.
- Branch misprediction recovery flushes wrong-path active instructions, CDB entries, ROB entries, and register producers.
- Wrong-path instructions are marked flushed and do not commit.
- Nested loop branch test completes correctly with final state:
  - `R1 = 0`
  - `R2 = 0`
  - `R3 = 120`
  - `R4 = 10`
  - `R5 = 1`

### Notes
- `I#` is now only for debug output and instruction status tracking.
- `ROB#` is used for physical ROB storage, register renaming, dependencies, CDB wakeup, and commit.
- The old ROB queue model is no longer needed.
- Next steps are full test-suite validation, circular ROB stress tests, and eventually load-store queue support.

---

## 2026-05-14

### Completed
- Added Load-Store Queue support for memory ordering.
- Added LSQ entries for load and store instructions.
- Connected LSQ entries with dynamic instruction IDs and physical ROB tags.
- Implemented conservative load-store ordering first, where loads wait behind older stores.
- Improved LSQ behavior to compare computed memory addresses instead of raw instruction syntax.
- Added address-aware load execution:
  - Loads wait if an older store address is unknown.
  - Loads can bypass older stores with known different addresses.
  - Loads forward from older stores with matching addresses once the store value is ready.
- Added store-to-load forwarding through the LSQ.
- Added early store address calculation.
- Updated memory execution behavior so store addresses can become visible before store values are ready.
- Added LSQ debug output for computed addresses and forwarded values.
- Added/updated LSQ memory-ordering tests using `MUL` instructions to make stalls and forwarding behavior more visible.
- Cleaned up LSQ-related code comments.
- Identified and fixed the LSQ allocation ordering issue so LSQ entries are added after the instruction receives its real physical ROB tag.

### Verified
- A younger load to the same address waits for the older store and forwards the correct value.
- A younger load to a different address can execute without waiting for the older store to commit.
- LSQ compares computed addresses correctly, not just textual memory operands.
- Instruction timing showed the intended LSQ behavior:
  - The same-address load executed after forwarding became possible.
  - The different-address load started in the same cycle as the older store because the addresses were known to be different.

### Notes
- The LSQ now behaves closer to a real load-store queue, but it is still simplified compared to a full processor memory system.
- Next possible steps are adding more LSQ edge-case tests, cleaning documentation, or moving toward more configurable simulator parameters.

---

## 2026-05-15 to 2026-05-21

### Completed
- Added JSON trace generation for cycle-by-cycle visualization.
- Moved trace output outside the `build/` directory so generated traces are easier to access from the project root.
- Built the first version of the web-based simulator visualizer.
- Added cycle controls to the visualizer:
  - Previous cycle
  - Next cycle
  - Play/pause
  - Cycle slider
- Added an architectural datapath view showing major Tomasulo components.
- Added visual panels for:
  - Active instructions
  - ROB state
  - Reservation stations
  - Load-store queue
  - Register state
  - Memory state
  - Register producer table
  - CDB broadcasts
  - Instruction status timeline
- Improved the visualizer layout so the ROB, RS, and LSQ are shown as readable tables.
- Added program/source-code display with instruction highlighting.
- Fixed instruction highlighting when multiple identical instructions appear by using static PC / instruction identity instead of matching only raw instruction text.
- Connected the visualizer to the simulator backend so assembly can be typed or pasted into the webpage and run directly.
- Removed the need to manually load `trace.json` from the frontend.
- Added a Prediction Analysis mode to the visualizer.
- Added backend support to run the same assembly program across all branch predictor modes.
- Implemented a global history register for GShare.
- Added GShare branch prediction support.
- Added GShare debug output showing:
```text
  GHR before update
  GShare table index
  Counter before update
  Counter after update
  GHR after update
```

- Added prediction accuracy comparison across:
  - Always not taken
  - Always taken
  - 1-bit predictor
  - 2-bit predictor
  - GShare
- Added per-predictor branch summaries and predictor state tables in the frontend.
- Added support for FP instructions
  - `FADD`
  - `FSUB`
  - `FMUL`
  - `FDIV`
- Added separate FP reservation station and functional unit types:
  - `FP_ADD RS`
  - `FP_ADD FU`
  - `FP_MUL RS`
  - `FP_MUL FU`
- Adjusted debug prints to support FP instructions

### Verified

- Trace JSON is generated successfully and can drive the visualizer.
- The visualizer correctly steps through simulator cycles.
- ROB, RS, LSQ, CDB, register state, memory state, and instruction timeline update with each cycle.
- Program highlighting works even when multiple instructions have identical raw text.
- The backend can run pasted assembly directly from the webpage.
- Prediction Analysis mode runs the same input program against all supported predictors.
- Predictor accuracy, branch summaries, and predictor state tables display correctly.
- GShare uses the static branch PC, not the dynamic instruction ID, for indexing.
- GShare correctly updates the selected counter before updating global history.
- GShare trace/debug output shows correct `PC XOR GHR` behavior.
- FP instructions parse and execute correctly.
- FADD and FMUL can execute at the same time because they use different FP units.
- FSUB waits when the FP_ADD functional unit is busy.
- FDIV waits when the FP_MUL functional unit is busy.
- Long-latency FP operations can delay in-order commit even when younger instructions have already finished.
- Existing architectural correctness tests still pass after adding FP units.

### Notes

- FP operations currently use the integer register file and integer arithmetic values. They are “FP-style” operations for modeling separate FP resources, latency, and structural hazards, not full IEEE floating-point arithmetic yet.
- GShare is now implemented and traceable, but future work could add more advanced predictors such as tournament prediction.
- The simulator now demonstrates several major architecture concepts together:
  - Reservation stations
  - Register renaming
  - Circular ROB
  - CDB broadcast
  - In-order commit
  - LSQ memory ordering
  - Branch prediction and recovery
  - Predictor accuracy comparison
  - Separate FP functional units
  - Cycle-by-cycle visualization

### Next Steps

- Clean up and stabilize frontend code after the recent visualizer additions.
- Add more README/wiki documentation for the visualizer and Prediction Analysis mode.
- Consider adding configurable architecture parameters:
  - ROB size
  - RS capacities
  - FU counts
  - FP latencies
  - CDB bandwidth
- Add performance/statistics output such as:
  - Total cycles
  - IPC
  - Stall counts
  - Structural hazard counts
  - Branch misprediction counts
- Consider adding true floating-point register/value support later with `F0-F31` and decimal arithmetic.
- Implement stages for FP FU