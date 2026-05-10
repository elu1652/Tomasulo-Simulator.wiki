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

### Verified
- Backward branch loop correctly redirects PC on taken branches.
- Wrong-path fall-through instructions are flushed and do not commit.
- Final not-taken branch allows the correct fall-through instruction to commit.
- Final register state matches expected values.

### Notes
- Current testing still mostly checks final register and memory values.
- Branch speculation needs stronger automated validation because wrong-path instructions can temporarily produce values before final state corrects them.