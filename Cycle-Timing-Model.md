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
```

## Example
```text
Cycle 1
Issued: ADD R1, R3, R5
FU State:
  INT: 0/2 busy
  MUL: 0/1 busy
  MEM: 0/1 busy
RS State:
  INT RS: 1/2
  MUL RS: 0/2
  Load Buffer: 0/1
  Store Buffer: 0/2
Register Producers:
  R1 <- I0
Active Instructions:
  I0: ADD R1, R3, R5 | waiting | rem: 1 | vj: 5 | vk: 2 | qj: - | qk: - | reason: issued this cycle
CDB Queue:
  none
ROB: 1/4
  I0 | ADD R1, R3, R5 | ready: no
ROB Commit: stalled at I0 not ready
CDB Broadcast: none

Cycle 2
Issued: ADD R2, R3, R5
FU State:
  INT: 1/2 busy
  MUL: 0/1 busy
  MEM: 0/1 busy
RS State:
  INT RS: 2/2
  MUL RS: 0/2
  Load Buffer: 0/1
  Store Buffer: 0/2
Register Producers:
  R1 <- I0
  R2 <- I1
Active Instructions:
  I0: ADD R1, R3, R5 | done this cycle | rem: 0 | vj: 5 | vk: 2 | qj: - | qk: -
  I1: ADD R2, R3, R5 | waiting | rem: 1 | vj: 5 | vk: 2 | qj: - | qk: - | reason: issued this cycle
CDB Queue:
  none
ROB: 2/4
  I0 | ADD R1, R3, R5 | ready: no
  I1 | ADD R2, R3, R5 | ready: no
ROB Commit: stalled at I0 not ready
CDB Broadcast: none
Execution complete: I0 ADD R1, R3, R5
  Result queued for CDB: R1 = 7

Cycle 3
Issued: ADD R4, R3, R5
FU State:
  INT: 1/2 busy
  MUL: 0/1 busy
  MEM: 0/1 busy
RS State:
  INT RS: 2/2
  MUL RS: 0/2
  Load Buffer: 0/1
  Store Buffer: 0/2
Register Producers:
  R1 <- I0
  R2 <- I1
  R4 <- I2
Active Instructions:
  I1: ADD R2, R3, R5 | done this cycle | rem: 0 | vj: 5 | vk: 2 | qj: - | qk: -
  I2: ADD R4, R3, R5 | waiting | rem: 1 | vj: 5 | vk: 2 | qj: - | qk: - | reason: issued this cycle
CDB Queue:
  I0: ADD R1, R3, R5 | value: 7 -> R1
ROB: 3/4
  I0 | ADD R1, R3, R5 | ready: no
  I1 | ADD R2, R3, R5 | ready: no
  I2 | ADD R4, R3, R5 | ready: no
ROB Commit: stalled at I0 not ready
CDB Broadcast: I0 ADD R1, R3, R5
  Broadcast: I0
  ROB Write: I0 value = 7 -> R1
  Wakeup: none
Execution complete: I1 ADD R2, R3, R5
  Result queued for CDB: R2 = 7

Cycle 4
Issued: ADD R6, R3, R5
FU State:
  INT: 1/2 busy
  MUL: 0/1 busy
  MEM: 0/1 busy
RS State:
  INT RS: 2/2
  MUL RS: 0/2
  Load Buffer: 0/1
  Store Buffer: 0/2
Register Producers:
  R1 <- I0
  R2 <- I1
  R4 <- I2
  R6 <- I3
Active Instructions:
  I2: ADD R4, R3, R5 | done this cycle | rem: 0 | vj: 5 | vk: 2 | qj: - | qk: -
  I3: ADD R6, R3, R5 | waiting | rem: 1 | vj: 5 | vk: 2 | qj: - | qk: - | reason: issued this cycle
CDB Queue:
  I1: ADD R2, R3, R5 | value: 7 -> R2
ROB: 4/4
  I0 | ADD R1, R3, R5 | ready: yes | R1 = 7
  I1 | ADD R2, R3, R5 | ready: no
  I2 | ADD R4, R3, R5 | ready: no
  I3 | ADD R6, R3, R5 | ready: no
ROB Commit: I0 ADD R1, R3, R5
  RF Commit: R1 = 7
