# LangBench

Median runtime in ms, including startup. Matched runs use the same inputs and outputs. Ratios above 1× favor Lang. Lang uses LLVM unless otherwise noted.

## macOS · Apple M2 Ultra

| Workload | Runtime input | C -O3 (ms) | Lang (ms) | C -O3 ÷ Lang | Rounds |
|---|---|---:|---:|---:|---:|
| `ackermann` | `3 12` | 635.755 | 3.519 | 180.64× | 3 |
| `ackermann` | `3 13` | 2,561.401 | 3.737 | 685.48× | 3 |
| `gibonacci` | `2 3 45` | 4,114.431 | 3.913 | 1,051.38× | 3 |
| `hanoi-fixed` | `31` | 5,028.002 | 3.470 | 1,448.87× | 3 |
| `iterate` | `5000000000 3 5 7` | 4,806.266 | 3.858 | 1,245.94× | 3 |
| `pair-energy` | `--generate 131072 42` | 5,571.245 | 4.221 | 1,319.78× | 3 |
| `recurrence` | `44 2 3` | 4,720.738 | 3.833 | 1,231.51× | 3 |
| `sorted-first` | `--generate 240000 42` | 5,366.860 | 4.325 | 1,240.94× | 3 |
| `sorted_k` | `0 --generate 240000 42` | 5,368.561 | 4.412 | 1,216.79× | 3 |
| `sorted_k` | `120000 --generate 240000 42` | 5,308.724 | 11.668 | 454.98× | 3 |
| `sorted_k` | `239999 --generate 240000 42` | 5,361.309 | 4.347 | 1,233.34× | 3 |
| `string-length` | `65536` | 336.409 | 3.719 | 90.46× | 5 |
| `fibers-dynamic` | `8388608` | 30.603 | 5.103 | 6.00× | 5 |
| `inversion-count` | `--generate 131072 42` | 792.738 | 8.982 | 88.26× | 3 |

## Linux · AMD EPYC 9V74

| Workload | Runtime input | C -O3 (ms) | Lang (ms) | C -O3 ÷ Lang | Rounds |
|---|---|---:|---:|---:|---:|
| `ackermann` | `3 12` | 653.730 | 1.653 | 395.53× | 3 |
| `ackermann` | `3 13` | 2,713.726 | 2.897 | 936.90× | 3 |
| `gibonacci` | `2 3 45` | 3,996.164 | 2.327 | 1,717.20× | 3 |
| `hanoi-fixed` | `31` | 5,192.868 | 2.042 | 2,542.48× | 3 |
| `iterate` | `5000000000 3 5 7` | 6,173.899 | 2.133 | 2,894.12× | 3 |
| `pair-energy` | `--generate 131072 42` | 6,449.394 | 2.186 | 2,949.78× | 3 |
| `recurrence` | `44 2 3` | 4,821.985 | 1.506 | 3,201.54× | 3 |
| `sorted-first` | `--generate 240000 42` | 4,571.225 | 1.909 | 2,394.69× | 3 |
| `sorted_k` | `0 --generate 240000 42` | 4,648.968 | 1.700 | 2,735.30× | 3 |
| `sorted_k` | `120000 --generate 240000 42` | 4,591.863 | 11.921 | 385.18× | 3 |
| `sorted_k` | `239999 --generate 240000 42` | 4,535.367 | 1.577 | 2,876.54× | 3 |
| `string-length` | `65536` | 412.756 | 1.328 | 310.75× | 5 |
| `fibers-dynamic` | `8388608` | 158.489 | 2.488 | 63.70× | 3 |
| `inversion-count` | `--generate 131072 42` | 3,009.619 | 19.041 | 158.06× | 3 |
