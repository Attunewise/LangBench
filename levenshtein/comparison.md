# Levenshtein and related sequence workloads

Original corpus: 9,758 bytes, 72 words, 2,556 unordered pairs. Median wall time (ms), same inputs and exact outcomes; includes startup.

## macOS · Apple M2 Ultra

| Workload | Input | C | Opt C/C++ | Lang | Rounds |
|---|---|---:|---:|---:|---:|
| levenshtein | `levenshtein.txt` | 54.053 | 4.499 | 5.208 | 7 |
| lcs | `20 --generate 40 42` | 520.051 | 3.726 | 3.469 | 7 |
| embedding-pairs | `12 --generate 24 42` | 526.388 | 3.268 | 3.394 | 7 |
| weighted-alignment | `12 --generate 24 43` | 903.254 | 3.755 | 3.466 | 7 |

Hamming kernel (separate in-process comparison, 8,388,608 bytes × 32, nine alternating rounds; checksum 53,687,136 for all three): scalar C **21.131 ms**, NEON C **8.737 ms**, direct Kan LLVM **8.927 ms**. [Combined comparison executable](darwin/lang/hamming-kernel).

Levenshtein optimized reference: [SIMD C++](https://gist.github.com/can1357/e3ed79b1e56221e1588f693117c8c3c9), existing independently checked binary. Other optimized references: rolling-row LCS, NEON embedding pairs, and rolling weighted alignment.

[Lang source](lang/) · [C references](c/)

## Linux · AMD EPYC 9V74

| Workload | Input | C (ms) | Opt C (ms) | Lang (ms) | Rounds |
|---|---|---:|---:|---:|---:|
| levenshtein | `levenshtein.txt` | 82.531 | — | 4.440 | 5 |
| lcs | `20 --generate 40 42` | 754.213 | 1.821 | 1.624 | 3 |
| embedding-pairs | `12 --generate 24 42` | 730.431 | — | 1.528 | 3 |
| weighted-alignment | `12 --generate 24 43` | 1185.343 | 1.619 | 1.188 | 3 |

SIMD C++ and AArch64 NEON comparisons are not measured on this Linux run. Hamming is a separate kernel.
