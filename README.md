# TLB-Profiler: A Micro-Benchmarking Suite to Isolate and Measure L1-TLB and L2 Unified Cache Miss Latencies

A modern computer architecture and hardware telemetry investigation profiling the behavioral performance parameters of Translation Lookaside Buffers (TLB), memory address translations, page sizing boundaries, and cache-aware hierarchical patterns using standard profiling tools.

---

## 📌 Table of Contents

- [The Problem: The Translation & Capacity Bottleneck](#the-problem-the-translation--capacity-bottleneck)
- [The Mechanism: Core Topology & Specifications](#the-mechanism-core-topology--specifications)
- [Performance Diagnostic Analysis](#performance-diagnostic-analysis)
  - [Experiment 1: Isolating L1-TLB Latency via Custom Sizing Configurations](#experiment-1-isolating-l1-tlb-latency-via-custom-sizing-configurations)
  - [Experiment 2: Eliminating Cache Conflict Misses via Memory Expansion Alignment](#experiment-2-eliminating-cache-conflict-misses-via-memory-expansion-alignment)
- [Architecture & Directory Structure](#architecture--directory-structure)
- [Step-by-Step Verification Guide](#step-by-step-verification-guide)
- [License](#license)

---

## 💡 The Problem: The Translation & Capacity Bottleneck

When running highly random pointer-chasing routines or massive matrix data transformations (such as neural network backpropagation or deep database scans), physical on-chip computation engines face structural limitations inside the translation pipelines. Memory management sub-systems must translate every requested **Virtual Address** to its underlying **Physical Address** before querying standard caches like L1, L2, or L3.

Naive linear algorithms face substantial processing barriers when working set dimensions mismatch system architecture thresholds.

### Key Memory Performance Barriers

| Bottleneck | Root Cause |
|---|---|
| **L1 Data Cache vs. TLB Boundaries** | Address translations happen synchronously alongside the L1 cache pass; high pointer randomization breaks address locality, forcing the hardware into systematic page walk sequences |
| **Set-Associative Conflict Stalls** | Data elements aligned to multi-kilobyte page intervals (e.g., 4096 bytes) index into identical, narrow associative buckets within CPU cache lines, spawning destructive performance degradations |
| **Page-Level Exhaustion** | Working sets exceeding default 4KB page constraints underutilize underlying microarchitectural translation buffers, scaling execution latency exponentially |

---

## 🛠️ The Mechanism: Core Topology & Specifications

This suite profiles execution telemetry metrics mapped specifically to the multi-layer configuration layout below:

- **L1 Data TLB:** 64 distinct cache entries for 4KB page sizes arranged in a 4-way set-associative pipeline topology (covering 256KB of address space).
- **L2 Unified TLB:** 1536 distinct translation slots configured as a 12-way structure (covering 6MB of total virtual address boundary space).
- **Huge Pages Subsystem:** Specialized memory mapping lines supporting 2MB page sizes across 32 structural slots (64MB space) and 1GB pages across 4 distinct records.

---

## 📊 Performance Diagnostic Analysis

### Experiment 1: Isolating L1-TLB Latency via Custom Sizing Configurations

To compute precise L1-TLB miss metrics, a custom pointer-chasing micro-benchmark isolates clean L2 cache lines by scaling size parameters from a single 1-page array baseline to a multi-page associative boundary layout:

| Metric | Base L1 Hit — `size = 4096B` | Over-capacity L1 Miss — `size = 2,097,152B` | Computed Penalty |
|---|---|---|---|
| **Total Memory Size** | 4 KB (1 page) | 2 MB (512 pages) | — |
| **Instruction Count (IC)** | 537,107,177 | 544,349,387 | +1.34% instruction variation |
| **Cycles per Instruction (CPI)** | 1.00 | 19.93 | ~19.9× execution degradation |
| **L1 D-Cache Miss Rate** | 0.00% | 97.78% | Severe conflict misses generated |
| **Average Load Latency** | 4.00 cycles | 80.84 cycles | +76.84 cycles added penalty |

> ⚠️ **Insight:** While 512 total pages mathematically correspond to cache capabilities, naive 4096-byte alignments force spatial intersections into uniform index channels, triggering catastrophic L1 cache conflict misses alongside TLB misses.

---

### Experiment 2: Eliminating Cache Conflict Misses via Memory Expansion Alignment

To isolate pure TLB latency without cache conflict skew, the struct layout size was increased by exactly one cache line to **4160 bytes**. This safely scatters pointer tracking across all set arrays, resolving data layout constraints:

| Metric | Aligned Baseline — `size = 4160B` | Spread Multi-Page Test — `size = 2,129,920B` | Net L1-TLB Miss Latency Differential |
|---|---|---|---|
| **Struct Entry Dimension** | 4160 bytes | 4160 bytes | Padding applied successfully |
| **Cycles per Instruction (CPI)** | 1.00 | 3.24 | Optimized structural flow achieved |
| **L1 D-Cache Miss Rate** | 0.00% | 0.09% | Cache conflicts completely resolved |
| **Average Load Latency** | 4.00 cycles | 13.04 cycles | ~9.04 cycles net L1-TLB miss penalty |

---

## 📂 Architecture & Directory Structure

```
├── build/                 # Artifact compiled outputs and dynamic tracking layers (.so)
├── TLB.cpp                # Core template pointer-chasing logic incorporating madvise constraints
├── function_map.hpp       # Dynamically handles execution linkages to benchmarking engines
├── perfstats.c            # Native Linux hardware counter performance collection interface
├── fiddle.cpp             # Command execution driver coordinating matrix/array memory bounds
├── Makefile               # Rules optimizing automated targets and dependency compilation
└── assignment.ipynb       # Jupyter interactive analysis profiling telemetry data
```

---

## 🚀 Step-by-Step Verification Guide

### 1. Initialize Compilation Environment

Compile the benchmark drivers with standard optimization flags:

```bash
make clean C_OPTS='-O4' fiddle.exe
```

### 2. Generate Dynamic Object Library

Compile the core templated benchmark routines via the system runner framework to verify POSIX alignments:

```bash
cs203 run 'cp TLB.cpp build; make build/TLB.so'
```

### 3. Profiling L1 Cache & TLB Misalignments

Run the initial test suite executing uniform 4096-byte nodes over single vs. scaled page layouts to examine structural conflict issues:

```bash
cs203 run './fiddle.exe -l build/TLB.so -f TLB_4096 -size 4096 2097152 -a 134217728 -i 1 -o TLB1.csv'
```

### 4. Resolution via Set Distribution Optimization

Execute the corrected 4160-byte padded structures to scatter data arrays across cache set lines, achieving true isolated L1-TLB tracking metrics:

```bash
cs203 run './fiddle.exe -l build/TLB.so -f TLB_4160 -size 4160 2129920 -a 134217728 -i 1 -o TLB2.csv'
```

---

## 📄 License

This architecture research suite is open-source. See the repository description for extended framework acknowledgments.
