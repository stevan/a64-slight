# Benchmarks, 2026-12-22 17:09:05

Intel(R) Xeon(R) Processor @ 2.10GHz, x86_64, 4 cores, 16 GB, Linux 6.18.44-fc-v5701.

- slight: 848c38c, its runtime built by Ubuntu clang version 18.1.3 (1ubuntu1)
- slight-arrays: Ubuntu clang version 18.1.3 (1ubuntu1)
- slight-mc: Ubuntu clang version 18.1.3 (1ubuntu1)
- rs-slight: 54ecf43, built by rustc 1.97.0 (2d8144b78 2026-07-07)
- c: cc (Ubuntu 13.3.0-6ubuntu2~24.04.2) 13.3.0
- go: go version go1.27.5 linux/amd64
- erlang: OTP 25, erts 13.2.2.5
- node: v22.24.0
- perl: perl v5.38.2
- python: Python 3.13.18, SimPy 4.1.2
- chez: Chez Scheme 9.5.8
- rust: rustc 1.97.0 (2d8144b78 2026-07-07), tokio 1.54.0
- gambit: Gambit v4.9.3
- racket: Racket v8.10 [cs]
- racket-mc: Racket v8.10 [cs]

Times are in seconds, the median of each one's runs (and the fastest), and include starting (see startup: Erlang's VM takes about a seventh of a second). CPU is user and system time together, which goes past the time taken when more than one core works; memory is the peak resident set, in MB. "÷ slight" is the median over slight's, so under 1 is faster than slight. rs-slight is the interpreter in Rust, its programs run from source. Go, Erlang and Rust are on one core here, as slight is, and so are rs-slight's, Gambit's, Racket's and Swish's threads; their defaults, and Racket's places, every core, are in a table of their own, at the end. "Not copied" marks a payload that passes its list by reference.

## startup 0

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| c | 0.001 | 0.001 | 0.001 | 1.4 | 0.67 |
| rust | 0.002 | 0.002 | 0.002 | 2.8 | 0.95 |
| slight | 0.002 | 0.002 | 0.002 | 1.5 | 1.00 |
| go | 0.003 | 0.002 | 0.003 | 1.9 | 1.25 |
| perl | 0.003 | 0.003 | 0.003 | 5.3 | 1.30 |
| rs-slight | 0.005 | 0.004 | 0.004 | 3.7 | 2.20 |
| gambit | 0.010 | 0.008 | 0.010 | 11.0 | 4.81 |
| python | 0.018 | 0.016 | 0.016 | 11.6 | 8.58 |
| node | 0.036 | 0.034 | 0.036 | 39.7 | 16.90 |
| chez | 0.069 | 0.065 | 0.068 | 50.7 | 32.75 |
| racket | 0.155 | 0.126 | 0.151 | 68.4 | 73.06 |
| erlang | 0.181 | 0.156 | 0.201 | 36.5 | 85.69 |

## fib 38

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| c | 0.093 | 0.067 | 0.091 | 1.7 | 0.29 |
| go | 0.214 | 0.194 | 0.207 | 1.9 | 0.66 |
| slight | 0.324 | 0.282 | 0.319 | 1.5 | 1.00 |
| chez | 0.334 | 0.307 | 0.334 | 50.7 | 1.03 |
| node | 0.624 | 0.605 | 0.626 | 42.8 | 1.93 |
| erlang | 0.694 | 0.648 | 0.711 | 36.5 | 2.15 |
| python | 5.413 | 4.302 | 5.369 | 11.8 | 16.72 |
| perl | 17.8 | 17.5 | 17.6 | 6.1 | 54.85 |
| rs-slight | 54.7 | 41.6 | 54.4 | 3.8 | 168.99 |

## tak 10

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| c | 0.153 | 0.131 | 0.152 | 1.7 | 0.47 |
| go | 0.161 | 0.156 | 0.161 | 2.0 | 0.49 |
| chez | 0.299 | 0.233 | 0.279 | 50.7 | 0.91 |
| slight | 0.326 | 0.283 | 0.320 | 1.5 | 1.00 |
| node | 0.423 | 0.363 | 0.423 | 42.8 | 1.30 |
| erlang | 0.554 | 0.477 | 0.571 | 36.7 | 1.70 |
| python | 5.046 | 5.011 | 5.039 | 11.8 | 15.46 |
| perl | 23.7 | 20.3 | 23.5 | 5.9 | 72.64 |
| rs-slight | 40.1 | 31.1 | 40.0 | 3.7 | 122.88 |

