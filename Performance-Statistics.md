# Performance Statistics

The simulator tracks run-level performance statistics and returns them in the trace for display in the frontend.

Stats include:

| Statistic | Meaning |
|---|---|
| Total cycles | Number of simulated cycles |
| Committed instructions | Instructions that reached in-order commit |
| IPC | Committed instructions per cycle |
| Cycles with any stall | Cycles where at least one stall was observed |
| Issue stall cycles | Cycles where issue could not issue |
| Backend stall cycles | Cycles with backend waiting or resource pressure |
| Total stall events | Individual observed stall events |
| ROB full stall cycles | Cycles blocked by a full ROB |
| RS full stall cycles | Cycles blocked by a full reservation station or buffer |
| RAW dependency stall events | Individual waits on unavailable operands |
| FU busy stall events | Individual waits for execution resources |
| Memory ordering stall events | Individual LSQ ordering waits |
| CDB broadcasts | Number of CDB broadcasts |
| CDB max queue size | Largest pending CDB queue size |
| Branch count | Number of resolved branches |
| Correct predictions | Correct branch predictions |
| Mispredictions | Incorrect branch predictions |
| Branch accuracy | Correct predictions divided by branch count |
| Instruction mix | Counts by instruction class |
| Max occupancy | Maximum observed occupancy for tracked structures |

---

## Cycle Counts vs Event Counts

Cycle-based stall stats count at most once per cycle.

Event-based stall stats count individual observed waiting events.

`cyclesWithAnyStall` is not the same thing as `totalStallEvents`.

For example, if three instructions wait on RAW dependencies in the same cycle:

```text
cyclesWithAnyStall += 1
backendStallCycles += 1
rawDependencyStallEvents += 3
totalStallEvents += 3
```

