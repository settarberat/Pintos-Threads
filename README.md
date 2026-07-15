# Pintos — Threads Project

Implementation of the **Threads** project for Dokuz Eylul University OS Course, a teaching operating system for x86, developed as part of an Operating Systems course. All test cases pass with full marks.

## Overview

This project extends the base Pintos kernel with proper thread scheduling and synchronization primitives, replacing the naive round-robin scheduler with a priority-aware system and, optionally, a multi-level feedback queue scheduler.

## Features Implemented

### 1. Alarm Clock
Replaced the busy-waiting `timer_sleep()` implementation with an efficient, interrupt-driven design. Sleeping threads are removed from the ready queue and woken up precisely when their wake-up time elapses, eliminating unnecessary CPU spinning.

### 2. Priority Scheduling
- Ready queue and synchronization primitives (locks, semaphores, condition variables) respect thread priority — the highest-priority ready thread always runs next.
- **Priority donation** implemented, including:
  - Nested donation (a chain of threads donating priority through multiple locks)
  - Multiple donation (several threads donating to the same thread)
  - Correct priority restoration once a lock is released.

### 3. Advanced Scheduler (4.4BSD MLFQS)
Implemented the multi-level feedback queue scheduler used in 4.4BSD Unix, including:
- Per-thread `nice` values and calculated `priority`
- System-wide `load_avg` estimation
- Per-thread `recent_cpu` decay
- Periodic recalculation of priorities without relying on donation.

## Test Results

All provided test cases pass, covering:
- `alarm-single`, `alarm-multiple`, `alarm-simultaneous`, `alarm-priority`
- `priority-donate-*` (one, multiple, nest, chain, sema, condvar, lower)
- `mlfqs-load-1`, `mlfqs-recent-1`, `mlfqs-fair-2`, and related MLFQS tests

## Build & Run

```bash
cd threads
make
cd build
pintos -- -q run alarm-multiple
```

To run the full test suite:

```bash
make check
```

## Environment

- **OS:** WSL2 (Ubuntu) on Windows
- **Compiler:** gcc-11
- **Tools:** Docker, VS Code
- **Base framework:** Stanford CS140 Pintos

## Design Documentation

A detailed design document (`DESIGNDOC`), covering data structures, algorithms, synchronization strategy, and rationale for each design decision, is included in this repository.

## Notes

This project was completed for academic purposes as part of a university Operating Systems course. Shared for portfolio purposes; please respect your institution's academic integrity policy if referencing this code for coursework.