## binary-trees 18

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| chez | 0.644 | 0.591 | 0.644 | 62.3 | 0.30 |
| erlang | 1.049 | 0.877 | 1.057 | 161.3 | 0.49 |
| c | 1.469 | 1.416 | 1.456 | 35.3 | 0.68 |
| node | 1.840 | 1.684 | 2.824 | 268.9 | 0.85 |
| slight | 2.157 | 2.103 | 2.150 | 102.1 | 1.00 |
| go | 3.208 | 2.590 | 3.212 | 49.1 | 1.49 |
| python | 8.002 | 6.482 | 7.978 | 45.5 | 3.71 |
| perl | 37.5 | 26.1 | 37.4 | 158.1 | 17.38 |
| rs-slight | 66.0 | 65.7 | 65.8 | 19.9 | 30.61 |

## nqueens 13

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| c | 0.498 | 0.479 | 0.495 | 1.7 | 0.71 |
| slight | 0.703 | 0.690 | 0.699 | 3.6 | 1.00 |
| chez | 0.792 | 0.665 | 0.791 | 50.7 | 1.13 |
| erlang | 1.114 | 1.091 | 1.122 | 36.0 | 1.58 |
| go | 1.231 | 1.224 | 1.217 | 7.4 | 1.75 |
| node | 4.267 | 3.960 | 4.248 | 61.0 | 6.07 |
| python | 9.752 | 8.430 | 9.701 | 12.0 | 13.88 |
| perl | 24.5 | 22.1 | 24.3 | 6.1 | 34.81 |
| rs-slight | 105.2 | 95.3 | 104.6 | 3.8 | 149.73 |

## deriv 2000000

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| c | 0.245 | 0.230 | 0.245 | 1.7 | 0.38 |
| chez | 0.374 | 0.287 | 0.372 | 50.7 | 0.57 |
| erlang | 0.515 | 0.387 | 0.535 | 36.4 | 0.79 |
| slight | 0.654 | 0.590 | 0.651 | 3.6 | 1.00 |
| node | 1.151 | 0.835 | 1.180 | 54.5 | 1.76 |
| go | 2.479 | 1.936 | 2.478 | 7.9 | 3.79 |
| python | 4.506 | 4.489 | 4.477 | 12.0 | 6.89 |
| perl | 15.5 | 11.3 | 15.3 | 6.2 | 23.65 |
| rs-slight | 39.8 | 37.7 | 39.5 | 3.8 | 60.86 |

## n-body 1000000

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| c | 0.062 | 0.050 | 0.061 | 1.8 | 0.08 |
| go | 0.078 | 0.065 | 0.078 | 1.9 | 0.10 |
| node | 0.139 | 0.122 | 0.143 | 45.8 | 0.18 |
| slight | 0.777 | 0.740 | 0.746 | 3.8 | 1.00 |
| erlang | 2.021 | 1.730 | 2.035 | 36.2 | 2.60 |
| chez | 2.252 | 1.740 | 2.237 | 50.7 | 2.90 |
| python | 5.661 | 4.114 | 5.626 | 12.4 | 7.28 |
| perl | 12.6 | 8.906 | 12.5 | 7.7 | 16.26 |
| rs-slight | 81.1 | 68.2 | 80.6 | 3.8 | 104.35 |

