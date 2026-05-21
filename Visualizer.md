# Visualizer

The browser visualizer runs typed or pasted assembly through the local backend and renders the returned cycle trace.

---

## Cycle Simulation Mode

Cycle Simulation mode runs the program with one selected branch predictor.

It supports stepping through cycles and shows the main simulator state:

- datapath
- ROB
- reservation stations
- load/store buffers and LSQ
- registers
- memory
- CDB
- instruction timeline
- branch predictor information

---

## Prediction Analysis Mode

Prediction Analysis mode runs the same assembly across all supported predictor types:

- `always-not-taken`
- `always-taken`
- `one-bit`
- `two-bit`
- `gshare`

It shows an accuracy comparison, branch summary per predictor, and predictor state tables.

---

## Trace Output

The simulator writes `trace.json` as generated output for the visualizer. It is not a source file that must be committed.
