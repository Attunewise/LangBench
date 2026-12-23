# BBTree

Median runtime in ms, including startup. Matched runs use the same inputs and outputs. Ratios above 1× favor Lang.

## macOS · Apple M2 Ultra

| Workload | Runtime input | Rust (ms) | Lang (ms) | Rust ÷ Lang | Rounds |
|---|---|---:|---:|---:|---:|
| `bbtree` | 1K bindings, 10K hit + 10K miss | 5.729 | 12.571 | 0.46× | 5 |
| `bbtree-fold` | 1K bindings, 10K hit + 10K miss | 5.729 | 12.232 | 0.47× | 5 |
| `bbtree-codata` | 1K bindings, 10K hit + 10K miss | 5.729 | 730.226 | 0.01× | 5 |
| `bbtree-resident` | 1K bindings, 10K hit + 10K miss | 5.729 | 12.458 | 0.46× | 5 |

All runs use `all 1` on identical little-endian Uint64 files; Rust uses [BTreeMap](rust/replay.rs). The four shipped Lang binaries were used, not fresh rebuilds. BBTree and Resident are identical binaries. These measurements include background load.

Inputs: Python PRNG seed 20261222, 1,000 distinct 64-bit keys followed by 1,000 64-bit values, then 1,000,000 random key selections and 1,000,000 random nonmember keys; use the first 10,000 of each probe sequence.