## spectral-norm 1000

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| c | 0.065 | 0.060 | 0.064 | 2.2 | 0.10 |
| go | 0.082 | 0.057 | 0.083 | 2.0 | 0.13 |
| node | 0.144 | 0.127 | 0.150 | 46.1 | 0.23 |
| slight-arrays | 0.168 | 0.146 | 0.166 | 41.6 | 0.26 |
| slight | 0.639 | 0.512 | 0.633 | 3.9 | 1.00 |
| chez | 1.050 | 1.023 | 1.043 | 50.7 | 1.64 |
| erlang | 1.622 | 1.540 | 1.602 | 37.0 | 2.54 |
| python | 8.692 | 8.056 | 8.677 | 12.4 | 13.60 |
| perl | 13.4 | 10.8 | 13.4 | 7.9 | 20.95 |
| rs-slight | 68.6 | 56.1 | 68.3 | 3.9 | 107.31 |

## ping-pong 2000000

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| slight | 0.477 | 0.405 | 0.471 | 1.6 | 1.00 |
| gambit | 0.553 | 0.536 | 0.547 | 155.7 | 1.16 |
| rust | 0.708 | 0.586 | 0.699 | 2.8 | 1.48 |
| go | 0.836 | 0.802 | 0.836 | 1.9 | 1.75 |
| erlang | 1.669 | 1.511 | 1.681 | 36.2 | 3.50 |
| racket | 2.722 | 2.205 | 2.709 | 110.0 | 5.71 |
| rs-slight | 5.728 | 5.037 | 5.630 | 3.8 | 12.02 |

## payload 1000000

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| rust (not copied) | 0.398 | 0.350 | 0.394 | 2.8 | 0.41 |
| gambit (not copied) | 0.407 | 0.303 | 0.407 | 155.7 | 0.42 |
| go (not copied) | 0.460 | 0.431 | 0.458 | 1.9 | 0.47 |
| slight | 0.976 | 0.907 | 0.958 | 1.6 | 1.00 |
| racket (not copied) | 1.380 | 1.267 | 1.328 | 111.2 | 1.41 |
| erlang | 2.058 | 1.928 | 2.039 | 36.1 | 2.11 |
| rs-slight (not copied) | 2.818 | 2.537 | 2.804 | 3.8 | 2.89 |

## thread-ring 10000000

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| slight | 0.694 | 0.676 | 0.690 | 4.0 | 1.00 |
| rust | 1.481 | 1.209 | 1.474 | 3.7 | 2.13 |
| gambit | 2.024 | 1.487 | 1.996 | 152.3 | 2.92 |
| go | 2.179 | 2.113 | 2.177 | 3.4 | 3.14 |
| erlang | 4.399 | 3.530 | 4.379 | 37.0 | 6.34 |
| racket | 6.747 | 6.653 | 6.715 | 114.4 | 9.72 |
| rs-slight | 13.0 | 11.4 | 12.8 | 3.9 | 18.79 |

## fan-in 10000000

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| slight | 0.490 | 0.458 | 0.479 | 477.7 | 1.00 |
| go | 0.507 | 0.433 | 0.493 | 2.2 | 1.03 |
| rust | 0.649 | 0.604 | 0.646 | 97.8 | 1.32 |
| racket | 1.653 | 1.513 | 1.639 | 461.7 | 3.37 |
| gambit | 2.827 | 2.598 | 2.826 | 154.1 | 5.77 |
| erlang | 2.903 | 2.105 | 2.903 | 637.1 | 5.92 |
| rs-slight | not done in 400 s | | | | |

## spawn 1000000

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| slight | 0.138 | 0.134 | 0.137 | 50.1 | 1.00 |
| rust | 0.474 | 0.392 | 0.450 | 266.7 | 3.44 |
| gambit | 1.063 | 1.049 | 1.060 | 254.1 | 7.72 |
| erlang | 1.184 | 1.116 | 1.186 | 112.5 | 8.60 |
| go | 1.525 | 1.227 | 1.516 | 102.9 | 11.07 |
| racket | 4.170 | 3.111 | 4.124 | 107.5 | 30.29 |
| rs-slight | 27.9 | 24.9 | 27.8 | 358.7 | 202.52 |

## idle-memory 1000000

