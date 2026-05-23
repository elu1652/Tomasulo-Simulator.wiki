# Tomasulo Simulator Wiki

This wiki documents the design and implementation of a cycle-based Tomasulo-style out-of-order CPU simulator programmed in C++.

The simulator models:

- in-order issue
- out-of-order execution
- reservation stations
- functional unit contention
- separate INT, MUL, FP_ADD, FP_MUL, LOAD, and STORE reservation resources
- FP-style pipelined functional units
- register renaming using ROB producer tags
- common data bus writeback
- in-order reorder buffer commit
- circular ROB storage with reusable physical slots
- in-order architectural state update
- load/store queue memory ordering and store-to-load forwarding
- selectable branch predictors: always-not-taken, always-taken, one-bit, two-bit, and GShare
- branch misprediction recovery with wrong-path flush
- `.REG` and `.MEM` setup directives
- browser visualizer with a Flask backend
- frontend Architecture Config values applied per run
- Prediction Analysis mode
- performance statistics and JSON trace output

The goal is to demonstrate dynamic scheduling concepts from computer architecture using a readable cycle-by-cycle execution trace.

Useful pages:

- [[Architecture]]
- [[Architecture Configuration]]
- [[Setup Directives]]
- [[Performance Statistics]]
- [[Branch Prediction]]
- [[Visualizer]]
- [[Reorder Buffer]]
- [[Register Renaming]]
- [[Cycle Timing Model]]
