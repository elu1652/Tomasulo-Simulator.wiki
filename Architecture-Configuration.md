# Architecture Configuration

The browser frontend can send architecture values with each simulation run.

Architecture values are applied per run. Changing values in the Architecture Config tab affects the next run, not an already-rendered trace.

The flow is:

```text
Frontend Architecture Config
-> architectureConfig request field
-> Flask backend
-> C++ simulator
-> trace architectureConfig field
-> frontend capacity and pipeline displays
```

The trace records the actual `architectureConfig` used. The frontend should prefer trace-provided values over hardcoded defaults.

---

## Configurable Values

The current configurable values include:

| Category | Values |
|---|---|
| ROB | ROB capacity |
| Reservation stations | INT RS capacity, MUL RS capacity, FP_ADD RS capacity, FP_MUL RS capacity |
| Memory buffers | Load buffer capacity, store buffer capacity |
| Functional units | INT FU count, MUL FU count, MEM FU count |
| FP pipelines | FP_ADD pipeline count, FP_ADD pipeline depth, FP_MUL pipeline count, FP_MUL pipeline depth |
| Latencies | INT latency, MUL latency, load latency, store latency, FP_ADD latency, FP_MUL latency, FP_DIV latency |

CDB bandwidth is still one broadcast per cycle unless multi-CDB support is explicitly added later.

Existing tests and CLI/default behavior still use defaults unless a config is supplied.

Prediction Analysis mode uses the selected architecture config for every predictor run, so predictor comparisons use the same architecture.

---

## Default FP Resources

Default FP resources are:

| Resource | Default |
|---|---|
| `FP_ADD` | 1 pipeline, 3 stages, `FADD`/`FSUB` latency 3 |
| `FP_MUL` | 2 pipelines, 5 stages each, `FMUL` latency 5 |
| `FDIV` | Shares `FP_MUL` resources and has longer latency |

FP instructions currently use integer values/registers. They model FP-style scheduling and resources, not IEEE floating-point arithmetic.

---

## Example Exam-Style Configuration

The frontend Architecture Config can be used to create an exam-style configuration such as:

| Value | Setting |
|---|---:|
| ROB capacity | 32 |
| INT RS | larger than default if needed |
| FP_ADD pipeline count | 1 |
| FP_ADD pipeline depth | 4 |
| FP_ADD latency | 4 |
| FP_MUL pipeline count | 1 |
| FP_MUL pipeline depth | 7 |
| FP_MUL latency | 7 |
| Load latency | 2 |
| Store latency | 2 |
| INT latency | 1 |

