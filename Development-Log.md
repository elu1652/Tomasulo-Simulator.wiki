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
- At this point in the project history, ROB capacity was still logical and physical ROB slots were not reused yet.
- At this point, ROB tags were still based on dynamic instruction IDs.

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
- At this point in the project history, predictor type was still selected in `Simulator.cpp`; later visualizer work made predictor choice available from the frontend.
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
- Next possible steps were adding more LSQ edge-case tests, cleaning documentation, or moving toward more configurable simulator parameters.

---

## 2026-05-15 to 2026-05-21

### Completed
- Added JSON trace generation for cycle-by-cycle visualization.
- Built the first web-based visualizer with:
  - Cycle controls
  - Program highlighting
  - ROB, RS, LSQ, CDB, register, memory, and instruction timeline panels
  - Architectural datapath view
- Connected the frontend directly to the simulator backend so assembly can be typed/pasted and run from the browser.
- Removed the need to manually load `trace.json`.
- Fixed source highlighting for repeated identical instructions by using instruction identity/static PC instead of raw text matching.
- Added Prediction Analysis mode.
- Added backend support to run one assembly program across all predictor modes.
- Added predictor comparison for:
  - Always not taken
  - Always taken
  - 1-bit
  - 2-bit
  - GShare
- Implemented GShare branch prediction using:
  - Global history register
  - `PC XOR GHR` indexing
  - 2-bit saturating counters
- Added predictor trace/debug output for GShare state, counters, index, and global history.
- Added FP-style instructions:
  - `FADD`
  - `FSUB`
  - `FMUL`
  - `FDIV`
- Added separate FP resources:
  - `FP_ADD RS / FP_ADD FU`
  - `FP_MUL RS / FP_MUL FU`
- Added FP latencies and structural hazard behavior.
- Added pipelined FP functional units:
  - `FP_ADD`: 1 pipeline, 3 stages
  - `FP_MUL`: 2 pipelines, 5 stages each
- Updated RS behavior so executing instructions leave the RS and move into FU/pipeline state.
- Added trace/frontend support for FP pipeline stages.
- Improved trace timing so visual state better matches cycle events.
- Added/updated FP tests for:
  - Basic FP operations
  - Independent FP units
  - FP structural hazards
  - Pipelined FMUL behavior
  - Dual FP_MUL pipelines

### Verified
- Visualizer correctly steps through simulator cycles.
- ROB, RS, LSQ, CDB, register state, memory state, and instruction timeline update correctly.
- Prediction Analysis mode compares all predictors successfully.
- GShare uses static branch PC and updates counters/GHR correctly.
- FP instructions parse and execute correctly.
- `FADD/FSUB` use `FP_ADD`; `FMUL/FDIV` use `FP_MUL`.
- FP_ADD and FP_MUL can execute independently.
- Multiple FMULs can occupy different stages of the FP_MUL pipeline.
- With two FP_MUL pipelines, two ready FMULs can start in the same cycle.
- RS counts now reflect waiting instructions only, while executing instructions appear in FU/pipeline state.
- Existing tests still pass after adding FP and pipeline support.

### Notes
- FP operations currently use integer register values. They model FP-style scheduling, latency, structural hazards, and pipelined execution, not true IEEE floating-point arithmetic.
- `activeInstructions` now represents all in-flight issued instructions, not only RS entries.
- RS entries are instructions waiting to execute; executing instructions live in FU/pipeline state.
- Trace snapshots are timed to match the cycle visualization instead of pure end-of-cycle cleanup.

### Next Steps

- Add more architecture presets.
- Consider a static hosted demo with sample traces.
- Add more detailed charts and per-cycle cumulative performance stats.
- Consider adding true floating-point register/value support later with `F0-F31` and decimal arithmetic.
- Consider multi-CDB support.
- Strengthen automated timing validation.
- Consider additional branch predictors such as tournament prediction.

