# Architecture
<img width="512" height="432" alt="image" src="https://github.com/user-attachments/assets/f06de2db-6fbf-4163-ad01-1f2ad7d29683" />


## Simulator

The `Simulator` class controls the main cycle loop. Each cycle, it attempts to issue one instruction, advances execution, prints debug state, commits from the ROB, broadcasts one CDB result, and completes newly finished instructions.

## Reservation Stations

Reservation stations buffer and hold instructions before the functional units until all dependencies are resolved, allowing for out-of-order execution. The simulator represents reservation stations using active instruction entries. Each entry stores operand values or producer tags using `vj`, `vk`, `qj`, and `qk`.

## Functional Units

Functional units are execution blocks, each handling their unique operations, such as adding, multiplying and load/store units. Instructions can only begin execution if their required functional unit has available capacity. Structural hazards occur here when multiple instructions in reservation station requires the same functional unit.

## Common Data Bus

The CDB broadcasts results from functional units to other instructions in reservation stations, so waiting instructions can receive their operands and become ready to execute. The CDB broadcasts one completed register result per cycle. Dependent reservation station entries listen for matching producer tags.

## Reorder Buffer

The ROB holds completed results until they can commit in program order.