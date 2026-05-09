# Cycle Timing Model

Each simulation cycle follows this order:

```text
1. Issue one instruction if possible
2. Advance execution for active instructions
3. Print debug state
4. Commit one ready ROB head entry
5. Broadcast one queued CDB result
6. Complete newly finished instructions and queue results
7. Advance cycle