# 11 — Parallel Computing

> From bit-level parallelism to lock-free data structures and SIMD intrinsics.

---

## Table of Contents

1. [Parallelism Taxonomy](#1-parallelism-taxonomy)
2. [Flynn's Taxonomy](#2-flynns-taxonomy)
3. [Shared Memory vs Distributed Memory](#3-shared-memory-vs-distributed-memory)
4. [OpenMP: Fork-Join Model](#4-openmp-fork-join-model)
5. [Race Conditions](#5-race-conditions)
6. [Synchronization Primitives](#6-synchronization-primitives)
7. [Compare-and-Swap (CAS)](#7-compare-and-swap-cas)
8. [Memory Ordering](#8-memory-ordering)
9. [Lock-Free and Wait-Free Data Structures](#9-lock-free-and-wait-free-data-structures)
10. [Amdahl's Law in Practice](#10-amdahls-law-in-practice)
11. [SIMD Programming](#11-simd-programming)
12. [Thread Pool Implementation](#12-thread-pool-implementation)
13. [Producer-Consumer Pattern](#13-producer-consumer-pattern)
14. [Work Stealing Schedulers](#14-work-stealing-schedulers)
15. [Exercises](#15-exercises)
16. [Key Takeaways](#16-key-takeaways)

---

## 1. Parallelism Taxonomy

Parallelism exists at multiple levels of the computing stack. Understanding where each type lives helps you apply the right technique.

```
Level of Abstraction
        ^
        |  Task-Level Parallelism (TLP)      -- OS processes, distributed systems
        |  Thread-Level Parallelism          -- pthreads, OpenMP, std::thread
        |  Data-Level Parallelism (DLP)      -- SIMD, vector units
        |  Instruction-Level Parallelism     -- out-of-order execution, pipelining
        |  Bit-Level Parallelism             -- 64-bit ALU vs 8-bit ALU
        |
        +------------------------------------------------> Hardware Width
```

### 1.1 Bit-Level Parallelism

The width of the datapath determines how many bits are processed per clock cycle. A 64-bit CPU can add two 64-bit integers in one instruction; an 8-bit CPU takes multiple instructions for the same operation.

- **Historical progression**: 4-bit (Intel 4004) → 8-bit (8080) → 16-bit (8086) → 32-bit (386) → 64-bit (x86-64)
- **Modern relevance**: SIMD extends this further — AVX-512 processes 512 bits per instruction

### 1.2 Instruction-Level Parallelism (ILP)

The CPU finds and exploits parallelism within a single thread, invisible to the programmer.

| Technique | Description |
|-----------|-------------|
| Pipelining | Overlap fetch/decode/execute/writeback stages |
| Superscalar | Multiple execution units; issue >1 instruction per cycle |
| Out-of-order execution | Reorder independent instructions to avoid stalls |
| Branch prediction | Speculatively execute predicted path |
| Register renaming | Eliminate false WAR/WAW dependencies |

```
Instruction stream:  A = B + C        (uses ALU1)
                     D = E * F        (uses MUL, independent — runs in parallel)
                     G = A + D        (depends on both — must wait)
```

ILP is limited by true data dependencies (RAW hazards) and is largely hardware-managed. Compilers help by reordering and unrolling loops.

### 1.3 Data-Level Parallelism (DLP)

Apply the same operation to multiple data elements simultaneously. This is the domain of SIMD (Single Instruction, Multiple Data).

```c
// Scalar: 4 iterations
for (int i = 0; i < 4; i++) c[i] = a[i] + b[i];

// SIMD (SSE): 1 instruction processes 4 floats
__m128 va = _mm_load_ps(a);
__m128 vb = _mm_load_ps(b);
__m128 vc = _mm_add_ps(va, vb);
_mm_store_ps(c, vc);
```

GPUs are the extreme case: thousands of cores all executing the same instruction on different data elements.

### 1.4 Task-Level Parallelism (TLP)

Different tasks (possibly different code paths) run concurrently on different processors or cores. This is what most programmers think of when they hear "parallel programming."

- **Coarse-grained**: tasks run for a long time before synchronizing (e.g., map-reduce jobs)
- **Fine-grained**: tasks synchronize frequently (e.g., parallel matrix multiply with shared accumulator)

### 1.5 Thread-Level Parallelism

A specific form of TLP where multiple threads share an address space. Threads are lighter than processes (no separate address space copy) and communicate via shared memory.

```
Process address space:
+------------------+
|   Thread 1 stack |
|   Thread 2 stack |
|   Thread 3 stack |
+------------------+
|   Shared heap    |  <-- all threads see this; synchronization required
+------------------+
|   Code (.text)   |  <-- shared read-only
+------------------+
```

---

## 2. Flynn's Taxonomy

Michael Flynn (1966) classified computer architectures by the number of concurrent instruction streams and data streams.

```
                    Data Streams
                  Single    Multiple
               +----------+----------+
Instruction  S |  SISD    |  SIMD    |
Streams      M |  MISD    |  MIMD    |
               +----------+----------+
```

### SISD — Single Instruction, Single Data

A traditional uniprocessor. One instruction stream operates on one data stream at a time.

- **Example**: Original Intel 8086, classic von Neumann machine
- **Modern relevance**: Even modern out-of-order CPUs appear SISD from the programmer's perspective (ILP is microarchitectural)

### SIMD — Single Instruction, Multiple Data

One instruction applied simultaneously to multiple data elements. The vector/SIMD model.

- **Examples**: Intel SSE/AVX, ARM NEON, GPU shader units, AVX-512
- **Ideal for**: Dense linear algebra, image processing, audio DSP, ML inference

```
SIMD add (4-wide):
  Instruction: ADDPS
  Data:        [a0, a1, a2, a3] + [b0, b1, b2, b3]
  Result:      [a0+b0, a1+b1, a2+b2, a3+b3]
  All in ONE clock cycle
```

### MISD — Multiple Instruction, Single Data

Multiple instruction streams operate on the same data. Rarely used in practice; sometimes cited for fault-tolerant systems (several processors compute the same result independently and vote).

- **Example**: Space Shuttle flight control computers (triple-redundant voting)
- **Example**: Systolic arrays (though debated)

### MIMD — Multiple Instruction, Multiple Data

Multiple independent processors each executing their own instruction stream on their own data. The dominant model for multi-core CPUs and clusters.

- **Shared-memory MIMD**: Multi-core CPU — all cores see the same RAM
- **Distributed-memory MIMD**: Compute cluster — each node has its own memory, communicate via network

---

## 3. Shared Memory vs Distributed Memory

### Shared Memory Model

All processors access a single global address space. Communication is implicit via reads/writes to shared variables.

```
+--------+  +--------+  +--------+  +--------+
|  CPU 0 |  |  CPU 1 |  |  CPU 2 |  |  CPU 3 |
|  Cache |  |  Cache |  |  Cache |  |  Cache |
+--------+  +--------+  +--------+  +--------+
         \       |           |       /
          +------+-----------+------+
          |    Shared Memory (RAM)   |
          +--------------------------+
```

**Pros**: Easy programming model; no explicit message passing  
**Cons**: Cache coherency overhead; NUMA effects; does not scale beyond ~256 cores

**NUMA (Non-Uniform Memory Access)**: In multi-socket servers, each socket has local RAM that it accesses faster. Remote memory access (across the interconnect) is slower.

```
Socket 0                    Socket 1
+------------------+        +------------------+
| Core 0 | Core 1  |        | Core 2 | Core 3  |
| L3 Cache         |        | L3 Cache         |
+------------------+        +------------------+
| Local RAM (fast) |<------>| Local RAM (fast) |
+------------------+ QPI/   +------------------+
                    UPI
```

### Distributed Memory Model

Each processor has private memory. Explicit message passing (MPI) required for communication.

```
+----------+     network      +----------+
| CPU | RAM |<--------------->| CPU | RAM |
+----------+                  +----------+
     |                              |
+----------+                  +----------+
| CPU | RAM |                 | CPU | RAM |
+----------+                  +----------+
```

**Pros**: Scales to millions of nodes (supercomputers); no coherency overhead  
**Cons**: Programmer must manage data distribution and communication explicitly

**MPI example**:
```c
int rank, size;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);

if (rank == 0) {
    int data = 42;
    MPI_Send(&data, 1, MPI_INT, 1, 0, MPI_COMM_WORLD);  // send to rank 1
} else if (rank == 1) {
    int data;
    MPI_Recv(&data, 1, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
}
```

---

## 4. OpenMP: Fork-Join Model

OpenMP is a pragma-based API for shared-memory parallelism in C, C++, and Fortran. The runtime implements a **fork-join** model.

```
Main thread
    |
    |----fork----+--------+--------+
    |            |        |        |
 Thread 0    Thread 1  Thread 2  Thread 3    <-- parallel region
    |            |        |        |
    |----join----+--------+--------+
    |
 (continues serially)
```

### Basic Parallel Region

```c
#include <omp.h>
#include <stdio.h>

int main(void) {
    #pragma omp parallel num_threads(4)
    {
        int tid = omp_get_thread_num();
        printf("Hello from thread %d of %d\n", tid, omp_get_num_threads());
    }  // implicit barrier here — all threads join before proceeding
    return 0;
}
```

Compile: `gcc -O2 -fopenmp -o hello hello.c`

### Parallel For

```c
// Distribute loop iterations across threads
#pragma omp parallel for schedule(static)
for (int i = 0; i < N; i++) {
    a[i] = b[i] + c[i];
}
```

Schedule clauses:
- `static`: divide iterations into equal chunks, assign round-robin (predictable, low overhead)
- `dynamic`: threads grab chunks as they finish (better load balance for uneven work)
- `guided`: decreasing chunk sizes (compromise)

### Reduction

```c
double sum = 0.0;
#pragma omp parallel for reduction(+:sum)
for (int i = 0; i < N; i++) {
    sum += a[i];
}
// Each thread accumulates into a private copy; runtime combines at end
```

Supported operators: `+`, `*`, `-`, `&`, `|`, `^`, `&&`, `||`, `min`, `max`

### Critical Section

```c
int counter = 0;
#pragma omp parallel for
for (int i = 0; i < N; i++) {
    #pragma omp critical
    {
        counter++;   // only one thread at a time — expensive
    }
}
```

### Atomic

```c
int counter = 0;
#pragma omp parallel for
for (int i = 0; i < N; i++) {
    #pragma omp atomic
    counter++;       // translated to hardware atomic instruction (cheaper than critical)
}
```

`atomic` supports: `read`, `write`, `update` (default), `capture`. Use it for simple scalar operations; use `critical` for compound operations.

### Task Parallelism with OpenMP

```c
#pragma omp parallel
#pragma omp single         // one thread creates tasks
{
    #pragma omp task
    do_work_A();

    #pragma omp task
    do_work_B();

    #pragma omp taskwait   // wait for both tasks to complete
}
```

---

## 5. Race Conditions

### What is a Race Condition?

A **race condition** occurs when the result of a computation depends on the relative timing/ordering of events (e.g., thread scheduling) in an uncontrolled way.

```c
// Two threads both run this:
int x = shared_counter;   // (1) thread A reads 5
                          // (2) thread B reads 5   <-- context switch!
x = x + 1;               // (3) thread A computes 6
                          // (4) thread B computes 6
shared_counter = x;       // (5) thread A writes 6
                          // (6) thread B writes 6  <-- one increment LOST
// Expected: 7, Got: 6
```

### Data Race vs Race Condition

These terms are related but distinct:

| Term | Definition |
|------|------------|
| **Data race** | Two threads access the same memory location concurrently, at least one writes, with no synchronization — **undefined behavior in C/C++** |
| **Race condition** | A bug where correctness depends on thread scheduling — may or may not involve a data race |

You can have a race condition without a data race (e.g., TOCTOU with file locks), and you can have a data race without an observable race condition (luck in scheduling).

### Happens-Before Relationship

The **happens-before** relation (Leslie Lamport, 1978) formally defines when one operation's effects are guaranteed to be visible to another.

Rules:
1. Within a thread, statement A that appears before B: A happens-before B
2. A mutex unlock happens-before a subsequent lock of the same mutex
3. A thread creation happens-before any code in the created thread
4. Happens-before is transitive: if A hb B and B hb C, then A hb C

If there is no happens-before path between a write and a read of the same variable, you have a data race (undefined behavior).

```
Thread 1:            Thread 2:
  x = 1              r = x
  mutex_unlock(m) --> mutex_lock(m)
                      // happens-before guarantees r == 1
```

---

## 6. Synchronization Primitives

### Mutex (Mutual Exclusion Lock)

A mutex ensures only one thread executes a critical section at a time. Contending threads **block** (sleep) until the mutex is available — the OS scheduler parks them.

```c
#include <pthread.h>

pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;

void increment(int *counter) {
    pthread_mutex_lock(&lock);
    (*counter)++;              // critical section
    pthread_mutex_unlock(&lock);
}
```

**Implementation sketch**: The mutex typically uses a futex (Linux fast userspace mutex). If uncontended, a single atomic CAS acquires it in userspace. Only on contention does it syscall into the kernel to sleep.

**Trade-offs**:
- Uncontended: ~20-30 ns (one atomic op + memory fence)
- Contended: context switch overhead (~1-10 µs)
- Not suitable for very short critical sections held for nanoseconds

### Spinlock

A spinlock **busy-waits** in a loop instead of sleeping. The spinning thread keeps checking until the lock becomes free.

```c
typedef struct { int locked; } spinlock_t;

void spin_lock(spinlock_t *sl) {
    while (__sync_lock_test_and_set(&sl->locked, 1)) {
        // spinning: keep trying
        while (sl->locked)
            __asm__ volatile("pause");  // x86 PAUSE: hint to CPU, reduces power
    }
}

void spin_unlock(spinlock_t *sl) {
    __sync_lock_release(&sl->locked);  // atomic store 0 with release semantics
}
```

**Trade-offs**:
- Excellent when critical section is extremely short (< a few hundred ns)
- Wastes CPU cycles while waiting — bad for long waits
- On single-core: spinning forever (the holder can't run)
- Kernel uses spinlocks for interrupt handlers (can't sleep in interrupt context)

### Reader-Writer Lock (rwlock)

Allows multiple concurrent **readers** OR one exclusive **writer**. Optimal when reads dominate.

```c
pthread_rwlock_t rwlock = PTHREAD_RWLOCK_INITIALIZER;

// Reader
pthread_rwlock_rdlock(&rwlock);
// ... read shared data ...
pthread_rwlock_unlock(&rwlock);

// Writer
pthread_rwlock_wrlock(&rwlock);
// ... modify shared data ...
pthread_rwlock_unlock(&rwlock);
```

**Variants**:
- **Writer preference**: new readers blocked when writer is waiting (prevents writer starvation)
- **Reader preference**: writers may starve if readers are continuous
- **Seqlock** (Linux kernel): readers don't block writers; readers detect interference via a sequence counter and retry

**When to use each**:

| Primitive | Use when |
|-----------|----------|
| Mutex | General-purpose; critical section of any length; when in doubt |
| Spinlock | Very short critical section; interrupt context; real-time; few cores |
| rwlock | Read-heavy workload (>90% reads); read path is latency-sensitive |

---

## 7. Compare-and-Swap (CAS)

CAS is the foundation of lock-free programming. It atomically performs:

```
CAS(address, expected, desired):
    if (*address == expected):
        *address = desired
        return true
    else:
        return false
```

### x86 Implementation: LOCK CMPXCHG

```asm
; bool CAS(int *addr, int expected, int desired)
; addr in RDI, expected in ESI, desired in EDX
mov eax, esi          ; EAX = expected
lock cmpxchg [rdi], edx  ; if [rdi]==EAX: [rdi]=EDX, ZF=1; else: EAX=[rdi], ZF=0
sete al               ; return ZF
```

The `LOCK` prefix asserts the bus lock or cache lock protocol for the duration of the instruction, making it atomic across all cores.

### Lock-Free Stack Using CAS

```c
#include <stdatomic.h>
#include <stdlib.h>

typedef struct Node {
    int value;
    struct Node *next;
} Node;

typedef struct {
    _Atomic(Node *) top;
} LockFreeStack;

void push(LockFreeStack *stack, int value) {
    Node *node = malloc(sizeof(Node));
    node->value = value;
    Node *old_top;
    do {
        old_top = atomic_load_explicit(&stack->top, memory_order_relaxed);
        node->next = old_top;
        // CAS: if top == old_top, set top = node
    } while (!atomic_compare_exchange_weak_explicit(
                &stack->top, &old_top, node,
                memory_order_release,   // success: release
                memory_order_relaxed)); // failure: just retry
}

int pop(LockFreeStack *stack, int *out) {
    Node *old_top;
    Node *new_top;
    do {
        old_top = atomic_load_explicit(&stack->top, memory_order_acquire);
        if (old_top == NULL) return 0;  // empty
        new_top = old_top->next;
    } while (!atomic_compare_exchange_weak_explicit(
                &stack->top, &old_top, new_top,
                memory_order_acquire,
                memory_order_relaxed));
    *out = old_top->value;
    free(old_top);   // DANGER: see ABA problem below
    return 1;
}
```

### The ABA Problem

CAS only checks the **value**, not identity. Consider:

```
Thread 1: reads top = A
Thread 1: (preempted)
Thread 2: pops A, pops B, pushes A back (A is reused)
Thread 1: resumes, CAS sees top == A (matches!), succeeds
           but the stack is now WRONG — B is gone, but thread 1
           thinks nothing changed since it read A
```

**Solutions**:
1. **Tagged pointers**: Pack a counter into the unused bits of the pointer. Each modification increments the counter. CAS checks both pointer and counter.
2. **Hazard pointers**: Threads publish pointers they are about to dereference; reclamation deferred until no hazard pointer references the node.
3. **Epoch-based reclamation**: Defer freeing to after all threads have passed through a quiescent state.

```c
// Tagged pointer approach (using 128-bit CAS / DWCAS on x86)
typedef struct {
    Node *ptr;
    uintptr_t tag;
} TaggedPtr;

// On x86-64: use LOCK CMPXCHG16B for 128-bit atomic CAS
```

---

## 8. Memory Ordering

### Why Hardware Reorders Memory

Modern CPUs and compilers reorder memory operations for performance:

- **Store buffer**: writes go into a buffer before committing to cache — other cores don't see them immediately
- **Load reordering**: out-of-order CPUs may issue loads early
- **Compiler reordering**: the compiler may reorder stores/loads across sequence points

x86 has a **relatively strong** memory model (Total Store Order — TSO): stores to the same location are seen in order; stores may be delayed but never reordered with each other. ARM has a **weaker** model: both load and store reordering permitted.

```
Thread 1:        Thread 2:
x = 1;           y = 1;
r1 = y;          r2 = x;

// On ARM without barriers, BOTH r1==0 and r2==0 is possible
// because each thread's stores can be reordered past its loads
```

### C++11 Memory Order

`std::atomic<T>` operations accept a `memory_order` parameter:

| Order | Description |
|-------|-------------|
| `memory_order_relaxed` | No ordering constraints; only atomicity guaranteed |
| `memory_order_acquire` | No loads/stores in this thread can move BEFORE this load |
| `memory_order_release` | No loads/stores in this thread can move AFTER this store |
| `memory_order_acq_rel` | Both acquire and release (for read-modify-write) |
| `memory_order_seq_cst` | Total sequential consistency; strongest; most expensive |

```cpp
#include <atomic>
#include <thread>

std::atomic<int> data{0};
std::atomic<bool> ready{false};

// Producer thread
void producer() {
    data.store(42, std::memory_order_relaxed);   // (1)
    ready.store(true, std::memory_order_release); // (2) release: (1) cannot move after (2)
}

// Consumer thread
void consumer() {
    while (!ready.load(std::memory_order_acquire)) {} // (3) acquire: (4) cannot move before (3)
    assert(data.load(std::memory_order_relaxed) == 42); // (4) guaranteed to see 42
}
```

The release-acquire pair establishes a synchronizes-with relationship: everything before the release store is visible after a matching acquire load.

### Memory Fences (Barriers)

Explicit fences force ordering without being attached to a specific atomic operation:

```cpp
std::atomic_thread_fence(std::memory_order_release);  // StoreStore + LoadStore barrier
std::atomic_thread_fence(std::memory_order_acquire);  // LoadLoad + LoadStore barrier
std::atomic_thread_fence(std::memory_order_seq_cst);  // Full fence (MFENCE on x86)
```

On x86, `seq_cst` stores emit an `MFENCE` or use `LOCK XCHG`. On ARM, a `DMB ISH` (data memory barrier, inner shareable) is needed.

---

## 9. Lock-Free and Wait-Free Data Structures

### Definitions

| Term | Definition | Progress Guarantee |
|------|------------|--------------------|
| **Blocking** | A thread can delay others indefinitely (mutex) | None |
| **Lock-free** | At least one thread makes progress in finite steps | System-wide |
| **Wait-free** | Every thread completes its operation in bounded steps | Per-thread |

Wait-free is strictly stronger than lock-free. Wait-free structures are rare and complex to implement.

### Michael-Scott Queue (Lock-Free FIFO)

The classic lock-free queue by Maged Michael and Michael Scott (1996). Uses two CAS operations: one for the tail (enqueue) and one for the head (dequeue).

```c
typedef struct Node {
    int value;
    _Atomic(struct Node *) next;
} MSNode;

typedef struct {
    _Atomic(MSNode *) head;
    _Atomic(MSNode *) tail;
} MSQueue;

void ms_init(MSQueue *q) {
    MSNode *sentinel = calloc(1, sizeof(MSNode));  // dummy node
    atomic_store(&q->head, sentinel);
    atomic_store(&q->tail, sentinel);
}

void ms_enqueue(MSQueue *q, int value) {
    MSNode *node = malloc(sizeof(MSNode));
    node->value = value;
    atomic_store(&node->next, NULL);

    MSNode *tail, *next;
    while (1) {
        tail = atomic_load_explicit(&q->tail, memory_order_acquire);
        next = atomic_load_explicit(&tail->next, memory_order_acquire);
        if (tail == atomic_load(&q->tail)) {          // tail still valid?
            if (next == NULL) {
                // Try to link new node
                if (atomic_compare_exchange_weak(&tail->next, &next, node)) {
                    // Try to swing tail (can fail; another thread will fix it)
                    atomic_compare_exchange_weak(&q->tail, &tail, node);
                    return;
                }
            } else {
                // Tail is lagging; advance it
                atomic_compare_exchange_weak(&q->tail, &tail, next);
            }
        }
    }
}
```

**Key insight**: The MS queue tolerates a "lagging tail" — if a thread is preempted after linking the node but before updating tail, another thread will fix it. This is what makes it lock-free (not wait-free): one slow thread can force others to help it.

### Hazard Pointers

Safe memory reclamation for lock-free structures. Each thread announces the pointer it is about to dereference in a globally-visible "hazard pointer slot." Before freeing a node, the freeing thread checks all hazard slots.

```
Thread 1 hazard pointer:  [  nullptr  ]
Thread 2 hazard pointer:  [  Node *A  ]  <-- "I am reading A, don't free it"

Before free(A): scan all hazard slots.
If any slot contains A: defer freeing.
Otherwise: safe to free.
```

Overhead: O(N) scan per reclamation (N = number of threads). Amortized over batches.

---

## 10. Amdahl's Law in Practice

Amdahl's law gives a theoretical maximum speedup:

```
Speedup(N) = 1 / (S + (1 - S) / N)

Where:
  S = fraction of work that is serial
  N = number of processors
```

As N → ∞, Speedup → 1/S. With 5% serial code, maximum speedup is 20x regardless of core count.

### Real-World Overheads

In practice, the "serial fraction" includes hidden costs:

**1. Synchronization overhead**
```
// This loop is "parallel" but each iteration contends on the same cache line
#pragma omp parallel for
for (int i = 0; i < N; i++) {
    #pragma omp atomic
    global_sum += a[i];  // serialized by hardware — effectively 1 thread
}
// Fix: use reduction clause instead
```

**2. Cache coherency traffic (false sharing)**
```c
// BAD: each thread writes to adjacent elements — same cache line!
int counters[NUM_THREADS];  // all in one 64-byte cache line

void thread_fn(int tid) {
    for (int i = 0; i < 1000000; i++)
        counters[tid]++;  // MESI protocol: invalidates line in all other caches
}

// GOOD: pad to separate cache lines
typedef struct { int value; char pad[60]; } PaddedCounter;
PaddedCounter counters[NUM_THREADS];
```

**3. Load imbalance**
```
Thread 0: [===================] 100ms
Thread 1: [===]                  30ms   <- idle 70ms
Thread 2: [========]             50ms   <- idle 50ms
Total wall time = 100ms (limited by slowest thread)
```

**4. Synchronization barriers**
Every `#pragma omp parallel for` has an implicit barrier at the end. All threads wait for the slowest one.

### Gustafson's Law

An alternative view: as we get more processors, we solve **larger problems** in the same time. The serial fraction shrinks with problem size. This is why parallelism is still useful despite Amdahl's limits — we scale the problem, not just the speed.

---

## 11. SIMD Programming

### SSE/AVX Intrinsics

Intel's intrinsics API maps directly to SIMD instructions:

```
Naming: _mm<width>_<operation>_<type>
  width: 128 (SSE), 256 (AVX), 512 (AVX-512)
  type:  ps (float), pd (double), epi32 (int32), epi8 (int8), ...
```

```c
#include <immintrin.h>  // includes all SSE/AVX headers

// Add two arrays of floats using AVX (8 floats at a time)
void add_arrays_avx(float *a, float *b, float *c, int n) {
    int i = 0;
    for (; i <= n - 8; i += 8) {
        __m256 va = _mm256_loadu_ps(&a[i]);   // unaligned load, 8 floats
        __m256 vb = _mm256_loadu_ps(&b[i]);
        __m256 vc = _mm256_add_ps(va, vb);    // 8 additions in 1 instruction
        _mm256_storeu_ps(&c[i], vc);
    }
    // Handle remainder
    for (; i < n; i++) c[i] = a[i] + b[i];
}
```

### Dot Product with SSE4

```c
float dot_product_sse(float *a, float *b, int n) {
    __m128 sum = _mm_setzero_ps();
    int i = 0;
    for (; i <= n - 4; i += 4) {
        __m128 va = _mm_loadu_ps(&a[i]);
        __m128 vb = _mm_loadu_ps(&b[i]);
        sum = _mm_add_ps(sum, _mm_mul_ps(va, vb));  // FMA would be: _mm_fmadd_ps
    }
    // Horizontal sum: add all 4 lanes
    sum = _mm_hadd_ps(sum, sum);
    sum = _mm_hadd_ps(sum, sum);
    float result = _mm_cvtss_f32(sum);
    // Scalar remainder
    for (; i < n; i++) result += a[i] * b[i];
    return result;
}
```

### Auto-Vectorization

Modern compilers auto-vectorize when conditions are met:

```c
// GCC/Clang will vectorize this with -O2 -march=native
void scale(float *arr, float scalar, int n) {
    for (int i = 0; i < n; i++)
        arr[i] *= scalar;
}
```

Help the compiler:
- Use `-fopt-info-vec` to see what was/wasn't vectorized
- Avoid pointer aliasing: use `restrict` keyword
- Ensure loop body is simple (no function calls, no branches)
- Align data to 32-byte boundaries for AVX

```c
// Aligned allocation
float *arr = (float *)aligned_alloc(32, n * sizeof(float));

// Tell compiler pointers don't alias
void add(float * restrict a, float * restrict b, float * restrict c, int n) {
    for (int i = 0; i < n; i++) c[i] = a[i] + b[i];
}
```

### NEON on ARM

ARM's SIMD extension. Common on mobile CPUs (Cortex-A series) and Apple Silicon.

```c
#include <arm_neon.h>

void add_arrays_neon(float *a, float *b, float *c, int n) {
    int i = 0;
    for (; i <= n - 4; i += 4) {
        float32x4_t va = vld1q_f32(&a[i]);   // load 4 floats
        float32x4_t vb = vld1q_f32(&b[i]);
        float32x4_t vc = vaddq_f32(va, vb);  // add
        vst1q_f32(&c[i], vc);                 // store
    }
    for (; i < n; i++) c[i] = a[i] + b[i];
}
```

---

## 12. Thread Pool Implementation

A thread pool amortizes thread creation/destruction cost by keeping threads alive and feeding them work from a queue.

```c
#include <pthread.h>
#include <stdlib.h>
#include <string.h>

#define MAX_QUEUE 256

typedef void (*task_fn)(void *arg);

typedef struct {
    task_fn fn;
    void   *arg;
} Task;

typedef struct {
    pthread_t       *threads;
    int              num_threads;

    Task             queue[MAX_QUEUE];
    int              q_head, q_tail, q_size;

    pthread_mutex_t  lock;
    pthread_cond_t   not_empty;
    pthread_cond_t   not_full;
    int              shutdown;
} ThreadPool;

static void *worker(void *arg) {
    ThreadPool *pool = (ThreadPool *)arg;
    while (1) {
        pthread_mutex_lock(&pool->lock);

        while (pool->q_size == 0 && !pool->shutdown)
            pthread_cond_wait(&pool->not_empty, &pool->lock);

        if (pool->shutdown && pool->q_size == 0) {
            pthread_mutex_unlock(&pool->lock);
            return NULL;
        }

        Task t = pool->queue[pool->q_head];
        pool->q_head = (pool->q_head + 1) % MAX_QUEUE;
        pool->q_size--;
        pthread_cond_signal(&pool->not_full);
        pthread_mutex_unlock(&pool->lock);

        t.fn(t.arg);  // execute task outside the lock
    }
}

ThreadPool *pool_create(int num_threads) {
    ThreadPool *pool = calloc(1, sizeof(ThreadPool));
    pool->num_threads = num_threads;
    pool->threads = malloc(num_threads * sizeof(pthread_t));
    pthread_mutex_init(&pool->lock, NULL);
    pthread_cond_init(&pool->not_empty, NULL);
    pthread_cond_init(&pool->not_full, NULL);

    for (int i = 0; i < num_threads; i++)
        pthread_create(&pool->threads[i], NULL, worker, pool);
    return pool;
}

void pool_submit(ThreadPool *pool, task_fn fn, void *arg) {
    pthread_mutex_lock(&pool->lock);
    while (pool->q_size == MAX_QUEUE)
        pthread_cond_wait(&pool->not_full, &pool->lock);

    pool->queue[pool->q_tail] = (Task){fn, arg};
    pool->q_tail = (pool->q_tail + 1) % MAX_QUEUE;
    pool->q_size++;
    pthread_cond_signal(&pool->not_empty);
    pthread_mutex_unlock(&pool->lock);
}

void pool_destroy(ThreadPool *pool) {
    pthread_mutex_lock(&pool->lock);
    pool->shutdown = 1;
    pthread_cond_broadcast(&pool->not_empty);
    pthread_mutex_unlock(&pool->lock);

    for (int i = 0; i < pool->num_threads; i++)
        pthread_join(pool->threads[i], NULL);

    pthread_mutex_destroy(&pool->lock);
    pthread_cond_destroy(&pool->not_empty);
    pthread_cond_destroy(&pool->not_full);
    free(pool->threads);
    free(pool);
}
```

---

## 13. Producer-Consumer Pattern

### Correct Implementation with Condition Variables

The classic two-condition-variable approach:

```c
#define BUF_SIZE 16

typedef struct {
    int      buf[BUF_SIZE];
    int      head, tail, count;
    pthread_mutex_t lock;
    pthread_cond_t  not_full;
    pthread_cond_t  not_empty;
} RingBuffer;

void rb_init(RingBuffer *rb) {
    rb->head = rb->tail = rb->count = 0;
    pthread_mutex_init(&rb->lock, NULL);
    pthread_cond_init(&rb->not_full, NULL);
    pthread_cond_init(&rb->not_empty, NULL);
}

void rb_push(RingBuffer *rb, int value) {
    pthread_mutex_lock(&rb->lock);
    while (rb->count == BUF_SIZE)          // ALWAYS while, never if
        pthread_cond_wait(&rb->not_full, &rb->lock);  // atomically releases lock
    rb->buf[rb->tail] = value;
    rb->tail = (rb->tail + 1) % BUF_SIZE;
    rb->count++;
    pthread_cond_signal(&rb->not_empty);   // wake one consumer
    pthread_mutex_unlock(&rb->lock);
}

int rb_pop(RingBuffer *rb) {
    pthread_mutex_lock(&rb->lock);
    while (rb->count == 0)
        pthread_cond_wait(&rb->not_empty, &rb->lock);
    int value = rb->buf[rb->head];
    rb->head = (rb->head + 1) % BUF_SIZE;
    rb->count--;
    pthread_cond_signal(&rb->not_full);    // wake one producer
    pthread_mutex_unlock(&rb->lock);
    return value;
}
```

**Critical rule**: Always use `while` (not `if`) when waiting on a condition variable. Spurious wakeups are permitted by POSIX, and a signal may be consumed by another thread (stolen wakeup).

### Lock-Free Ring Buffer (Single Producer, Single Consumer)

When there is exactly one producer and one consumer, no locking is needed due to the happens-before guarantees of sequential per-thread accesses:

```c
#include <stdatomic.h>

#define SPSC_SIZE 1024  // must be power of 2
#define SPSC_MASK (SPSC_SIZE - 1)

typedef struct {
    int buf[SPSC_SIZE];
    _Atomic int head;  // written by consumer only
    _Atomic int tail;  // written by producer only
} SPSCQueue;

int spsc_push(SPSCQueue *q, int val) {
    int tail = atomic_load_explicit(&q->tail, memory_order_relaxed);
    int next_tail = (tail + 1) & SPSC_MASK;
    if (next_tail == atomic_load_explicit(&q->head, memory_order_acquire))
        return 0;  // full
    q->buf[tail] = val;
    atomic_store_explicit(&q->tail, next_tail, memory_order_release);
    return 1;
}

int spsc_pop(SPSCQueue *q, int *val) {
    int head = atomic_load_explicit(&q->head, memory_order_relaxed);
    if (head == atomic_load_explicit(&q->tail, memory_order_acquire))
        return 0;  // empty
    *val = q->buf[head];
    atomic_store_explicit(&q->head, (head + 1) & SPSC_MASK, memory_order_release);
    return 1;
}
```

This SPSC queue requires no mutexes and no CAS — extremely fast (sub-nanosecond overhead).

---

## 14. Work Stealing Schedulers

### The Problem with Static Assignment

In a thread pool, work assigned to a busy thread sits idle in that thread's queue while other threads starve:

```
Thread 0 queue: [task][task][task][task]   <- overloaded
Thread 1 queue: [task]
Thread 2 queue: []                         <- idle, no work
Thread 3 queue: []                         <- idle, no work
```

### Work Stealing (Cilk, TBB, Java Fork/Join)

Each thread has its own **deque** (double-ended queue). The thread pops from its **own bottom** (LIFO). Idle threads steal from the **top** of another thread's deque (FIFO).

```
Thread 0 deque (bottom is right):   [oldest | ... | newest]
                                      ^                  ^
                                  thieves steal        owner pushes
                                  from top (FIFO)      and pops here (LIFO)
```

**Why LIFO for local, FIFO for stolen?**
- Local LIFO (stack-like) maximizes cache reuse — recently pushed tasks share cache with parent
- Stolen FIFO takes the oldest (largest) tasks, maximizing the amount of parallel work in the stolen chunk

**Idempotent work stealing** (Chase-Lev deque): uses a single CAS only when a steal races with a local pop. The common case (push/pop by owner) is CAS-free.

### Intel TBB Task Scheduler

TBB exposes work stealing transparently:

```cpp
#include <tbb/parallel_for.h>
#include <tbb/blocked_range.h>

// TBB automatically partitions and steals
tbb::parallel_for(tbb::blocked_range<int>(0, N),
    [&](const tbb::blocked_range<int>& r) {
        for (int i = r.begin(); i < r.end(); i++)
            process(a[i]);
    }
);
```

TBB's task_arena and task_group provide fine-grained control. The scheduler uses a "continuation stealing" variant where the continuation (code after a parallel call) is stolen, not the spawned task.

---

## 15. Exercises

### Easy

1. Write an OpenMP program that computes the sum of an array using `reduction`. Verify the result matches the serial version.

2. Add a `#pragma omp atomic` to protect a counter incremented in a parallel loop. Then benchmark it against `reduction` — which is faster and why?

3. Implement a simple mutex using a `_Atomic int` and CAS in C11. Test it with 4 threads each incrementing a counter 1,000,000 times.

4. What does the following code print, and why is it a race condition?
   ```c
   int x = 0;
   #pragma omp parallel num_threads(2)
   { x++; }
   printf("%d\n", x);
   ```

### Medium

5. Implement a correct producer-consumer ring buffer with the following constraints: multiple producers, multiple consumers, capacity 64, blocks when full/empty. Test with 4 producers and 4 consumers.

6. Implement the lock-free stack from Section 7 and add the tagged-pointer ABA fix. Use 16-byte CAS (CMPXCHG16B on x86 via `__int128` or `__sync_bool_compare_and_swap_16`).

7. Write a function that computes the element-wise maximum of two float arrays using AVX intrinsics (`_mm256_max_ps`). Handle non-multiple-of-8 lengths.

8. Implement a simple spinlock using C11 atomics. Demonstrate the PAUSE instruction hint on x86. Benchmark against `pthread_mutex_t` for critical sections of 10ns vs 1ms duration.

9. Write an SPSC ring buffer and benchmark it against the mutex-based ring buffer. Measure latency and throughput with ping-pong messages between two threads.

### Hard

10. Implement the Michael-Scott lock-free queue with epoch-based reclamation (no hazard pointers). Threads announce their epoch; freeing deferred until all threads have advanced.

11. Build a work-stealing thread pool where each thread has its own Chase-Lev deque. Benchmark with a recursive Fibonacci computation (task tree) against a global-queue thread pool.

12. Implement a seqlock (sequence lock) in C11: writers increment a sequence number before and after writing; readers spin until they see an even sequence number and get the same value before and after reading. Verify correctness under TSAN.

13. Analyze false sharing: create a benchmark with an array of counters where threads write to neighboring elements. Measure the slowdown. Then fix it with padding and measure the speedup. Plot throughput vs. number of threads.

---

## 16. Key Takeaways

- **Parallelism is a hierarchy**: bit-level, ILP, SIMD, thread, task. Different tools apply at each level.

- **Flynn's taxonomy**: SIMD is the most impactful for data-parallel workloads (think ML, graphics). MIMD dominates multi-core.

- **Data races are undefined behavior** in C/C++. Use `_Atomic` or `std::atomic`. A race condition is a logical bug; a data race is UB at the language level.

- **The happens-before relation** is the formal foundation of memory model reasoning. If no happens-before path exists between a write and read, you have UB.

- **Mutex for general use; spinlock for very short critical sections; rwlock when reads dominate.** The correct choice depends on critical section duration and contention level.

- **CAS is the atomic primitive** underlying all lock-free data structures. The ABA problem is real — use tagged pointers or hazard pointers.

- **Memory ordering is not free**: `seq_cst` emits MFENCE on x86 which can cost 30-100 cycles. Use the weakest ordering that is correct.

- **Lock-free ≠ fast**. Lock-free data structures reduce contention under high thread counts but add complexity. Profile before optimizing.

- **Amdahl's law caps parallel speedup**: 5% serial work → max 20x speedup. False sharing and synchronization inflate the effective serial fraction.

- **SIMD gives free throughput**: AVX2 can process 8 floats per instruction. Auto-vectorization works; manual intrinsics give you control. Alignment and aliasing matter.

- **Work stealing** is the practical answer to load imbalance: steal old, large tasks (FIFO) from the top, work on new local tasks (LIFO) from the bottom.

- **Always use `while` not `if` with condition variables**. Spurious wakeups exist. Test the condition in the loop.

---

## References

- *The Art of Multiprocessor Programming* — Herlihy & Shavit (the standard textbook)
- *Is Parallel Programming Hard?* — Paul McKenney (free PDF, Linux kernel perspective)
- *A Primer on Memory Consistency and Cache Coherence* — Sorin, Hill, Wood
- *C++ Concurrency in Action* — Anthony Williams
- Intel Intrinsics Guide: https://www.intel.com/content/www/us/en/docs/intrinsics-guide/
- GCC OpenMP documentation: https://gcc.gnu.org/onlinedocs/libgomp/
- Michael & Scott 1996 paper: "Simple, Fast, and Practical Non-Blocking and Blocking Concurrent Queue Algorithms"
