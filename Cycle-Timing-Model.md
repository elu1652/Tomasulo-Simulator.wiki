# Cycle Timing Model

Each simulation cycle follows this order:

```text
1. Issue one instruction if possible
2. Advance execution for active instructions
3. Print debug state
4. Commit one ready circular ROB head entry
5. Broadcast one queued CDB result
6. Complete newly finished instructions and queue CDB/store/branch results
7. Advance cycle
```

Because commit occurs before CDB broadcast in the same cycle, a value that broadcasts in cycle `N` cannot commit until a later cycle, even if it becomes ready during that broadcast.

Current simulator output also includes FP_ADD and FP_MUL reservation station and functional unit state when printing resource usage. Older examples on this page may only show INT, MUL, and MEM because they were captured before the FP-style resources were added.

The visual trace snapshot is captured around the cycle decision/debug point rather than as pure end-of-cycle cleanup. This makes the displayed state line up with events such as ROB-full issue stalls and instructions visible in the final FP pipeline stage before disappearing. Some event messages still describe actions that happen later in the same cycle.

RS occupancy counts waiting, not-yet-executing instructions. Executing instructions are represented in FU or FP pipeline state, while `activeInstructions` remains an in-flight issued-instruction list until completion.

## Example
```text
Running program: ../tests/forward_branch.asm

Branch predictor: always-not-taken


Cycle 1
Issued: ADDI R3, R0, 5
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
  R3 <- ROB0
Active Instructions:
  I0: ADDI R3, R0, 5 | waiting | rem: 1 | vj: 0 | vk: 0 | qj: - | qk: - | reason: issued this cycle
CDB Queue:
  none
ROB: 1/4 | head: ROB0 | tail: ROB1
  ROB0 | I0 | ADDI R3, R0, 5 | ready: no
ROB Commit: stalled at I0 not ready
CDB Broadcast: none


Cycle 2
Issued: ADDI R5, R0, 2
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
  R3 <- ROB0
  R5 <- ROB1
Active Instructions:
  I0: ADDI R3, R0, 5 | done this cycle | rem: 0 | vj: 0 | vk: 0 | qj: - | qk: -
  I1: ADDI R5, R0, 2 | waiting | rem: 1 | vj: 0 | vk: 0 | qj: - | qk: - | reason: issued this cycle
CDB Queue:
  none
ROB: 2/4 | head: ROB0 | tail: ROB2
  ROB0 | I0 | ADDI R3, R0, 5 | ready: no
  ROB1 | I1 | ADDI R5, R0, 2 | ready: no
ROB Commit: stalled at I0 not ready
CDB Broadcast: none
Execution complete: I0 ADDI R3, R0, 5
  Result queued for CDB: R3 = 5


Cycle 3
Issued: ADD R1, R3, R5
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
  R1 <- ROB2
  R3 <- ROB0
  R5 <- ROB1
Active Instructions:
  I1: ADDI R5, R0, 2 | done this cycle | rem: 0 | vj: 0 | vk: 0 | qj: - | qk: -
  I2: ADD R1, R3, R5 | waiting | rem: 1 | vj: - | vk: - | qj: ROB0 | qk: ROB1 | reason: issued this cycle
CDB Queue:
  I0: ADDI R3, R0, 5 | value: 5 -> R3
ROB: 3/4 | head: ROB0 | tail: ROB3
  ROB0 | I0 | ADDI R3, R0, 5 | ready: no
  ROB1 | I1 | ADDI R5, R0, 2 | ready: no
  ROB2 | I2 | ADD R1, R3, R5 | ready: no
ROB Commit: stalled at I0 not ready
CDB Broadcast: I0 ADDI R3, R0, 5
  Broadcast: I0
  ROB Write: ROB0 / I0 value = 5 -> R3
  Wakeup: I2 qj resolved by ROB0 / I0 with value 5
Execution complete: I1 ADDI R5, R0, 2
  Result queued for CDB: R5 = 2


Cycle 4
Issued: ADD R2, R1, R5
FU State:
  INT: 0/2 busy
  MUL: 0/1 busy
  MEM: 0/1 busy
RS State:
  INT RS: 2/2
  MUL RS: 0/2
  Load Buffer: 0/1
  Store Buffer: 0/2
Register Producers:
  R1 <- ROB2
  R2 <- ROB3
  R3 <- ROB0
  R5 <- ROB1
Active Instructions:
  I2: ADD R1, R3, R5 | waiting | rem: 1 | vj: 5 | vk: - | qj: - | qk: ROB1 | reason: RAW dependency
  I3: ADD R2, R1, R5 | waiting | rem: 1 | vj: - | vk: - | qj: ROB2 | qk: ROB1 | reason: issued this cycle
CDB Queue:
  I1: ADDI R5, R0, 2 | value: 2 -> R5
ROB: 4/4 | head: ROB0 | tail: ROB0
  ROB0 | I0 | ADDI R3, R0, 5 | ready: yes | R3 = 5
  ROB1 | I1 | ADDI R5, R0, 2 | ready: no
  ROB2 | I2 | ADD R1, R3, R5 | ready: no
  ROB3 | I3 | ADD R2, R1, R5 | ready: no
ROB Commit: I0 ADDI R3, R0, 5
  RF Commit: R3 = 5
CDB Broadcast: I1 ADDI R5, R0, 2
  Broadcast: I1
  ROB Write: ROB1 / I1 value = 2 -> R5
  Wakeup: I2 qk resolved by I1 with value 2
  Wakeup: I3 qk resolved by I1 with value 2


Cycle 5
Issue stalled: BNE R2, R3, target | INT RS full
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
  R1 <- ROB2
  R2 <- ROB3
  R5 <- ROB1
Active Instructions:
  I2: ADD R1, R3, R5 | done this cycle | rem: 0 | vj: 5 | vk: 2 | qj: - | qk: -
  I3: ADD R2, R1, R5 | waiting | rem: 1 | vj: - | vk: 2 | qj: ROB2 | qk: - | reason: RAW dependency
CDB Queue:
  none
ROB: 3/4 | head: ROB1 | tail: ROB0
  ROB1 | I1 | ADDI R5, R0, 2 | ready: yes | R5 = 2
  ROB2 | I2 | ADD R1, R3, R5 | ready: no
  ROB3 | I3 | ADD R2, R1, R5 | ready: no
ROB Commit: I1 ADDI R5, R0, 2
  RF Commit: R5 = 2
CDB Broadcast: none
Execution complete: I2 ADD R1, R3, R5
  Result queued for CDB: R1 = 7


Cycle 6
  Branch prediction: not taken
Issued: BNE R2, R3, target
FU State:
  INT: 0/2 busy
  MUL: 0/1 busy
  MEM: 0/1 busy
RS State:
  INT RS: 2/2
  MUL RS: 0/2
  Load Buffer: 0/1
  Store Buffer: 0/2
Register Producers:
  R1 <- ROB2
  R2 <- ROB3
Active Instructions:
  I3: ADD R2, R1, R5 | waiting | rem: 1 | vj: - | vk: 2 | qj: ROB2 | qk: - | reason: RAW dependency
  I4: BNE R2, R3, target | waiting | rem: 1 | vj: - | vk: 5 | qj: ROB3 | qk: - | reason: issued this cycle
CDB Queue:
  I2: ADD R1, R3, R5 | value: 7 -> R1
ROB: 3/4 | head: ROB2 | tail: ROB1
  ROB2 | I2 | ADD R1, R3, R5 | ready: no
  ROB3 | I3 | ADD R2, R1, R5 | ready: no
  ROB0 | I4 | BNE R2, R3, target | ready: no
ROB Commit: stalled at I2 not ready
CDB Broadcast: I2 ADD R1, R3, R5
  Broadcast: I2
  ROB Write: ROB2 / I2 value = 7 -> R1
  Wakeup: I3 qj resolved by ROB2 / I2 with value 7


Cycle 7
Issue stalled: ADD R4, R0, R0 | INT RS full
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
  R1 <- ROB2
  R2 <- ROB3
Active Instructions:
  I3: ADD R2, R1, R5 | done this cycle | rem: 0 | vj: 7 | vk: 2 | qj: - | qk: -
  I4: BNE R2, R3, target | waiting | rem: 1 | vj: - | vk: 5 | qj: ROB3 | qk: - | reason: RAW dependency
CDB Queue:
  none
ROB: 3/4 | head: ROB2 | tail: ROB1
  ROB2 | I2 | ADD R1, R3, R5 | ready: yes | R1 = 7
  ROB3 | I3 | ADD R2, R1, R5 | ready: no
  ROB0 | I4 | BNE R2, R3, target | ready: no
ROB Commit: I2 ADD R1, R3, R5
  RF Commit: R1 = 7
CDB Broadcast: none
Execution complete: I3 ADD R2, R1, R5
  Result queued for CDB: R2 = 9


Cycle 8
Issued: ADD R4, R0, R0
FU State:
  INT: 0/2 busy
  MUL: 0/1 busy
  MEM: 0/1 busy
RS State:
  INT RS: 2/2
  MUL RS: 0/2
  Load Buffer: 0/1
  Store Buffer: 0/2
Register Producers:
  R2 <- ROB3
  R4 <- ROB1
Active Instructions:
  I4: BNE R2, R3, target | waiting | rem: 1 | vj: - | vk: 5 | qj: ROB3 | qk: - | reason: RAW dependency
  I5: ADD R4, R0, R0 | waiting | rem: 1 | vj: 0 | vk: 0 | qj: - | qk: - | reason: issued this cycle
CDB Queue:
  I3: ADD R2, R1, R5 | value: 9 -> R2
ROB: 3/4 | head: ROB3 | tail: ROB2
  ROB3 | I3 | ADD R2, R1, R5 | ready: no
  ROB0 | I4 | BNE R2, R3, target | ready: no
  ROB1 | I5 | ADD R4, R0, R0 | ready: no
ROB Commit: stalled at I3 not ready
CDB Broadcast: I3 ADD R2, R1, R5
  Broadcast: I3
  ROB Write: ROB3 / I3 value = 9 -> R2
  Wakeup: I4 qj resolved by ROB3 / I3 with value 9


Cycle 9
Issue stalled: ADD R6, R3, R5 | INT RS full
FU State:
  INT: 2/2 busy
  MUL: 0/1 busy
  MEM: 0/1 busy
RS State:
  INT RS: 2/2
  MUL RS: 0/2
  Load Buffer: 0/1
  Store Buffer: 0/2
Register Producers:
  R2 <- ROB3
  R4 <- ROB1
Active Instructions:
  I4: BNE R2, R3, target | done this cycle | rem: 0 | vj: 9 | vk: 5 | qj: - | qk: -
  I5: ADD R4, R0, R0 | done this cycle | rem: 0 | vj: 0 | vk: 0 | qj: - | qk: -
CDB Queue:
  none
ROB: 3/4 | head: ROB3 | tail: ROB2
  ROB3 | I3 | ADD R2, R1, R5 | ready: yes | R2 = 9
  ROB0 | I4 | BNE R2, R3, target | ready: no
  ROB1 | I5 | ADD R4, R0, R0 | ready: no
ROB Commit: I3 ADD R2, R1, R5
  RF Commit: R2 = 9
CDB Broadcast: none
Execution complete: I4 BNE R2, R3, target
  Branch resolved: taken
  Branch misprediction detected
  Predicted: not taken
  Actual: taken
  PC redirected to instruction 6
  Flushed RS/active: I5 ADD R4, R0, R0
  Flushed ROB: I5 ADD R4, R0, R0
  Cleared producer: R4 <- ROB1
  ROB entry ready


Cycle 10
Issued: ADD R6, R3, R5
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
  R6 <- ROB1
Active Instructions:
  I6: ADD R6, R3, R5 | waiting | rem: 1 | vj: 5 | vk: 2 | qj: - | qk: - | reason: issued this cycle
CDB Queue:
  none
ROB: 2/4 | head: ROB0 | tail: ROB2
  ROB0 | I4 | BNE R2, R3, target | ready: yes
  ROB1 | I6 | ADD R6, R3, R5 | ready: no
ROB Commit: I4 BNE R2, R3, target
CDB Broadcast: none


Cycle 11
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
  R6 <- ROB1
Active Instructions:
  I6: ADD R6, R3, R5 | done this cycle | rem: 0 | vj: 5 | vk: 2 | qj: - | qk: -
CDB Queue:
  none
ROB: 1/4 | head: ROB1 | tail: ROB2
  ROB1 | I6 | ADD R6, R3, R5 | ready: no
ROB Commit: stalled at I6 not ready
CDB Broadcast: none
Execution complete: I6 ADD R6, R3, R5
  Result queued for CDB: R6 = 7


Cycle 12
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
  R6 <- ROB1
Active Instructions:
  none
CDB Queue:
  I6: ADD R6, R3, R5 | value: 7 -> R6
ROB: 1/4 | head: ROB1 | tail: ROB2
  ROB1 | I6 | ADD R6, R3, R5 | ready: no
ROB Commit: stalled at I6 not ready
CDB Broadcast: I6 ADD R6, R3, R5
  Broadcast: I6
  ROB Write: ROB1 / I6 value = 7 -> R6
  Wakeup: none


Cycle 13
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
  R6 <- ROB1
Active Instructions:
  none
CDB Queue:
  none
ROB: 1/4 | head: ROB1 | tail: ROB2
  ROB1 | I6 | ADD R6, R3, R5 | ready: yes | R6 = 7
ROB Commit: I6 ADD R6, R3, R5
  RF Commit: R6 = 7
CDB Broadcast: none

Final Register State:
R0: 0
R1: 7
R2: 9
R3: 5
R4: 0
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
Mem[0]: 0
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
ID    PC    Instruction                 Issue   ExecStart   ExecEnd   WB      Commit    Flush   
--------------------------------------------------------------------------------------------------------
I0    0     ADDI R3, R0, 5              1       2           2         3       4         no      
I1    1     ADDI R5, R0, 2              2       3           3         4       5         no      
I2    2     ADD R1, R3, R5              3       5           5         6       7         no      
I3    3     ADD R2, R1, R5              4       7           7         8       9         no      
I4    4     BNE R2, R3, target          6       9           9         9       10        no      
I5    5     ADD R4, R0, R0              8       9           -         -       -         yes     
I6    6     ADD R6, R3, R5              10      11          11        12      13        no      

Branch Prediction Summary:
ID    PC    Instruction                 StateBefore  Predicted   Actual    StateAfter  Result  
----------------------------------------------------------------------------------------------
I4    4     BNE R2, R3, target          0            NT          T         0           Miss    

Branch prediction accuracy: 0/1 correct = 0.00%
```
