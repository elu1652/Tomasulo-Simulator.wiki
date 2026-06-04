# L1 Data Cache

## Overview

The simulator includes an optional direct-mapped L1 data cache model. The cache is used for data-memory timing, cache metadata, statistics, trace output, and visualization. It is not currently a byte-accurate cache data array.

When enabled, loads and stores access the L1D model before completing their memory operation. The cache determines whether the access is a hit or miss, how many cycles the memory operation should take, whether a dirty victim would be written back, and what cache metadata should appear in the per-cycle trace.

The architectural memory remains the source of actual values. Loads read from memory, and stores update architectural memory at ROB commit, preserving the simulator's existing out-of-order execution and precise-state behavior.

## Why The Cache Is Optional

The L1D cache is disabled by default so existing Tomasulo behavior remains available without cache effects. With the cache disabled, memory operations use the configured base load and store latencies.

Enabling the cache is useful when testing memory hierarchy behavior, cache stalls, cache statistics, and the visualizer's L1D panel. It is intentionally opt-in because cache misses can change instruction timing and memory-stall accounting.

## Cache Configuration

The cache configuration is stored in `ArchitectureConfig` and converted to a `CacheConfig` when the simulator is constructed.

| Field | Default | Meaning |
| --- | ---: | --- |
| `l1dEnabled` | `false` | Enables or disables the L1D timing model. |
| `l1dNumSets` | `8` | Number of direct-mapped cache sets. |
| `l1dBlockSizeWords` | `4` | Number of word-addressed memory entries per cache line. |
| `l1dHitLatency` | `1` | Latency for a cache hit. |
| `l1dMissPenalty` | `10` | Extra miss penalty beyond the hit latency. |

Configuration can come from:

- frontend Architecture Config controls
- Flask `/run` requests through `server/app.py`
- command-line `--arch-config key=value,...`
- assembly comments using `# ARCH_L1D_*` directives

The supported assembly directives are:

```asm
# ARCH_L1D_ENABLED true
# ARCH_L1D_NUM_SETS 8
# ARCH_L1D_BLOCK_SIZE_WORDS 4
# ARCH_L1D_HIT_LATENCY 1
# ARCH_L1D_MISS_PENALTY 10
```

## Address Mapping

The simulator uses word-addressed memory for the cache model. A block size of `4` means four word addresses per cache line, not 16 byte-addressed entries.

For each memory address:

```text
blockAddress = address / blockSizeWords
setIndex     = blockAddress % numSets
tag          = blockAddress / numSets
blockOffset  = address % blockSizeWords
```

The word offset within the block is stored in the code as `blockOffset`.

Example with `numSets = 8` and `blockSizeWords = 4`:

| Address | Block | Set | Tag | Block offset |
| ---: | ---: | ---: | ---: | ---: |
| `0` | `0` | `0` | `0` | `0` |
| `1` | `0` | `0` | `0` | `1` |
| `2` | `0` | `0` | `0` | `2` |
| `3` | `0` | `0` | `0` | `3` |
| `32` | `8` | `0` | `1` | `0` |

## Cache Line Metadata

Each L1D line stores metadata only:

| Field | Meaning |
| --- | --- |
| `valid` | Whether the line contains a valid tag. |
| `dirty` | Whether the line has been written by a store hit or store fill. |
| `tag` | The direct-mapped tag for the resident block. |

There is no independent cache-line data array. The current visualizer block contents are reconstructed from the cache tag, set index, cache configuration, and architectural memory snapshot.

The cache also tracks one pending fill per set. A pending fill records whether a fill is in progress, which tag is being filled, and whether the installed line should become dirty when the fill completes.

## Load And Store Behavior

When the cache is disabled, `DataCache` reports no cache latency and the simulator uses the base load or store latency.

When the cache is enabled:

- every load or store increments L1D access statistics
- a hit completes with `l1dHitLatency`
- a miss completes with `l1dHitLatency + l1dMissPenalty`
- a store hit marks the line dirty
- a store miss installs the line as dirty when the miss fill completes
- replacing a valid dirty line counts as a writeback

Stores still update architectural memory only when their ROB entry commits. The dirty bit models cache metadata and writeback statistics; it does not make the cache a separate source of stored values.

## Pending-Fill Behavior

A miss does not immediately mark the cache line valid. Instead, the set receives a pending fill. The line is installed only when the memory operation reaches completion and `completeAccess` is called.

This prevents a younger load to the same block from hitting before the older miss fill has actually completed. If the younger access targets a set with a pending fill, the simulator delays execution start and records the waiting reason as:

```text
L1D fill pending
```

This behavior is covered by `tests/cache_load_stall.asm`. In that test, the first load to address `0` misses, and the following load to address `1` waits for the fill, then hits after the block is available.

Pending fills can also be canceled for wrong-path instructions during a branch-misprediction flush.

## Integration With The Tomasulo Pipeline

Cache timing is applied when a load or store is ready to begin execution:

