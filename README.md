# MemTrace-NN: Profiling TLB and Cache Miss Penalties in Neural Network Memory Access Patterns

A hands-on computer architecture profiling project that measures how Translation Lookaside Buffers (TLBs), page sizes, and cache hierarchies interact — and where they break down — using low-level C benchmarks and Linux hardware counters.

---

## 📌 Table of Contents

- [The Problem: The Translation & Capacity Bottleneck](#the-problem-the-translation--capacity-bottleneck)
- [The Solution: Isolating Each Layer of the Hierarchy](#the-solution-isolating-each-layer-of-the-hierarchy)
- [The Mechanism: Core Topology & Specifications](#the-mechanism-core-topology--specifications)
- [Performance Diagnostic Analysis](#performance-diagnostic-analysis)
  - [Experiment 1: Isolating L1-TLB Latency via Custom Sizing Configurations](#experiment-1-isolating-l1-tlb-latency-via-custom-sizing-configurations)
  - [Experiment 2: Eliminating Cache Conflict Misses via Memory Expansion Alignment](#experiment-2-eliminating-cache-conflict-misses-via-memory-expansion-alignment)
- [Architecture & Directory Structure](#architecture--directory-structure)
- [Step-by-Step Verification Guide](#step-by-step-verification-guide)
- [License](#license)

---

## 💡 The Problem: The Translation & Capacity Bottleneck

Before a CPU can read or write anything in memory, it has to translate a virtual address into a physical one. The TLB is the small, fast cache that handles these translations — but it has strict size limits, and once you exceed them, performance falls off a cliff.

This becomes a real issue in workloads like neural network backpropagation or large database scans, where access patterns are random and working sets are large. Two things tend to go wrong:

### Key Performance Barriers

| Bottleneck | What Actually Happens |
|---|---|
| **L1 Cache vs. TLB Boundaries** | Modern caches are physically tagged, so every load needs an address translation first. Random pointer chasing destroys locality and triggers expensive hardware page walks |
| **Set-Associative Conflict Misses** | If your struct size is exactly 4096 bytes, every element maps to the same cache sets — they evict each other constantly, even if the total data fits in cache |
| **Page-Level Exhaustion** | Once your working set grows past what the L1 TLB covers (~256KB for 4KB pages), each new page access misses the TLB and stalls until a page walk completes |

---

## 🛠️ The Solution: Isolating Each Layer of the Hierarchy

The core challenge with measuring TLB performance is that cache conflict misses and TLB misses show up together in the same profiling numbers — and if you don't separate them, you can't tell which one is actually hurting you.

This project solves that with a two-step benchmarking approach:

### 1. Pointer-Chasing to Defeat Prefetchers

All benchmarks use a pointer-chasing loop rather than a sequential scan. Hardware prefetchers are very good at predicting linear access patterns and hiding latency — using random pointer chasing forces every load to wait for the previous one to resolve, giving a true measure of memory latency rather than bandwidth.

### 2. Working Set Sweeps to Cross TLB Boundaries

Rather than picking one fixed array size, benchmarks sweep the working set from a single page (well within the L1 TLB) all the way up to 512 pages (well past it). This lets you pinpoint exactly where the L1 TLB fills up and the penalty kicks in, rather than just observing that it's slow at large sizes.

### 3. Struct Padding to Separate Conflict Misses from TLB Misses

The key insight: a 4096-byte struct size causes every array element to map to the same cache sets, creating conflict misses that look identical to TLB misses in the raw numbers. Padding the struct to 4160 bytes (one extra cache line) scatters elements across different cache sets, eliminating conflict misses entirely. Whatever latency remains after padding is purely the TLB miss penalty — clean and isolated.

---

## 🛠️ The Mechanism: Core Topology & Specifications

The benchmarks are designed around the specific cache and TLB layout of the test machine:

- **L1 Data TLB:** 64 entries, 4KB pages, 4-way set-associative — covers 256KB of address space.
- **L2 Unified TLB:** 1536 entries, 12-way set-associative — covers up to 6MB.
- **Huge Pages:** 2MB pages across 32 slots (64MB total), and 1GB pages across 4 slots — useful for bypassing 4KB TLB pressure entirely.

Knowing these numbers is what lets you design benchmarks that deliberately cross each boundary and measure the penalty at each level.

---

## 📊 Performance Diagnostic Analysis

### Experiment 1: Isolating L1-TLB Latency via Custom Sizing Configurations

The first experiment uses a pointer-chasing loop (which is hard to prefetch or optimize away) and sweeps the working set size from one page up to 512 pages. The idea is to start well within the L1 TLB and then blow past it:

| Metric | L1 Hit — `size = 4096B` | L1 Miss — `size = 2,097,152B` | Difference |
|---|---|---|---|
| **Total Memory Size** | 4 KB (1 page) | 2 MB (512 pages) | — |
| **Instruction Count** | 537,107,177 | 544,349,387 | +1.34% |
| **Cycles per Instruction (CPI)** | 1.00 | 19.93 | ~19.9× slower |
| **L1 D-Cache Miss Rate** | 0.00% | 97.78% | Nearly every access misses |
| **Average Load Latency** | 4.00 cycles | 80.84 cycles | +76.84 cycles per load |

> ⚠️ **Catch:** The 19.9× slowdown isn't purely TLB misses — it's also cache conflict misses. Because each node is exactly 4096 bytes, all 512 of them map to the same cache sets and thrash each other. The next experiment separates the two effects.

---

### Experiment 2: Eliminating Cache Conflict Misses via Memory Expansion Alignment

To get a clean TLB miss measurement, the struct size is padded from 4096 to **4160 bytes** (one extra cache line). This breaks the alignment that caused every node to collide in the same cache sets, so the only remaining penalty is from actual TLB misses:

| Metric | Aligned Baseline — `size = 4160B` | Multi-Page Test — `size = 2,129,920B` | Net TLB Miss Penalty |
|---|---|---|---|
| **Struct Size** | 4160 bytes | 4160 bytes | Padding applied |
| **Cycles per Instruction (CPI)** | 1.00 | 3.24 | 3.24× slower |
| **L1 D-Cache Miss Rate** | 0.00% | 0.09% | Conflict misses gone |
| **Average Load Latency** | 4.00 cycles | 13.04 cycles | **~9 cycles per TLB miss** |

With conflict misses out of the picture, the isolated L1-TLB miss penalty comes out to roughly **9 cycles per access** — a clean, reproducible measurement.

---

## 📂 Architecture & Directory Structure

```
├── build/                 # Compiled outputs and shared libraries (.so)
├── TLB.cpp                # Pointer-chasing benchmark with madvise hints
├── function_map.hpp       # Links benchmark functions to the execution driver
├── perfstats.c            # Reads Linux hardware performance counters
├── fiddle.cpp             # CLI driver — sets working set sizes and runs benchmarks
├── Makefile               # Build rules with OpenMP and optimization flags
└── assignment.ipynb       # Notebook for analyzing and plotting the CSV outputs
```

---

## 🚀 Step-by-Step Verification Guide

### 1. Initialize Compilation Environment

Build the benchmark driver with full optimizations:

```bash
make clean C_OPTS='-O4' fiddle.exe
```

### 2. Generate Dynamic Object Library

Compile the templated TLB benchmark into a shared library the driver can load:

```bash
cs203 run 'cp TLB.cpp build; make build/TLB.so'
```

### 3. Run the Conflict-Heavy Baseline (4096-byte nodes)

This run uses 4096-byte structs and will show both TLB misses and cache conflict misses mixed together:

```bash
cs203 run './fiddle.exe -l build/TLB.so -f TLB_4096 -size 4096 2097152 -a 134217728 -i 1 -o TLB1.csv'
```

### 4. Run the Padded Benchmark (4160-byte nodes)

This run uses 4160-byte structs to eliminate conflict misses and isolate the pure TLB miss cost:

```bash
cs203 run './fiddle.exe -l build/TLB.so -f TLB_4160 -size 4160 2129920 -a 134217728 -i 1 -o TLB2.csv'
```

Compare `TLB1.csv` and `TLB2.csv` in the notebook to see the separation between conflict and TLB miss penalties.

---

## 📄 License

This project is open-source. See the repository for full license details.