| | time | fastest | CPU | memory | ÷ slight | bytes a process |
|---|---:|---:|---:|---:|---:|---:|
| slight | 0.850 | 0.789 | 0.844 | 579.9 | 1.00 | 578 |
| rust | 1.714 | 1.574 | 1.672 | 1043.1 | 2.02 | 1040 |
| gambit | 3.031 | 2.801 | 3.008 | 1861.6 | 3.57 | 1851 |
| erlang | 4.050 | 3.932 | 4.034 | 2790.8 | 4.76 | 2754 |
| go | 4.609 | 3.848 | 4.590 | 2893.9 | 5.42 | 2892 |
| racket | 43.4 | 42.8 | 43.3 | 3910.1 | 51.10 | 3842 |
| rs-slight | 49.6 | 43.2 | 49.3 | 494.7 | 58.33 | 491 |

## parallel-fib 30

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| rust | 0.197 | 0.166 | 0.196 | 2.9 | 0.45 |
| go | 0.307 | 0.262 | 0.305 | 2.0 | 0.70 |
| gambit | 0.410 | 0.376 | 0.409 | 11.2 | 0.93 |
| slight | 0.440 | 0.404 | 0.431 | 1.9 | 1.00 |
| racket | 0.610 | 0.573 | 0.609 | 68.7 | 1.39 |
| erlang | 0.865 | 0.767 | 0.875 | 36.8 | 1.96 |
| rs-slight | 77.3 | 68.2 | 77.0 | 3.8 | 175.63 |

## latency 10

How long a ping waited for its answer, from when it was due: idle, then beside a process that never waits (busy), then beside one holding a big heap (heap); each the median over the runs (D238). rs-slight's clock counts whole milliseconds, so its waits are good to 1 ms either way.

| | idle p50 | idle p99 | busy p50 | busy p99 | busy max | heap p50 | heap p99 | heap max | memory |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| slight | 1 µs | 37 µs | 8 µs | 119 µs | 1.0 ms | 407 µs | 1.0 ms | 4.2 ms | 486.7 |
| rs-slight | < 1 ms | < 1 ms | < 1 ms | 5 ms | 16 ms | < 1 ms | 648 ms | 710 ms | 279.5 |
| go | 1 µs | 11 µs | 10.1 ms | 20.5 ms | 25.5 ms | 14 µs | 109 µs | 180 µs | 165.9 |
| erlang | 4 µs | 48 µs | 25 µs | 57 µs | 1.0 ms | 3 µs | 1.1 ms | 13.4 ms | 1721.0 |
| rust | 0 µs | 637 µs | 147.5 ms | 292.4 ms | 294.4 ms | 16 µs | 73 µs | 162 µs | 82.8 |
| gambit | 6 µs | 67 µs | 9.3 ms | 19.2 ms | 23.1 ms | 50.9 ms | 218.4 ms | 245.3 ms | 1043.6 |
| racket | 6 µs | 17.4 ms | 35.1 ms | 82.8 ms | 83.8 ms | 2.76 s | 5.18 s | 5.23 s | 555.7 |

## bank 1000000

| | time | fastest | CPU | memory | ÷ slight |
|---|---:|---:|---:|---:|---:|
| c | 0.046 | 0.041 | 0.045 | 2.8 | 0.06 |
| slight | 0.808 | 0.760 | 0.805 | 2.1 | 1.00 |
| python | 9.927 | 9.448 | 9.817 | 20.6 | 12.29 |

## Builds

