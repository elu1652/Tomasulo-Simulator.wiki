# Visualizer

The browser visualizer runs typed or pasted assembly through the local backend and renders the returned cycle trace.

---

## Cycle Simulation Mode

Cycle Simulation mode runs the program with one selected branch predictor.

It supports stepping through cycles and shows the main simulator state:

- datapath
- ROB
- reservation stations
- FP pipeline state
- pipelined FU slot usage
- load/store buffers and LSQ
- registers
- memory
- CDB
- instruction timeline
- branch predictor information
- performance statistics

The ROB, RS, and FU panels should prefer capacities and pipeline depths from trace data instead of hardcoded defaults. Setup directives such as `.REG` and `.MEM` initialize state before cycle 1 and should not appear as executable PC lines.

---

## Architecture Config Tab

The frontend includes an Architecture Config tab for per-run simulator settings. Changing values in the tab affects the next run.

The frontend sends `architectureConfig` to the backend, and the backend passes that configuration to the C++ simulator. The returned trace exports the actual `architectureConfig` used so the visualizer can display the selected ROB capacity, RS capacities, FU counts, and FP pipeline depths.

---

## Prediction Analysis Mode

Prediction Analysis mode runs the same assembly across all supported predictor types:

- `always-not-taken`
- `always-taken`
- `one-bit`
- `two-bit`
- `gshare`

It shows an accuracy comparison, branch summary per predictor, and predictor state tables.

Prediction Analysis mode uses the selected Architecture Config for every predictor run. It also shows performance statistics for each predictor so timing and branch behavior can be compared under the same architecture.

---

## Performance Statistics Panel

The visualizer displays run-level performance statistics from the trace, including total cycles, committed instructions, IPC, stall counters, CDB activity, branch accuracy, instruction mix, and max occupancy.

Cycle-based stall stats count at most once per cycle. Event-based stall stats count individual observed waiting events, so `cyclesWithAnyStall` is not the same thing as `totalStallEvents`.

---

## Trace Output

The simulator writes `trace.json` as generated output for the visualizer. It is not a source file that must be committed.

Newer traces may include:

| Field | Meaning |
|---|---|
| `architectureConfig` | Actual run configuration used by the simulator |
| `performanceStats` | Final run-level performance statistics |
| `rsState` | Reservation station used/capacity values |
| `fuPipelines` | FP pipeline rows and stage occupancy |
| ROB capacity fields | ROB used/capacity information |

`fuPipelines` records FP pipeline stage occupancy for visualization. Each stage stores the dynamic instruction ID in that stage; full instruction state remains in the in-flight instruction list.

Older traces may not include newer fields, so frontend code should handle missing fields safely.