CDB Broadcast: I1 ADD R2, R3, R5
  Broadcast: I1
  ROB Write: I1 value = 7 -> R2
  Wakeup: none
Execution complete: I2 ADD R4, R3, R5
  Result queued for CDB: R4 = 7

Cycle 5
FU State:
  INT: 1/2 busy
  MUL: 0/1 busy
  MEM: 0/1 busy
RS State:
  INT RS: 1/2
  MUL RS: 0/2
  Load Buffer: 0/1
  Store Buffer: 0/2
Register Producers:
  R2 <- I1
  R4 <- I2
  R6 <- I3
Active Instructions:
  I3: ADD R6, R3, R5 | done this cycle | rem: 0 | vj: 5 | vk: 2 | qj: - | qk: -
CDB Queue:
  I2: ADD R4, R3, R5 | value: 7 -> R4
ROB: 3/4
  I1 | ADD R2, R3, R5 | ready: yes | R2 = 7
  I2 | ADD R4, R3, R5 | ready: no
  I3 | ADD R6, R3, R5 | ready: no
ROB Commit: I1 ADD R2, R3, R5
  RF Commit: R2 = 7
CDB Broadcast: I2 ADD R4, R3, R5
  Broadcast: I2
  ROB Write: I2 value = 7 -> R4
  Wakeup: none
Execution complete: I3 ADD R6, R3, R5
  Result queued for CDB: R6 = 7

Cycle 6
FU State:
  INT: 0/2 busy
  MUL: 0/1 busy
  MEM: 0/1 busy
RS State:
  INT RS: 0/2
  MUL RS: 0/2
  Load Buffer: 0/1
  Store Buffer: 0/2
Register Producers:
  R4 <- I2
  R6 <- I3
Active Instructions:
  none
CDB Queue:
  I3: ADD R6, R3, R5 | value: 7 -> R6
ROB: 2/4
  I2 | ADD R4, R3, R5 | ready: yes | R4 = 7
  I3 | ADD R6, R3, R5 | ready: no
ROB Commit: I2 ADD R4, R3, R5
  RF Commit: R4 = 7
CDB Broadcast: I3 ADD R6, R3, R5
  Broadcast: I3
  ROB Write: I3 value = 7 -> R6
  Wakeup: none

Cycle 7
FU State:
  INT: 0/2 busy
  MUL: 0/1 busy
  MEM: 0/1 busy
RS State:
  INT RS: 0/2
  MUL RS: 0/2
  Load Buffer: 0/1
  Store Buffer: 0/2
Register Producers:
  R6 <- I3
Active Instructions:
  none
CDB Queue:
  none
ROB: 1/4
  I3 | ADD R6, R3, R5 | ready: yes | R6 = 7
ROB Commit: I3 ADD R6, R3, R5
  RF Commit: R6 = 7
CDB Broadcast: none

Final Register State:
R0: 0
R1: 7
R2: 7
R3: 5
R4: 7
R5: 2
R6: 7
R7: 0
R8: 0
R9: 0
R10: 0
R11: 0
R12: 0
R13: 0
R14: 0
R15: 0
R16: 0
R17: 0
R18: 0
R19: 0
R20: 0
R21: 0
R22: 0
R23: 0
R24: 0
R25: 0
R26: 0
R27: 0
R28: 0
R29: 0
R30: 0
R31: 0

Memory State:
Mem[0]: 99
Mem[1]: 0
Mem[2]: 0
Mem[3]: 0
Mem[4]: 0
Mem[5]: 0
Mem[6]: 0
Mem[7]: 0
Mem[8]: 0
Mem[9]: 0
Mem[10]: 0
Mem[11]: 0
Mem[12]: 0
Mem[13]: 0
Mem[14]: 0
Mem[15]: 0

Instruction Status Table:
ADD R1, R3, R5 | Issue: 1 | Exec Start: 2 | Exec End: 2 | WB: 3 | Commit: 4
ADD R2, R3, R5 | Issue: 2 | Exec Start: 3 | Exec End: 3 | WB: 4 | Commit: 5
ADD R4, R3, R5 | Issue: 3 | Exec Start: 4 | Exec End: 4 | WB: 5 | Commit: 6
ADD R6, R3, R5 | Issue: 4 | Exec Start: 5 | Exec End: 5 | WB: 6 | Commit: 7