| | seconds | bytes |
|---|---:|---:|
| c/bank | 0.11 | 16176 |
| c/binary-trees | 0.15 | 20288 |
| c/deriv | 0.16 | 17184 |
| c/fib | 0.09 | 16040 |
| c/n-body | 0.11 | 16368 |
| c/nqueens | 0.10 | 16144 |
| c/spectral-norm | 0.14 | 16168 |
| c/startup | 0.06 | 15960 |
| c/tak | 0.06 | 16040 |
| chez/binary-trees | 0.07 | 4111 |
| chez/deriv | 0.09 | 4401 |
| chez/fib | 0.08 | 2109 |
| chez/n-body | 0.09 | 11007 |
| chez/nqueens | 0.08 | 3431 |
| chez/spectral-norm | 0.09 | 5384 |
| chez/startup | 0.09 | 1312 |
| chez/tak | 0.08 | 2542 |
| erlang/binary-trees | 0.26 | 1464 |
| erlang/deriv | 0.24 | 1584 |
| erlang/fan-in | 0.29 | 1464 |
| erlang/fib | 0.28 | 900 |
| erlang/idle-memory | 0.24 | 1288 |
| erlang/latency | 0.32 | 3728 |
| erlang/n-body | 0.32 | 3824 |
| erlang/nqueens | 0.29 | 1204 |
| erlang/parallel-fib | 0.30 | 1404 |
| erlang/payload | 0.23 | 1268 |
| erlang/ping-pong | 0.28 | 1192 |
| erlang/spawn | 0.26 | 1260 |
| erlang/spectral-norm | 0.29 | 2220 |
| erlang/startup | 0.31 | 740 |
| erlang/tak | 0.29 | 988 |
| erlang/thread-ring | 0.26 | 1560 |
| gambit/fan-in | 1.09 | 82648 |
| gambit/idle-memory | 0.86 | 79344 |
| gambit/latency | 2.48 | 159096 |
| gambit/parallel-fib | 0.97 | 81712 |
| gambit/payload | 0.84 | 75304 |
| gambit/ping-pong | 0.68 | 69064 |
| gambit/spawn | 0.73 | 75648 |
| gambit/startup | 0.51 | 56520 |
| gambit/thread-ring | 0.70 | 71936 |
| go/binary-trees | 0.06 | 2353234 |
| go/deriv | 0.05 | 2363648 |
| go/fan-in | 0.06 | 2353335 |
| go/fib | 0.06 | 2353014 |
| go/idle-memory | 0.06 | 2353293 |
| go/latency | 0.06 | 2420752 |
| go/n-body | 0.06 | 2355163 |
| go/nqueens | 0.06 | 2353590 |
| go/parallel-fib | 0.06 | 2353406 |
| go/payload | 0.05 | 2353959 |
| go/ping-pong | 0.05 | 2353183 |
| go/spawn | 0.06 | 2353471 |
| go/spectral-norm | 0.06 | 2372051 |
| go/startup | 0.07 | 2342393 |
| go/tak | 0.06 | 2353134 |
| go/thread-ring | 0.06 | 2353707 |
| racket/fan-in | 1.44 | 1989374 |
| racket/idle-memory | 4.67 | 9143453 |
| racket/latency | 4.10 | 9150783 |
| racket/parallel-fib | 1.36 | 1989495 |
| racket/payload | 3.88 | 9142514 |
| racket/ping-pong | 4.27 | 9142264 |
| racket/spawn | 1.43 | 1988718 |
| racket/startup | 1.38 | 1986955 |
| racket/thread-ring | 4.12 | 9144149 |
| rs-slight, the interpreter | 0.12 | 1127224 |
| rust/fan-in | 0.07 | 823800 |
| rust/idle-memory | 0.09 | 864808 |
| rust/latency | 0.07 | 939464 |
| rust/parallel-fib | 0.07 | 827128 |
| rust/payload | 0.06 | 831440 |
| rust/ping-pong | 0.07 | 826504 |
| rust/spawn | 0.07 | 823872 |
| rust/startup | 0.07 | 744016 |
| rust/thread-ring | 0.07 | 845496 |
| slight-arrays/spectral-norm | 0.43 | 2899016 |
| slight/bank | 0.44 | 2906656 |
| slight/binary-trees | 0.50 | 2894760 |
| slight/deriv | 0.48 | 2892496 |
| slight/fan-in | 0.48 | 2888624 |
| slight/fib | 0.46 | 2877672 |
| slight/idle-memory | 0.45 | 2889320 |
| slight/latency | 0.48 | 2924304 |
| slight/n-body | 1.50 | 2987776 |
| slight/nqueens | 0.50 | 2889552 |
| slight/parallel-fib | 0.51 | 2887368 |
| slight/payload | 0.45 | 2887568 |
| slight/ping-pong | 0.43 | 2887288 |
| slight/spawn | 0.45 | 2888064 |
| slight/spectral-norm | 0.48 | 2908272 |
| slight/startup | 0.48 | 2875152 |
| slight/tak | 0.46 | 2886976 |
| slight/thread-ring | 0.46 | 2888544 |
