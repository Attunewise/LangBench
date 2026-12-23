# SIGFPE: Lang vs Haskell

Median whole-process runtime. Append `--repeat N` using the repetition count shown. Ratios above 1× favor Lang.

## macOS · Apple M2 Ultra

| Workload | Runtime input | Repetitions | Haskell (ms) | Lang (ms) | Haskell ÷ Lang | Rounds |
|---|---|---:|---:|---:|---:|---:|
| `running-totals` | `1 2 3 4` | 20,000,000 | 1,029.978 | 4.226 | 243.74× | 3 |
| `circular-blur` | `220 23 132 212 0` | 20,000,000 | 1,051.949 | 3.873 | 271.60× | 3 |
| `weighted-dictionary` | `135 -128 27 79 1 1` | 20,000,000 | 2,160.683 | 3.788 | 570.41× | 3 |
| `series-composition` | `43 -23 17 19` | 5,000,000 | 982.411 | 3.602 | 272.77× | 3 |
| `weather-paths` | `35 90 70 40 30 60 20 70` | 3,000,000 | 3,183.257 | 3.412 | 933.05× | 3 |
| `free-trace` | `2048 -1024 33 17` | 20,000,000 | 1,388.009 | 3.446 | 402.73× | 3 |
| `flag-flow` | `65536 32768 -127 0 1 0` | 20,000,000 | 685.734 | 3.973 | 172.59× | 3 |

## Linux · AMD EPYC 9V74

Haskell references are the unchanged shipped Linux binaries, not newly rebuilt.

| Workload | Runtime input | Reps | Haskell (ms) | Lang (ms) | Haskell ÷ Lang | Rounds |
|---|---|---:|---:|---:|---:|---:|
| `running-totals` | `1 2 3 4` | 20,000,000 | 1,492.437 | 1.140 | 1,309.00× | 3 |
| `circular-blur` | `220 23 132 212 0` | 20,000,000 | 1,802.660 | 1.632 | 1,104.60× | 3 |
| `weighted-dictionary` | `135 -128 27 79 1 1` | 20,000,000 | 2,822.241 | 1.633 | 1,728.14× | 3 |
| `series-composition` | `43 -23 17 19` | 5,000,000 | 1,413.124 | 1.769 | 799.03× | 3 |
| `weather-paths` | `35 90 70 40 30 60 20 70` | 3,000,000 | 5,707.807 | 2.272 | 2,512.45× | 3 |
| `free-trace` | `2048 -1024 33 17` | 20,000,000 | 1,923.199 | 2.477 | 776.37× | 3 |
| `flag-flow` | `65536 32768 -127 0 1 0` | 20,000,000 | 983.961 | 1.641 | 599.78× | 3 |

## macOS · Blood vs Kan

Same listed runtime inputs; five alternating whole-process rounds with exact output and status. Blood 0.0.19 (`--opt 3`).

| Workload | Blood (ms) | Kan (ms) | Blood ÷ Kan |
|---|---:|---:|---:|
| `running-totals` | 34.307 | 3.492 | 9.83× |
| `circular-blur` | 40.651 | 3.231 | 12.58× |
| `weighted-dictionary` | 48.107 | 3.325 | 14.47× |
| `series-composition` | 15.766 | 3.587 | 4.40× |
| `weather-paths` | 20.407 | 3.847 | 5.30× |
| `free-trace` | 40.790 | 3.469 | 11.76× |
| `flag-flow` | 40.206 | 3.552 | 11.32× |
