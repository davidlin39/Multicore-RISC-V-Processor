# Multicore RISC-V Processor

> **Academic Integrity Notice:** This project was completed as coursework for **ECE 4750 (Computer Architecture)** at Cornell University. In accordance with Cornell's Academic Integrity Policy, all Verilog RTL, testbenches, and C source code have been removed from this public repository. Source code and walkthroughs are available upon request for recruiters and employers.

## Overview

A single-core and 4-core **TinyRV2 RISC-V** processor system designed and verified in Verilog RTL and PyMTL (2-person team). The system integrates custom pipelined processor cores, private instruction caches, a shared 4-bank data cache, and six ring networks, and was evaluated on five cross-compiled multi-threaded C benchmarks.

- **Project Page:** [davidlin39.github.io/#/project/riscv-multicore](https://davidlin39.github.io/#/project/riscv-multicore)
- **Technical Report:** [Multicore RISC-V Report (PDF)](https://davidlin39.github.io/reports/multicore-riscv-report.pdf)

## Architecture

- **Integer Multiplier (`lab1_imul`):** Iterative shift-and-add baseline multiplier and variable-latency alternative design using a trailing-zero detector.
- **Pipelined TinyRV2 Core (`lab2_proc`):** 5-stage pipelined RISC-V processor with both a stalling baseline and a full-bypassing alternative datapath and control unit.
- **Blocking Cache (`lab3_mem`):** Direct-mapped baseline and 2-way set-associative alternative write-back, write-allocate caches.
- **4-Core System & Interconnect (`lab4_sys`):** Four TinyRV2 cores with private instruction caches, a shared 4-bank data cache, and six ring networks (`NetRouter`, `CacheNet`, `MemNet`) connecting cores, cache banks, and main memory.

## Verification & Results

- **Verification:** 100% pass rate across **353 hardware/system tests** in PyMTL and **12 C sorting tests**.
- **Performance:** **1.97× average 4-worker speedup** over single-core RTL across five cross-compiled C microbenchmarks:

| Benchmark | 4-Core Speedup vs. Single-Core RTL |
| --- | --- |
| `bsearch` | 2.29× |
| `mfilt` | 2.16× |
| `cmult` | 2.16× |
| `sort` | 1.88× |
| `vvadd` | 1.47× |
| **Average** | **1.97×** |

## Tech Stack

`Verilog` · `RISC-V (TinyRV2)` · `C` · `PyMTL` · `pytest`
