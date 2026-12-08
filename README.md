# a64-slight

slight is a small Lisp built on actors, in which nothing is ever
mutated. This is its compiler, which turns a whole program into native
code for AArch64 (macOS on Apple Silicon, and Linux) or x86-64, linked
with a small actor runtime in C and assembly.

Claude, an AI agent, wrote nearly all of slight to my design: it
proposes and builds, I decide, and
[`docs/DECISIONS.md`](docs/DECISIONS.md) records who decided each thing
and why. That way of working became
[esoteric-language-workbench](https://github.com/stevan/esoteric-language-workbench).

A slight program is processes sending each other messages. `fork`
starts a process, `send` copies a value into its mailbox, `recv` takes
the next message, and `join` waits for the value a process ends with.
What would be mutable state elsewhere lives in an actor, a process that
loops through a function, one call per message, its state in the
arguments. Errors are values: a process ends with `(:ok value)` or
`(:error reason)`, and a fault such as an integer overflow ends only the
process it happens in.

<!-- code: docs/guide/code/readme-counter.slight -->
```lisp
; A counter is an actor: its state is the argument of a function that
; waits for messages.
(defun counter (n)
    (recv
        ((:inc)    (counter (+ n 1)))
        ((:get to) (reply to n) (counter n))))

; ask sends a request with an address to answer at, and waits there.
(let c (fork counter 0))
(dotimes 0 3 (lambda (i) (send c (list :inc))))
(ask c (list :get))
```

This prints `3`: the value of the program's last form.

Each process runs on a native stack of its own, so `recv` can go
anywhere: in a helper, in a lambda, in the middle of a body. A process
that waits keeps its frames, but once many are waiting, its frames are
copied off to a buffer of their own and its stack is reused (D292). A
process's heap is collected at a function's entry once it has grown
enough, and when the process waits.

The compiler is TypeScript, run directly by Node, and is written to be
ported to slight later. The runtime schedules processes on each core it
is given, as islands: a single-threaded scheduler per core, with
messages between them (D256). It has preemption, per-process heaps,
timers, and devices for the terminal, files and TCP sockets.

slight's language began in [ts-slight](https://github.com/stevan/ts-slight),
an interpreter I wrote mostly by hand, and took ideas from its
successor, [ts-cpi](https://github.com/stevan/ts-cpi);
[`docs/BACKGROUND.md`](docs/BACKGROUND.md) has the whole lineage. The
name is from the compiler's first target; it compiles to x86-64 too.

## Building and testing

You need Node 22.18 or later and clang. On macOS on Apple Silicon,
Xcode's clang is enough, and x86-64 builds run under Rosetta 2. On
x86-64 Linux, x86-64 builds run natively; for AArch64 you also need lld,
the cross libc and qemu (`apt-get install -y gcc-aarch64-linux-gnu
qemu-user`), and binaries run under `qemu-aarch64`.

```
npm install       # once: typescript, for make check
make              # build author/sketch.slight for this machine as ./sketch
./sketch
make test         # unit tests, header check, golden tests
node bin/slightc.ts -o counter counter.slight
./counter         # qemu-aarch64 ./counter on x86-64
```

`slightc` compiles for AArch64 unless given `--target x86_64`.
`make` builds the sketch for the host architecture; use
`make TARGET=aarch64` or `make TARGET=x86_64` to choose explicitly.
`make test` runs the golden tests (`t/` and `examples/`) for every
target the machine can run. [`CLAUDE.md`](CLAUDE.md) has the details:
the toolchain, the layout of the source, and the commands.

## Status

Steps 0 to 14 of the plan are done, but for C libraries (12c). The whole
language in [`docs/LANGUAGE.md`](docs/LANGUAGE.md) compiles and runs:
integers, floats, strings (bytes, with builtins that count UTF-8
characters too), symbols, keywords, lists, tuples, arrays, maps,
closures, `match`, a prelude in slight, and processes (`fork`, `send`,
`recv`, `join`, `monitor`, `kill`, `raise`, preemption, faults that end
just their process), with a copying collector per process. Timers, the
terminal, files, TCP sockets, JSON and HTTP (a server and a client
written in slight) work, and so do includes and the program's
arguments. Every test passes on both targets, on Linux and on macOS.

A program can run on several cores (D256), and a run can be recorded
and replayed exactly (D168 to D170). There is a type checker that, by
default, warns only about what will fault (D247), modules (D248), and a
second, C-style syntax, `.sly` (D246). Agents (step 15) are built as
far as the plan goes: an agent that holds a conversation with a local
model through ollama (`examples/chat.slight`), and a team of them
(`examples/team-agents.slight`). A million processes waiting at once,
or passing a message down a chain, take under a second.

What comes next is not decided. Self-hosting waits until the language
settles.

## Documents

- [`docs/guide/`](docs/guide/README.md): the guide, for learning slight:
  a tour, a tutorial that builds a key-value store, the ideas behind
  slight, and recipes.
- [`docs/LANGUAGE.md`](docs/LANGUAGE.md): the language: every form and
  builtin, and how a program runs.
- [`docs/DESIGN.md`](docs/DESIGN.md): the design of the language, the
  runtime and the compiler, including value layouts and the calling
  convention.
- [`docs/PLAN.md`](docs/PLAN.md): the build order, step by step, done
  and to come.
- [`docs/DECISIONS.md`](docs/DECISIONS.md): what was decided, why, and
  what was turned down.
- [`docs/BACKGROUND.md`](docs/BACKGROUND.md): how slight got here, from
  earlier actor VMs and a TypeScript interpreter, and ideas parked for
  later (other targets, multiple cores, WebAssembly).
- [`CLAUDE.md`](CLAUDE.md): working notes for development: toolchain,
  layout, commands and conventions.

## License

Copyright (c) 2026 Stevan Little. Released under the Apache License,
Version 2.0, with LLVM Exceptions (`Apache-2.0 WITH LLVM-exception`);
the text is in [`LICENSE`](LICENSE), and [`NOTICE`](NOTICE) says what
comes from elsewhere. The licence grants the patents its contributors
hold on their contributions, and asks that copies of slight's source
keep its notices. The exception is for what slightc builds: the runtime
is compiled into every program, and a program needn't carry slight's
licence or notice for that (D264). Versions before D264 were released
under the MIT No Attribution License (MIT-0), and remain so.

Three parts come from elsewhere, under their own licences:
`vendor/core-math/` is CORE-MATH's correctly rounded functions (MIT;
its `LICENSE` is beside them), `t/data/json-suite/` is JSONTestSuite's
parsing tests (MIT, Nicolas Seriot; its `LICENSE` is beside them), and
`runtime/unicode.c` is made from the Unicode Character Database, under
the Unicode License v3 (<https://www.unicode.org/license.txt>).
CORE-MATH and `runtime/unicode.c` are compiled into every program too,
and their licences ask that their notices go with copies, so a program
you distribute should take `vendor/core-math/LICENSE` and the Unicode
License with it, in its documentation, say.
