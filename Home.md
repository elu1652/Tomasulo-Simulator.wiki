# Tomasulo Simulator Wiki

This wiki documents the design and implementation of a cycle-based Tomasulo-style out-of-order CPU simulator programmed in C++.

The simulator models:

- in-order issue
- reservation stations
- functional unit contention
- separate INT, MUL, FP_ADD, FP_MUL, and MEM execution resources
- register renaming using producer tags
- common data bus writeback
- reorder buffer commit
- in-order architectural state update
- load/store buffers
- selectable branch predictors, including GShare

The goal is to demonstrate dynamic scheduling concepts from computer architecture using a readable cycle-by-cycle execution trace.
