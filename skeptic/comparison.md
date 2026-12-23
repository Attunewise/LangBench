# Skeptic benchmarks

Median runtime in ms, including startup. Matched runs use the same inputs and outputs. Ratios above 1× favor Lang.

## macOS · Apple M2 Ultra

| Workload | Runtime input | C -O3 (ms) | Lang (ms) | C -O3 ÷ Lang | Rounds |
|---|---|---:|---:|---:|---:|
| `static-vm` | `160000000 42` | 671.886 | 668.982 | 1.00× | 3 |
| `lcs` | `20 --generate 40 42` | 520.989 | 4.210 | 123.76× | 3 |
| `convolution` | `49152 --generate 98304 42` | 785.506 | 86.191 | 9.11× | 3 |
| `convolution` | `65536 --generate 131072 42` | 1,363.747 | 86.167 | 15.83× | 3 |
| `embedding-pairs` | `12 --generate 24 42` | 531.810 | 3.451 | 154.10× | 3 |
| `weighted-alignment` | `12 --generate 24 43` | 905.428 | 3.549 | 255.14× | 3 |

## Linux · AMD EPYC 9V74

| Workload | Runtime input | C -O3 (ms) | Lang (ms) | C -O3 ÷ Lang | Rounds |
|---|---|---:|---:|---:|---:|
| `static-vm` | `160000000 42` | 815.809 | 921.476 | 0.89× | 3 |
| `lcs` | `20 --generate 40 42` | 738.354 | 2.920 | 252.88× | 3 |
| `convolution` | `49152 --generate 98304 42` | 1,343.107 | 151.739 | 8.85× | 3 |
| `convolution` | `65536 --generate 131072 42` | 2,237.350 | 163.473 | 13.69× | 3 |
| `embedding-pairs` | `12 --generate 24 42` | 657.326 | 2.153 | 305.31× | 3 |
| `weighted-alignment` | `12 --generate 24 43` | 1,060.745 | 1.469 | 722.14× | 3 |