1. The simulator checks LSQ ordering and source readiness.
2. For memory operations, it computes the effective address.
3. If the L1D is enabled and the target set has a pending fill, the instruction waits.
4. Otherwise the simulator starts the cache access and assigns the resulting latency to the memory functional unit.
5. Cache access statistics are recorded when the access starts.
6. If the access required a fill, the cache line is installed when execution completes.
7. Loads read architectural memory for their result.
8. Stores write architectural memory at ROB commit.

This keeps cache timing integrated with issue, execution, writeback, commit, branch recovery, LSQ ordering, and ROB state without changing the simulator's architectural memory semantics.

## Statistics

When the L1D cache is enabled, the performance summary reports:

| Statistic | Meaning |
| --- | --- |
| `l1dAccesses` | Number of cache accesses. |
| `l1dHits` | Number of hit accesses. |
| `l1dMisses` | Number of miss accesses. |
| `l1dWritebacks` | Number of dirty victims replaced by misses. |
| `l1dTotalAccessLatency` | Sum of cache access latencies. |
| `memoryStallCycles` | Extra miss penalty cycles beyond normal L1D hit latency. |

`memoryStallCycles` is incremented by `accessLatency - l1dHitLatency` when that value is positive. With a hit latency of `1` and miss penalty of `10`, each miss contributes `10` memory stall cycles.

## Trace And Visualizer

Each cycle trace contains an `l1dCache` object. The cache state includes whether the cache is enabled, the number of sets, the block size in words, and one entry per set.

Example trace shape:

```json
{
  "l1dCache": {
    "enabled": true,
    "numSets": 8,
    "blockSizeWords": 4,
    "sets": [
      {
        "index": 0,
        "valid": true,
        "dirty": false,
        "tag": 0,
        "blockValues": [
          { "address": 0, "value": 10 },
          { "address": 1, "value": 20 },
          { "address": 2, "value": 30 },
          { "address": 3, "value": 40 }
        ]
      },
      {
        "index": 1,
        "valid": false,
        "dirty": false,
        "tag": null,
        "blockValues": []
      }
    ]
  }
}
```

Invalid lines serialize `tag` as `null` and `blockValues` as an empty array.

For valid lines, `TraceBuilder` reconstructs block contents from metadata and memory:

```text
blockAddress = tag * numSets + setIndex
baseAddress  = blockAddress * blockSizeWords
address      = baseAddress + offset
value        = memory[address]
```

This is a visualization convenience. It shows the values currently visible in the simulator's memory snapshot for the block represented by the line metadata; it does not mean the cache currently owns a separate byte-accurate copy of the block.

The frontend L1 Data Cache panel displays:

```text
Set | Valid | Dirty | Tag | Block contents
```

Valid lines render block values compactly, for example:

```text
[0]=10, [1]=20, [2]=30, [3]=40
```

Invalid lines render `-` for block contents.

## Test Programs

The cache tests in `tests/` cover the main behaviors:

| Test | Purpose |
| --- | --- |
| `cache_sequential.asm` | First load to a block misses; later loads in the same block hit. |
| `cache_conflict.asm` | Direct-mapped conflict misses between different tags mapping to the same set. |
| `cache_dirty_writeback.asm` | Dirty victim replacement and writeback counting. |
| `cache_load_stall.asm` | Younger same-block load waits while an older miss fill is pending. |
| `cache_load_block.asm` | Basic block-load behavior for grouped word addresses. |

## Test Directives

The test runner recognizes cache configuration and expectation comments.

Configuration directives:

```asm
# ARCH_L1D_ENABLED true
# ARCH_L1D_NUM_SETS 8
# ARCH_L1D_BLOCK_SIZE_WORDS 4
# ARCH_L1D_HIT_LATENCY 1
# ARCH_L1D_MISS_PENALTY 10
```

Expectation directives:

```asm
# EXPECT_L1D_ACCESSES 4
# EXPECT_L1D_HITS 3
# EXPECT_L1D_MISSES 1
# EXPECT_L1D_WRITEBACKS 0
# EXPECT_MEMORY_STALL_CYCLES 10
```

Timing-sensitive tests can also use:

```asm
# EXPECT_EXEC_END_AFTER later_instruction AFTER earlier_instruction
```

That directive checks the per-instruction status trace to confirm relative execution completion order.

## Current Limitations

- The cache is direct-mapped only.
- There is no byte-accurate cache-line data storage.
- The dirty bit is metadata for timing, visualization, and writeback accounting.
- Stores update architectural memory at ROB commit, not inside a cache data array.
- The model has one pending fill per set, not a general MSHR implementation.
- There is no cache coherence model.
- There is no separate lower-level cache or memory bus contention model.
- Block contents in the visualizer are reconstructed from memory snapshots.

## Future Work

Potential extensions include:

- adding a real cache data array
- modeling byte-addressed lines and sub-word accesses
- supporting associativity and replacement policies
- adding non-blocking cache behavior with MSHRs
- modeling writeback latency separately
- adding lower-level cache or memory bus contention
- extending trace output to distinguish cached data from architectural memory snapshots
