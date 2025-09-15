Zig for Beginners — Code Pack README
Overview

This repository contains chapter-by-chapter Zig examples that accompany the Zig for Beginners manuscript. The goal is to help you learn by running small, focused programs and tinkering with them. Every folder maps to a chapter and includes one or more runnable .zig files plus brief comments that reinforce key ideas: no hidden control flow, explicit memory, clear error handling, compile-time execution, and simple cross-compilation.

What’s Inside

Chapter 01: hello_features.zig illustrates core Zig concepts and a tiny comptime loop.

Chapter 02: A minimal build.zig plus hello_build.zig, with notes for cross-compiling.

Chapter 03–04: Hello world, variables, types, numeric ops, and formatted printing.

Chapter 05–06: Operators, precedence, branching, loops, a tiny input calculator, and a number-guessing game.

Chapter 07–08: Functions, arrays, slices, and an AutoHashMap demo.

Chapter 09: Error unions, try/catch, assertions, and logging.

Chapter 10: A CLI calculator parsing floats and basic operators.

Chapter 11: Common pitfalls: shadowing, integer division, and unsigned wrap.

Chapter 12: Performance and memory: manual allocation and comptime tricks.

Capstone: A simple personal-finance tracker using ArrayList.

Requirements

Zig 0.12.x (or newer nightly; syntax may evolve)

A terminal and basic familiarity with command-line tools

Quick Start

Run a single file: zig run path/to/file.zig

Build Chapter 2’s example:

zig build → produces zig-out/bin/hello_build

zig build run → runs the built binary

Cross-compile (example):

zig build -Dtarget=x86_64-windows-gnu -Doptimize=ReleaseFast

Tips

Read the comments first, then modify constants and print statements to observe behavior.

Prefer std.debug.print during learning; migrate to proper I/O as projects grow.

Compile with -O ReleaseFast when benchmarking; use Debug for bounds checks.

Learning Path

Proceed chapter by chapter, or try the capstone after grasping basics. Examples are deliberately small so you can iterate quickly and clearly see cause-and-effect immediately while experimenting.

Support & Contribution

If you spot a mismatch with your Zig version, update APIs accordingly and note the change in comments. Contributions are welcome: small PRs that clarify code, expand tests, or improve messages help everyone learn faster. Have fun!
