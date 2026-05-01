# Hardware Security: Side-Channel Attacks, Speculative Execution, and Physical Vulnerabilities

> A production-grade deep-dive into the attack surface of modern CPUs and hardware platforms.
> Covers the full spectrum from microarchitectural side-channels to physical fault injection.

---

## Table of Contents

1. [Side-Channel Attacks Overview](#1-side-channel-attacks-overview)
2. [Spectre (CVE-2017-5753)](#2-spectre-cve-2017-5753)
3. [Meltdown (CVE-2017-5754)](#3-meltdown-cve-2017-5754)
4. [Spectre Variant 2 (CVE-2017-5715) and Retpoline](#4-spectre-variant-2-cve-2017-5715-and-retpoline)
5. [Flush+Reload Cache Attack](#5-flushreload-cache-attack)
6. [Rowhammer](#6-rowhammer)
7. [Speculative Store Bypass (SSB / Spectre-v4)](#7-speculative-store-bypass-ssb--spectre-v4)
8. [Transient Execution Attacks: MDS, TAA, LVI](#8-transient-execution-attacks-mds-taa-lvi)
9. [Hardware Mitigations](#9-hardware-mitigations)
10. [Software Mitigations](#10-software-mitigations)
11. [Trusted Execution Environments](#11-trusted-execution-environments)
12. [Physical Attacks](#12-physical-attacks)
13. [Secure Boot Chain](#13-secure-boot-chain)
14. [Exercises](#14-exercises)
15. [Threat Modeling Questions](#15-threat-modeling-questions)
16. [References](#16-references)

---

## 1. Side-Channel Attacks Overview

A **side-channel attack** extracts secret information not by breaking the algorithm directly, but by observing physical or microarchitectural *side effects* of computation: time taken, power consumed, electromagnetic radiation emitted, or acoustic noise produced.

### 1.1 Timing Attacks

The processor's execution time depends on the data it processes. A naive RSA implementation that uses square-and-multiply with a conditional branch on each key bit leaks the key one bit at a time because multiplications take longer than squarings.

```
Secret key bit = 0:  square only            ~100 ns
Secret key bit = 1:  square + multiply      ~180 ns
```

Paul Kocher published the first practical timing attack on RSA in 1996. The attacker measures thousands of decryption times and applies statistical analysis to recover the private key.

**Classic targets:**
- RSA/ECC private key operations
- AES S-box table lookups (cache-timing, see below)
- Password comparison (early exit on first mismatch — `strcmp` style)
- SSL/TLS Lucky-13 (HMAC padding oracle via timing)

### 1.2 Power Analysis

CPUs and embedded devices draw current proportional to the number of bits switching in the data path. CMOS gates dissipate dynamic power P = alpha * C * V^2 * f, where alpha is the switching activity.

**Simple Power Analysis (SPA):** one trace reveals control flow directly. If the power trace has a visible extra operation during a key-bit=1 moment, the entire key is read off a single trace.

**Differential Power Analysis (DPA):** statistical attack over thousands of traces. The attacker guesses one key byte at a time, partitions traces by a predicted intermediate value, and takes the difference of means. Only the correct key guess produces a non-zero peak.

```
Attacker strategy (DPA):
  For each key byte guess k in 0..255:
    For each trace t:
      compute predicted_intermediate = SBox[plaintext_byte XOR k]
      assign trace to set D0 or D1 based on bit b of predicted_intermediate
    delta[k] = mean(D1 traces) - mean(D0 traces)
  Correct k produces a large delta spike at the correct time sample
```

**Countermeasure:** masking (randomize all intermediate values with a random mask M; compute on masked values), hiding (inject random dummy operations, randomize clock).

### 1.3 Electromagnetic (EM) Emanation

Every switching transistor radiates EM radiation. A near-field probe placed millimeters from an IC can capture these emissions with better signal-to-noise than power analysis because the probe can be positioned directly over the target functional block (e.g., the AES core).

EM attacks require physical proximity but can bypass power-level countermeasures that do not also address EM (decoupling capacitors reduce power side-channel but not necessarily EM).

**TEMPEST:** classified US government standard (NSA) for emanation security. Commercial equivalent: EMSEC. Faraday cages, shielded cables, and distance-based controls are hardware-level defenses.

### 1.4 Cache Side-Channels

Modern CPUs have multi-level caches (L1 ~4 cycles, L2 ~12 cycles, L3 ~40 cycles, DRAM ~200 cycles). An attacker process sharing a CPU or a cache set with a victim process can measure which cache lines the victim accessed by timing its own accesses to those lines.

**Access pattern leaks secrets because:**
- AES: table lookup address = index derived from (plaintext XOR key), so the cache line accessed reveals (plaintext XOR key)
- RSA: branch pattern during exponentiation reveals key bits
- General: any secret-dependent memory access is observable

Cache side-channel families:
- **Flush+Reload** (shared memory, cross-process, cross-VM)
- **Prime+Probe** (no shared memory required, works across VMs)
- **Evict+Time** (timing a victim operation after cache eviction)
- **Flush+Flush** (uses the flush instruction latency itself as the oracle)

---

## 2. Spectre (CVE-2017-5753)

### 2.1 Background: Speculative Execution

Modern CPUs execute instructions speculatively beyond branches before the branch outcome is known. This is fundamental to achieving high IPC: a branch may stall the pipeline for 15–20 cycles if the CPU waits. Instead, the branch predictor guesses the direction, and the CPU continues executing along the predicted path.

**If the prediction is wrong:** all architectural state changes from the mispredicted path are squashed. Registers are restored. Stores are cancelled. The CPU acts as if those instructions never ran.

**What is NOT undone:** microarchitectural state — specifically, the cache. Lines loaded during speculative execution remain in the cache.

### 2.2 Branch Predictor Poisoning

The branch predictor is a shared microarchitectural resource. An attacker process can train the branch predictor to expect a particular branch direction by running the same virtual address pattern millions of times:

```
Attacker code (runs first):
  for (i = 0; i < 1000000; i++) {
      // execute array1_size check with valid index
      // this trains the predictor: "branch at addr X → taken"
  }

Victim code (runs after):
  if (x < array1_size) {        // <-- predictor says TAKEN, even when x is out of bounds
      y = array2[array1[x] * 512];
  }
```

### 2.3 Variant 1: Bounds Check Bypass — Step by Step

**Vulnerable C pattern:**

```c
// array1 is accessible user memory, size array1_size
// array2 is a 256*512 = 131072 byte probe array
// secret is kernel memory the attacker cannot access directly

uint8_t array1[16];
uint8_t array2[256 * 512];
size_t  array1_size = 16;
uint8_t *secret = (uint8_t*)KERNEL_SECRET_ADDR;

void victim_function(size_t x) {
    // Bounds check — should prevent out-of-bounds access
    if (x < array1_size) {
        // array1[x] is used as an index into array2
        // This is a "gadget": a code fragment usable by the attacker
        uint8_t val = array1[x];          // Step A
        uint8_t dummy = array2[val * 512]; // Step B
    }
}
```

**Step-by-step attack:**

```
Phase 1: Mistrain the branch predictor
  - Call victim_function() many times with x < array1_size (valid index)
  - Branch predictor learns: "the if-branch is always taken"

Phase 2: Flush array1_size from cache
  - attacker calls: _mm_clflush(&array1_size)
  - Now the bounds check must fetch array1_size from DRAM (~200 cycles)
  - During those 200 cycles, the CPU speculates past the branch

Phase 3: Call victim_function(x = SECRET_OFFSET)
  - x is crafted so that array1[x] reads a secret byte
  - SECRET_OFFSET = (secret - array1)  [can be negative / huge]
  - CPU speculatively executes both steps A and B
  - Step A: loads secret_byte from kernel address (speculatively — no access check)
  - Step B: loads array2[secret_byte * 512] into cache
  - Branch resolves FALSE (x >= array1_size), speculative results squashed
  - But array2[secret_byte * 512] remains in cache!

Phase 4: Flush+Reload to recover secret_byte
  - Attacker times access to array2[0*512], array2[1*512], ..., array2[255*512]
  - One access will be fast (cache hit): the index is secret_byte
  - Repeat for next byte of secret
```

**Timing oracle:**

```c
// Flush+Reload measurement
for (int i = 0; i < 256; i++) {
    volatile uint8_t *addr = &array2[i * 512];
    uint64_t t0 = rdtsc();
    uint8_t  v  = *addr;      // access
    uint64_t t1 = rdtsc();
    if (t1 - t0 < CACHE_HIT_THRESHOLD) {  // ~80 cycles on x86
        printf("Cache hit at index %d: secret byte = 0x%02x\n", i, i);
    }
}
```

**Why 512-byte stride?** Cache lines are 64 bytes. A 64-byte stride would cause adjacent entries to share cache lines, corrupting the oracle. 512 bytes (8 cache lines apart) ensures each probe index occupies a unique cache line.

### 2.4 Real-World Impact

Variant 1 can be exploited by:
- JavaScript running in a browser (cross-origin memory leak before mitigations)
- A malicious VM guest reading host kernel memory
- A user process reading kernel address space
- A process reading another process's memory through shared kernel gadgets

**Performance impact of mitigations:** 5–30% for syscall-heavy workloads due to KPTI (see section 10). Variant 1 requires masking/lfence insertion in every potentially affected code path.

---

## 3. Meltdown (CVE-2017-5754)

### 3.1 Out-of-Order Execution and Privilege Checks

On pre-mitigation Intel processors, out-of-order execution proceeds before privilege checks complete. When a user-space instruction accesses a kernel address, the CPU raises a fault — but only *after* the out-of-order window may have already used the loaded value in dependent instructions.

```
Timeline on vulnerable Intel CPU:

Cycle 1:   Load instruction issued: MOV RAX, [kernel_address]
Cycle 2:   Load executes out-of-order (before fault check completes)
Cycle 3:   Dependent instruction executes using the loaded value:
               MOV RBX, [user_array + RAX * 512]  <-- cache side-effect!
Cycle 4:   Permission fault detected, exception raised
Cycle 5:   All architectural state squashed (RAX, RBX restored)
           But user_array[secret_byte * 512] is now in cache!
```

### 3.2 Meltdown Attack Code (Simplified)

```c
// Signal handler catches the segfault
signal(SIGSEGV, segfault_handler);

// Flush probe array
for (int i = 0; i < 256; i++)
    _mm_clflush(&probe_array[i * 512]);

// Attempt to read kernel memory out-of-order
// This will fault, but speculatively the value reaches the cache
if (setjmp(env) == 0) {
    // This faults, but out-of-order execution has already
    // loaded the value and touched probe_array
    uint8_t secret = *(uint8_t*)KERNEL_VIRTUAL_ADDRESS;
    probe_array[secret * 512] += 1;  // speculatively executed
}

// Reload phase: determine which cache line was loaded
uint8_t recovered = flush_reload(probe_array);
```

### 3.3 Key Difference from Spectre

| Property               | Meltdown                          | Spectre                             |
|------------------------|-----------------------------------|-------------------------------------|
| Root cause             | Out-of-order execution past fault | Speculative execution past branch   |
| Crossing boundary      | User → Kernel                     | Victim's own code gadget used       |
| Requires gadget        | No (direct read)                  | Yes (needs existing code pattern)   |
| Affects AMD?           | No (AMD checks before OoO load)   | Yes                                 |
| Affects ARM?           | Some cores                        | Yes                                 |
| Primary mitigation     | KPTI                              | Spectre-v1: lfence, masking         |

### 3.4 KPTI (Kernel Page Table Isolation)

**KPTI** maintains two separate page table hierarchies:
- **User page tables:** contain only user-space mappings. Kernel is completely absent (no mappings at all, not just marked non-accessible)
- **Kernel page tables:** full mapping used only while in kernel mode

```
Before KPTI:                    After KPTI:
+-------------------+           User CR3:          Kernel CR3:
| Kernel (mapped,   |           +-------------+    +-------------+
|   but protected)  |           | User space  |    | User space  |
+-------------------+   --->    +-------------+    +-------------+
| User space        |           | (no kernel) |    | Kernel      |
+-------------------+           +-------------+    +-------------+

Syscall path: switch CR3 (TLB flush), enter kernel
Return path:  switch CR3 back (TLB flush), return to user
```

**Performance cost:** Every syscall, interrupt, and exception requires a CR3 switch plus a TLB flush (or PCID-based partial TLB tagging). Benchmarks on Linux:

| Workload               | KPTI overhead |
|------------------------|---------------|
| Syscall microbenchmark | 30–40%        |
| Database (PostgreSQL)  | 5–17%         |
| NGINX (web server)     | 3–5%          |
| Compute-bound (SPEC)   | ~0%           |

Intel added PCID (Process Context Identifiers) support in KPTI to avoid full TLB flushes, reducing overhead to 2–7% on PCID-capable hardware.

---

## 4. Spectre Variant 2 (CVE-2017-5715) and Retpoline

### 4.1 Indirect Branch Poisoning

Variant 2 attacks the **Branch Target Buffer (BTB)** — the predictor for indirect branches (`jmp rax`, `call rbx`, virtual dispatch). The BTB is indexed by branch address and stores the predicted target.

An attacker can inject a poisoned BTB entry for an indirect branch in the victim's address space, causing the victim to speculatively execute at an attacker-controlled target — a code gadget that leaks data via the cache.

```
Attacker:
  1. Identify an indirect branch in victim at virtual address V_br
  2. Execute a branch from an address that aliases V_br in the BTB
     (same lower bits of VA on most hardware)
  3. Target that branch to point to a disclosure gadget G

Victim (now branches speculatively to G):
  4. Speculatively executes G, which reads secret and touches cache
  5. Branch resolves to actual target T, but cache side-effect remains
  6. Attacker reads secret via Flush+Reload
```

### 4.2 Retpoline Mitigation

**Retpoline** (Return Trampoline) was introduced by Google as a software mitigation. The key insight: the **Return Stack Buffer (RSB)** is a separate predictor for `RET` instructions, managed per-thread, and not cross-process poisonable in the same way as the BTB.

**Idea:** replace every indirect branch/call with a sequence that uses a RET to dispatch, so the BTB is never consulted — instead the RSB is used, which is loaded with a known safe address.

**Retpoline sequence (x86-64):**

```asm
; Replace:  JMP RAX  (indirect, uses BTB)
; With:

    call    set_up_target
capture_ret:
    ; This is the speculation trap:
    ; The RSB predicts RET returns here, so CPU speculatively
    ; executes an infinite loop of pauses — harmless!
    pause
    lfence
    jmp     capture_ret

set_up_target:
    ; Overwrite the return address on the stack with actual target
    mov     [rsp], rax   ; rax = real jump target
    ret                  ; RET uses RSB → speculates to capture_ret (safe)
                         ; RET actually jumps to rax (actual target)
```

**Why it works:**
- `CALL set_up_target` pushes `capture_ret` onto the RSB
- `RET` consumes the RSB entry → speculative execution goes to `capture_ret`
- At `capture_ret`: CPU enters PAUSE+LFENCE loop → no useful speculation
- Actual execution: RET jumps to `rax` (the real target), BTB prediction never used

**Performance cost of retpoline:** 2–15% on indirect-branch-heavy code (virtual dispatch in C++, interpreted languages, kernel indirect calls).

### 4.3 IBRS/IBPB/STIBP

Hardware mitigations introduced via microcode updates:

| Feature | Description |
|---------|-------------|
| **IBRS** (Indirect Branch Restricted Speculation) | Prevents indirect branch speculation from crossing privilege boundaries. Ring 3 cannot poison Ring 0's branch predictor. Performance: 2–8% overhead on syscall paths. Enhanced IBRS (eIBRS, Skylake-generation+) is always-on with lower cost. |
| **IBPB** (Indirect Branch Predictor Barrier) | Flushes the entire BTB and branch predictor state. Used at context switch to prevent cross-process attacks. Cost: ~4000 cycles per call. |
| **STIBP** (Single Thread Indirect Branch Predictors) | Prevents Hyper-Threading sibling from influencing the BTB. Required for thread-level isolation. Significant SMT overhead (~2%). |

---

## 5. Flush+Reload Cache Attack

### 5.1 Prerequisites

Flush+Reload requires **shared physical memory** between attacker and victim. This occurs naturally when:
- Victim and attacker share a library (libc, OpenSSL)
- Victim and attacker are in the same VM guest or different VMs with memory deduplication (KSM) enabled
- Browser tabs sharing the same renderer process

### 5.2 Attack Phases in Detail

```
+------------------+      +------------------+      +------------------+
|   FLUSH PHASE    |      |   VICTIM RUNS    |      |   RELOAD PHASE   |
+------------------+      +------------------+      +------------------+
|                  |      |                  |      |                  |
| For each probe   |      | Victim executes  |      | For each probe   |
| cache line L_i:  |      | computation,     |      | line L_i:        |
|   clflush(L_i)   |      | accessing some   |      |   t0 = rdtsc()   |
|                  |      | subset of the    |      |   load(L_i)      |
| All probe lines  |      | shared lines     |      |   t1 = rdtsc()   |
| are now evicted  |      | based on secret  |      |   if (t1-t0 <    |
| from ALL caches  |      | data             |      |     threshold):  |
|                  |      |                  |      |     secret=index |
+------------------+      +------------------+      +------------------+
        |                         |                         |
        v                         v                         v
   clflush costs             Cache lines for          L1 hit ~4 cycles
   ~150 cycles per           accessed indices         L3 hit ~40 cycles
   line (memory              are hot in cache         DRAM   ~200 cycles
   write-through)            after victim runs        Threshold: ~80
```

### 5.3 Pseudocode

```python
PROBE_ARRAY  = mmap_shared_library_section()  # 256 entries x 512 bytes
CACHE_THRESHOLD = 80  # cycles (calibrate on each machine)

def flush_phase():
    for i in range(256):
        clflush(PROBE_ARRAY[i * 512])
    mfence()   # ensure flushes complete

def reload_phase():
    results = {}
    for i in range(256):
        t0 = rdtsc()
        _ = PROBE_ARRAY[i * 512]   # touch the line
        t1 = rdtsc()
        if (t1 - t0) < CACHE_THRESHOLD:
            results[i] = t1 - t0
    return results

def recover_byte():
    flush_phase()
    # ... wait for victim to execute ...
    hits = reload_phase()
    if len(hits) == 1:
        return list(hits.keys())[0]  # recovered secret byte
    return None  # retry needed

# Run many trials and take the median to handle noise
byte_scores = [0] * 256
for trial in range(1000):
    flush_phase()
    trigger_victim_with_secret_index()
    for i, latency in reload_phase().items():
        byte_scores[i] += 1
recovered_byte = byte_scores.index(max(byte_scores))
```

### 5.4 Measuring Cache Hit vs. Miss

On Intel x86-64, `RDTSC` provides a cycle-accurate timestamp:

```c
static inline uint64_t rdtsc_ordered(void) {
    uint32_t lo, hi;
    __asm__ volatile (
        "mfence\n\t"
        "rdtsc\n\t"
        "mfence"
        : "=a"(lo), "=d"(hi)
    );
    return ((uint64_t)hi << 32) | lo;
}

uint64_t measure_access(volatile uint8_t *addr) {
    uint64_t t0 = rdtsc_ordered();
    (void)*addr;
    uint64_t t1 = rdtsc_ordered();
    return t1 - t0;
}
```

Typical values (Skylake, 3.6 GHz):
- L1 hit: 4–6 cycles
- L2 hit: 12–14 cycles
- L3 hit: 32–48 cycles
- DRAM: 150–250 cycles

---

## 6. Rowhammer

### 6.1 DRAM Fundamentals

DRAM cells store a bit as charge on a capacitor. Cells are arranged in a 2D grid of rows and columns. To read a row, the row is "activated" (opened), amplified into the row buffer, and then "precharged" (closed) before the next activation. Rows must be periodically **refreshed** (every ~64 ms) as capacitors leak charge.

When a row is activated at very high frequency (hammered), electromagnetic coupling between adjacent capacitor cells causes charge to leak from neighboring rows — a phenomenon called **disturbance errors**. If enough charge leaks, a bit flips: 1→0 or 0→1.

### 6.2 Double-Sided Rowhammer

Single-sided rowhammer hammers one row adjacent to the target. Double-sided hammers **both** rows above and below the target row, maximizing EM coupling:

```
DRAM Bank layout:

  Row N-1   <-- Aggressor (hammer this repeatedly)
  =========
  Row N     <-- Victim row (bits flip here)
  =========
  Row N+1   <-- Aggressor (hammer this repeatedly)

Attack loop:
  loop:
    clflush(aggressor1_addr)   ; evict from cache, force DRAM access
    clflush(aggressor2_addr)
    mfence
    load(aggressor1_addr)      ; DRAM row N-1 activated
    load(aggressor2_addr)      ; DRAM row N+1 activated
    jmp loop

  Run for ~600,000 accesses in 64ms refresh window
  → bits in row N may flip
```

**Required access rate:** >139,000 activations per second per row. DRAM spec allows tRC (row cycle time) = 46 ns → theoretical max ~21M activations/s, so rowhammer is very achievable.

### 6.3 Privilege Escalation via Page Table Corruption

The most dangerous rowhammer exploit targets **page table entries (PTEs)**:

```
Attack flow:

1. Allocate large amounts of memory until a PTE row is physically adjacent
   to an attacker-controlled row (use /proc/pagemap to find physical addresses,
   or use transparent huge pages as an oracle for physical layout)

2. Hammer the aggressor rows to flip a bit in the PTE row

3. A flipped bit in a PTE can:
   - Change the physical page number field → PTE now maps to another physical page
     (e.g., another process's page, or a kernel page)
   - Change permission bits → read-only page becomes read-write

4. With write access to a PTE row, craft a new PTE pointing to the page table itself
   → attacker now controls ALL physical memory mappings (arbitrary read/write)

5. Escalate to root: overwrite /etc/passwd, inject shellcode into a SUID binary,
   or modify kernel credential struct
```

Real exploit: **Drammer** (Van der Veen et al., 2016) demonstrated privilege escalation on Android/ARM using ION allocator to control physical memory layout.

### 6.4 TRR and Its Weaknesses

**Target Row Refresh (TRR):** DRAM manufacturers added hardware counters to track row activation counts. When a row is activated beyond a threshold, adjacent rows are proactively refreshed.

**Weaknesses:**
- **PARA (Probabilistic Adjacent Row Activation):** refreshes neighbors with fixed probability (e.g., 1/TRR_THRESHOLD). Attacker just needs to flip a bit before the probabilistic refresh catches it.
- **Many-sided rowhammer:** TRR typically tracks only a fixed number of aggressor rows (e.g., 4). Hammering many rows (>TRR tracking capacity) in a pattern can overwhelm the tracker — demonstrated by **TRRespass** (Frigo et al., 2020).
- **Half-double rowhammer:** Demonstrated at Google Project Zero in 2021. Hammering row N activates row N+1 enough to cause disturbance in row N+2, bypassing TRR entirely since row N+1 is not directly hammered.
- **Blacksmith** (2021): non-uniform hammering patterns (vary timing between accesses) bypass TRR by exploiting the implementation details of TRR's sampling algorithm.

**Other mitigations:**
- **ECC memory:** detects and corrects single-bit errors, prevents single-bit flips from being exploitable. Does NOT prevent double-bit flips (SECDED cannot correct them). Rowhammer can induce multi-bit flips, so ECC is not a complete fix.
- **Reduced refresh intervals:** LPDDR4X can use increased refresh rate (2x or 4x), reducing the effective window for rowhammer.
- **DRAM-level tracking:** newer DDR5 requires DRAM to implement per-row activation counting (RFM — Refresh Management) as a mandatory feature.

---

## 7. Speculative Store Bypass (SSB / Spectre-v4)

### 7.1 Store-to-Load Forwarding Speculation

The CPU's memory disambiguation unit predicts whether a load address aliases a prior store in the store buffer. If the prediction is "no alias," the load executes speculatively before the store's address is fully computed. If a prior store does alias the load address, the load should have received the stored value instead of the stale value from cache/memory.

**The vulnerability:** If a program stores a value to memory and then loads from the same address, the store-to-load forwarding normally provides the new value. But speculatively, the CPU may load a *stale* value (before the store completed), use it in dependent computations, and touch the cache — leaking the stale value.

```c
// Vulnerable pattern:
void victim(size_t *ptr, size_t value) {
    *ptr = value;           // STORE: write attacker-controlled value to ptr
    // ...intervening code...
    size_t index = *ptr;    // LOAD:  speculatively may return old (stale) *ptr
                            //        even though the store above should have updated it
    array2[index * 512];    // cache side-effect leaks stale value
}

// If stale *ptr was a sensitive value (pointer, key material), it is leaked
```

**Real-world impact:** An attacker controlling a function argument type can cause the speculation to bypass the store, revealing the previous (confidential) contents of the pointer.

### 7.2 Mitigation: SSBD

**Speculative Store Bypass Disable (SSBD):** Sets a MSR bit that disables store-to-load forwarding speculation entirely. The CPU now always waits for store address computation before executing dependent loads.

- Controlled via `prctl(PR_SET_SPECULATION_CTRL, PR_SPEC_STORE_BYPASS, PR_SPEC_DISABLE, 0, 0)` on Linux
- Performance impact: 2–8% on memory-intensive workloads
- Optional: can be enabled per-process (seccomp) since not all processes need protection

---

## 8. Transient Execution Attacks: MDS, TAA, LVI

### 8.1 Microarchitectural Data Sampling (MDS)

MDS attacks (disclosed May 2019) exploit internal CPU buffers that temporarily hold data in transit between microarchitectural structures. Unlike Spectre/Meltdown (which exploit the cache), MDS attacks sample data from:

| Buffer         | Attack Name | CVE |
|----------------|-------------|-----|
| Line Fill Buffers (LFB) | RIDL / ZombieLoad | CVE-2018-12130 |
| Store Buffer   | Fallout     | CVE-2018-12126 |
| Load Port      | RIDL        | CVE-2018-12127 |
| Uncacheable Memory | RIDL    | CVE-2019-11091 |

**ZombieLoad / RIDL mechanism:**
When a load encounters a fault (page fault, assist), the CPU may still forward data from the LFB to a dependent instruction speculatively. An attacker thread, sharing an LFB with a victim thread (via Hyper-Threading), can sample recently transited data — including data from other processes, the kernel, or other VMs.

```
HT Thread 0 (victim): loads kernel secret K
  → K passes through Line Fill Buffer (LFB)

HT Thread 1 (attacker): issues a faulting load to same cache set
  → speculatively receives K from the LFB
  → uses K as index into probe array
  → fault suppressed via TSX abort or signal handler
  → K recovered via Flush+Reload
```

**Mitigation:** `VERW` instruction (normally used for segment verification) was repurposed in microcode to flush LFBs, store buffers, and load ports. Linux inserts `VERW` before every return to user-space and VM entry. Cost: ~5% on HT-intensive workloads. Disabling Hyper-Threading completely eliminates MDS but costs ~30–40% throughput.

### 8.2 TSX Asynchronous Abort (TAA)

When an Intel TSX (Transactional Synchronization Extension) transaction aborts, data from the LFB may be transiently forwarded, similar to MDS. The difference: TSX provides a clean, non-faulting mechanism to trigger the transient state, making the attack more reliable and easier to run without signal handlers.

**Mitigation:** Microcode update disabling TSX on affected processors, or flushing buffers on TSX abort.

### 8.3 Load Value Injection (LVI)

LVI (2020) is the conceptual inverse of Meltdown. Instead of reading data out of the CPU, LVI **injects** attacker-controlled data into the CPU's transient execution path.

```
Meltdown: CPU reads secret → attacker observes via cache
LVI:      Attacker injects value → CPU uses it speculatively
           inside SGX enclave → enclave code is manipulated
```

LVI targets Intel SGX enclaves, where the attacker controls the OS and can manipulate page tables to cause faulting loads inside the enclave that transiently receive attacker values. The attacker can divert enclave control flow to gadgets.

**Mitigation:** `lfence` after every load inside the enclave — 2x–19x performance overhead. Makes SGX nearly unusable for performance-sensitive code.

---

## 9. Hardware Mitigations

### 9.1 Microcode Updates

Intel and AMD distribute microcode updates through OS vendor channels (linux-firmware, Windows Update). These updates modify CPU behavior at the firmware level:

```
Microcode update delivery chain:

  CPU Vendor (Intel/AMD)
       |
       v
  Signed microcode blob (.bin)
       |
       v
  OS Vendor (kernel package linux-firmware, or Windows Update)
       |
       v
  OS bootloader / BIOS loads microcode early in boot
       |
       v
  CPU loads new microcode into internal ROM-shadowing RAM
  (volatile: lost on power cycle, reloaded on next boot)
```

Microcode can:
- Add new MSR bits (IBRS, SSBD, MDS_NO)
- Change behavior of existing instructions (VERW flush semantics)
- Disable vulnerable features (TSX disable via IA32_TSX_CTRL MSR)
- Report new capability flags via CPUID

### 9.2 IBRS / IBPB / STIBP Reference

| MSR / Mechanism | Bit | Protection Against |
|-----------------|-----|--------------------|
| IA32_SPEC_CTRL[IBRS] | bit 0 | Cross-privilege indirect branch injection |
| IA32_SPEC_CTRL[STIBP] | bit 1 | Cross-HT-sibling branch injection |
| IA32_PRED_CMD[IBPB] | bit 0 | Cross-process branch prediction state (write-only) |
| IA32_SPEC_CTRL[SSBD] | bit 2 | Speculative store bypass (SSB/Spectre-v4) |
| Enhanced IBRS (eIBRS) | CPUID | Always-on IBRS with lower overhead (Cascade Lake+) |

### 9.3 MDS_NO and other CPUID Capability Bits

CPUs indicate hardware-level fixes via CPUID leaves. The OS checks these bits to determine which software mitigations are still required:

```
CPUID(EAX=7, ECX=0).EDX:
  bit 26: IBRS/IBPB available
  bit 27: STIBP available
  bit 28: L1D_FLUSH available (Meltdown mitigation for SGX)
  bit 29: IA32_ARCH_CAPABILITIES MSR available
  bit 30: SSBD available
  bit 31: not defined

IA32_ARCH_CAPABILITIES MSR (0x10A):
  bit 0: RDCL_NO   — not vulnerable to Meltdown (Rogue Data Cache Load)
  bit 1: IBRS_ALL  — Enhanced IBRS supported
  bit 2: RSBA      — RSB Alternative: RSB may use BTB on underflow
  bit 3: SKIP_L1DFL_VMENTRY — L1D flush not needed on VM entry
  bit 4: SSB_NO    — not vulnerable to Speculative Store Bypass
  bit 5: MDS_NO    — not vulnerable to MDS attacks
  bit 6: IF_PSCHANGE_MC_NO — no machine check on page size change
  bit 7: TSX_CTRL  — TSX can be disabled via IA32_TSX_CTRL MSR
  bit 8: TAA_NO    — not vulnerable to TSX Async Abort
```

---

## 10. Software Mitigations

### 10.1 KPTI (Kernel Page Table Isolation)

Covered in detail in Section 3.4. Key implementation notes:

- **Linux:** `CONFIG_PAGE_TABLE_ISOLATION=y` — enabled by default since 4.15
- **Windows:** "KVA Shadow" — enabled by default on affected hardware
- **PCID optimization:** Linux uses PCID bits 0–11 to avoid full TLB flushes. Bit 11 indicates user vs. kernel page tables. INVPCID instruction flushes individual PCID entries.

### 10.2 Speculative Load Hardening (SLH)

Clang's `-mspeculative-load-hardening` flag inserts masking operations that prevent speculative out-of-bounds loads from reaching dependent instructions:

```c
// Original:
if (index < array_size) {
    value = array[index];  // index may be speculative OOB
    use(value);
}

// With SLH (compiler-inserted):
if (index < array_size) {
    // Mask forces value to 0 on speculative path
    // even if the load executed speculatively
    speculative_mask = all_ones_if_condition_true();
    value = array[index] & speculative_mask;
    use(value);
}
```

### 10.3 lfence Insertion (Spectre-v1 Mitigation)

`LFENCE` is a serializing instruction for loads: no subsequent load may execute until all preceding loads are globally observable. Inserting `lfence` after a bounds check prevents speculative loads from using a mispredicted-branch path:

```c
// Linux kernel macro: array_index_nospec()
static inline unsigned long array_index_mask_nospec(unsigned long index,
                                                     unsigned long size) {
    unsigned long mask;
    // Generate mask: 0xFFFF...F if index < size, else 0
    asm volatile ("cmp %1,%2; sbb %0,%0;"
                  :"=r" (mask)
                  :"g" (size), "r" (index)
                  :"cc");
    return mask;
}
// Usage in kernel:
index = array_index_nospec(index, array_size);
// index is now 0 on mispredicted path → array[0] is safe dummy access
```

### 10.4 Constant-Time Programming

Code that handles cryptographic secrets must execute in time independent of secret data. Principles:

```
Rule 1: No secret-dependent branches
  WRONG:  if (key_bit) multiply(); else skip();
  RIGHT:  result = conditional_select(key_bit, multiply(), identity());
          (both branches execute, result selected without branch)

Rule 2: No secret-dependent memory addresses
  WRONG:  table[key_byte]
  RIGHT:  val = 0;
          for (i = 0; i < 256; i++)
              val |= table[i] & ct_select(i == key_byte);  // access all entries

Rule 3: No secret-dependent loop bounds
  WRONG:  for (i = 0; i < key_length; i++) ...
  RIGHT:  for (i = 0; i < MAX_KEY_LENGTH; i++) ... (always iterate max)

Rule 4: Use compiler barriers to prevent optimization
  __asm__ volatile("" ::: "memory");  // prevent dead-code elimination
```

**Tools:** `dudect` (statistical testing for constant-time), `ctgrind` (Valgrind-based), `TIMECOP` (annotated constant-time checks).

---

## 11. Trusted Execution Environments

### 11.1 Intel SGX (Software Guard Extensions)

SGX allows user-space applications to create **enclaves** — isolated memory regions whose contents are encrypted and integrity-protected by the CPU. Even a compromised OS or hypervisor cannot read enclave memory.

```
SGX Memory Layout:

  Normal DRAM:
  +-----------------------------+
  | OS + Applications           |
  +-----------------------------+
  | Enclave Page Cache (EPC)    |  <-- CPU encrypts/decrypts with MEE
  |   +-----------------------+ |      (Memory Encryption Engine)
  |   | Enclave Code + Data   | |
  |   | SECS (metadata)       | |
  |   | TCS (thread control)  | |
  |   +-----------------------+ |
  +-----------------------------+

ECALL: untrusted → enclave (limited gateway functions)
OCALL: enclave → untrusted (for OS services)
```

**SGX Attack Surface:**
- **Side-channels (controlled-channel attacks):** OS controls page table mappings. It can single-step the enclave by marking pages not-present, catching every page fault. This reveals exactly which pages the enclave accesses — enough to extract AES keys from T-table implementations.
- **Cache side-channels (Prime+Probe):** No shared memory needed. Works even across VM boundaries.
- **LVI (see Section 8.3)**
- **SGAxe (2020):** Extracts enclave attestation keys by exploiting MDS vulnerabilities inside the enclave, breaking SGX's fundamental trust guarantee.
- **CacheBleed, PortSmash:** Timing attacks on SGX via shared cache sets and execution ports

### 11.2 ARM TrustZone

TrustZone partitions the SoC into two worlds — **Secure World** and **Normal World** — enforced by hardware:

```
ARM TrustZone Architecture:

  Normal World (Rich OS: Android/Linux)    Secure World (Trusted OS: OP-TEE)
  +----------------------------------+     +----------------------------------+
  | Apps (REE Client Applications)  |     | Trusted Apps (TA)               |
  | Android Framework               |     | Trusted OS (OP-TEE / Trusty)    |
  | Linux Kernel                    |     | Secure Monitor                   |
  +----------------------------------+     +----------------------------------+
           |  SMC (Secure Monitor Call)  |
           +--------->-----------<-------+
                  EL3: Secure Monitor
                  (switches worlds)
```

**TrustZone Attack Surface:**
- **Secure Monitor vulnerabilities:** EL3 code bugs allow Normal World to escalate to Secure World
- **Trusted OS vulnerabilities:** OP-TEE has had multiple memory corruption bugs; each TA is a potential attack surface
- **Shared peripherals:** DMA-capable peripherals (GPU, DSP) may have access to Secure World memory if TZASC (TrustZone Address Space Controller) is misconfigured
- **Cache side-channels:** Normal World can infer Secure World execution via shared L2/L3 cache

---

## 12. Physical Attacks

### 12.1 Cold Boot Attack

DRAM retains its contents for seconds to minutes after power removal, especially when cooled:

```
Memory decay at different temperatures:

  +25°C (room temperature):  ~5 seconds before significant bit errors
  -20°C (cooled):            ~30 seconds
  -50°C (liquid nitrogen):   ~10 minutes

Attack procedure:
  1. Attacker has physical access to running or just-powered-off machine
  2. Spray DRAM modules with compressed air (cools to ~-40°C)
  3. Remove DRAM and insert into attacker-controlled machine
     OR reboot directly into attacker's OS via USB
  4. Image memory before bits decay
  5. Recover encryption keys (AES, RSA) from memory image
     (key material has statistical properties that survive partial decay)
```

**Tools:** `aeskeyfind`, `rsakeyfind` from Princeton's cold boot attack toolkit (2008).

**Mitigations:**
- Full-memory encryption (AMD SME/SEV, Intel TME): DRAM contains only ciphertext
- Key zeroing on suspend/shutdown (OS-level): zero key material immediately
- Secure erase on boot: overwrite DRAM before loading sensitive data
- Epoxy-filled enclosures (tamper evidence, not prevention)

### 12.2 Bus Snooping

The memory bus between CPU and DRAM is not encrypted on most desktop/server systems. An attacker with physical access can attach a logic analyzer or FPGA probe to the memory traces:

```
Memory bus interposer attack:

  CPU ←——[interposer PCB]——→ DRAM

  Interposer captures:
    - Addresses (PA[39:0])
    - Data bus (64 bits per cycle)
    - Command signals (RAS, CAS, WE)

  At DDR4-3200 speeds: 25.6 GB/s total bandwidth
  Modern FPGAs can capture this in real-time
```

**Mitigations:**
- AMD SME (Secure Memory Encryption): AES-128 encryption of all DRAM traffic
- Intel TME (Total Memory Encryption): similar to SME
- AMD SEV (Secure Encrypted Virtualization): per-VM encryption keys
- BGA underfill, potted boards (physical tamper resistance)

### 12.3 Fault Injection

**Voltage Glitching:** Briefly undervolt the CPU supply to induce computation errors. A precisely timed glitch (nanosecond precision) during a security-critical operation (e.g., signature verification, privilege check) can cause the operation to skip or return incorrect results.

```
Voltage glitch attack on microcontroller:

  Normal Vcc: 3.3V

  Glitch: drop to 1.5V for 50ns during instruction execution
  
  Effect: CPU may:
    - Skip an instruction (PC advances without executing)
    - Execute with wrong operands
    - Corrupt a register
    - Jump to wrong address

  Target: "if (signature_valid == TRUE)" → skip the check
```

**Clock Glitching:** Inject extra clock pulses or stretch clock cycles. The CPU executes one instruction in the window meant for another.

**Laser Fault Injection:** Focused laser on decapped IC. Photons inject charge directly into transistors, flipping bits in registers or SRAM cells with spatial precision of individual transistors.

**EM Fault Injection (EMFI):** Near-field EM pulse induces currents in on-chip structures. Less precise than laser but requires no decapping and works through plastic packages.

**Countermeasures:**
- Voltage/clock sensors: detect glitches and trigger reset or zeroize
- Redundant computation: execute twice and compare (or TMR: triple with voting)
- Delay-based detection: if an operation completes unusually fast, it was glitched
- Metal shielding layers in IC: attenuates EM and laser
- Security monitors (CCC — Clock/Voltage/Temperature monitor circuits)

---

## 13. Secure Boot Chain

### 13.1 Trust Hierarchy

Secure boot establishes a chain of trust where each layer verifies the next before executing it. The chain must be anchored in an immutable root:

```
Secure Boot Chain:

+---------------------------+
|   Hardware Root of Trust  |  <-- ROM code, fused public key hash,
|   (CPU ROM / TPM / HSM)   |      cannot be modified after manufacturing
+---------------------------+
             |
             | Verifies signature of:
             v
+---------------------------+
|       UEFI / BIOS         |  <-- Signed by OEM key
|   (First-stage firmware)  |      Measurements stored in TPM PCR[0]
+---------------------------+
             |
             | Verifies signature of:
             v
+---------------------------+
|   Bootloader (GRUB/shim)  |  <-- Signed by Microsoft UEFI CA
|                           |      (or OEM key for locked-down systems)
+---------------------------+
             |
             | Verifies signature of:
             v
+---------------------------+
|    OS Kernel (vmlinuz)    |  <-- Signed by distro key
|                           |      Measurements stored in TPM PCR[4,8]
+---------------------------+
             |
             | dm-verity / IMA verifies:
             v
+---------------------------+
|    User-space (initrd,    |  <-- Hash tree verified against kernel-
|    root filesystem)       |      embedded expected hash (dm-verity)
+---------------------------+
```

### 13.2 TPM (Trusted Platform Module) Role

The TPM is a separate security processor with its own protected storage, random number generator, and cryptographic engine. Its Platform Configuration Registers (PCRs) accumulate measurements of each boot stage:

```
PCR extension operation (one-way):
  PCR_new = SHA256(PCR_old || new_measurement)

PCR assignments (TCG specification):
  PCR[0]: UEFI firmware
  PCR[1]: UEFI firmware configuration
  PCR[2]: Option ROMs (PCI device firmware)
  PCR[3]: Option ROM configuration
  PCR[4]: IPL (bootloader stage 1)
  PCR[5]: IPL configuration
  PCR[6]: State transitions
  PCR[7]: Secure boot state
  PCR[8-15]: OS-controlled (kernel, initrd, kernel cmdline)
```

**Remote Attestation:** A relying party can request a TPM quote — the TPM signs the current PCR values with its attestation key (AK, certified by the TPM manufacturer). The verifier checks: are these PCR values consistent with a known-good boot? If yes, the platform has not been tampered with.

### 13.3 Attack Vectors Against Secure Boot

- **Key revocation lag:** Bootloaders with old, unrevoked keys (e.g., the "BOOTX64.efi" BlackLotus signed shim) can bypass Secure Boot even on patched systems until the DB/DBX is updated
- **Option ROM attacks:** Unsigned PCI option ROMs executing before Secure Boot verification
- **S3 sleep resume:** Some implementations skip Secure Boot verification on resume-from-sleep, allowing cold-boot or DMA attacks during the window
- **UEFI variable attacks:** Writing malicious entries to EFI variables (boot order, DB entries) via OS-accessible NVRAM interfaces
- **Physical SPI flash access:** Reprogram UEFI firmware directly via SPI programmer if board lacks SPI write protection

---

## 14. Exercises

### Easy

1. **Cache Timing Measurement:** Write a C program that measures the latency of accessing a cache line that is (a) in L1 cache, (b) in L3 cache, and (c) in DRAM. Use `_mm_clflush` to evict and `rdtsc` to measure. Plot the distribution of times.

2. **Spectre Gadget Identification:** Review the Linux kernel source for patterns matching the Spectre-v1 gadget (array index without `array_index_nospec`). Use `grep` to find potential gadgets and verify which have been fixed.

3. **CPUID Feature Query:** Write a program that reads `IA32_ARCH_CAPABILITIES` MSR and reports which hardware vulnerabilities the CPU claims to be not vulnerable to (`MDS_NO`, `SSB_NO`, `RDCL_NO`, etc.).

4. **Constant-Time Comparison:** Implement a constant-time `memcmp` that does not return early. Verify it is constant-time using `dudect`.

### Medium

5. **Flush+Reload Implementation:** Implement a Flush+Reload attack that detects which AES S-box entry a victim process accessed. Run victim and attacker as separate threads sharing a mapped AES library.

6. **KPTI Performance Measurement:** Write a microbenchmark that measures syscall latency (`gettid()` in a tight loop). Measure with and without KPTI using the kernel boot parameter `nopti`. Report the overhead.

7. **Retpoline Disassembly:** Compile a C++ program with virtual dispatch using GCC's `-mindirect-branch=thunk` flag. Disassemble the retpoline thunk and annotate each instruction with its purpose.

8. **TRR Bypass Survey:** Read the TRRespass paper. Identify three different non-uniform hammering patterns that bypass TRR. Explain why each pattern avoids TRR detection.

### Hard

9. **Spectre-v1 PoC:** Implement the Spectre-v1 proof-of-concept from scratch. Without using any existing PoC code: create the victim gadget, the branch mistraining loop, the flush phase, and the reload phase. Recover a 64-byte secret string from a victim shared library.

10. **Rowhammer Physical Address Discovery:** On a Linux system without `root`, use transparent huge pages and the `clflush`-based timing oracle to determine whether two virtual addresses map to adjacent DRAM rows. Build a physical address map of 1 GB of your process's memory.

11. **SGX Side-Channel:** Implement a controlled-channel attack against a toy SGX enclave that uses a lookup table. Using only page fault monitoring (via `mprotect`/`userfaultfd`), recover which table index the enclave accessed.

12. **Secure Boot Chain Validation:** On a UEFI system, use `mokutil` and `efivar` to enumerate the Secure Boot key database (DB, DBX, KEK, PK). Verify that your bootloader's signing certificate is valid and not on the revocation list. Write a script that alerts if any known-vulnerable bootloader certificate is in the DB.

---

## 15. Threat Modeling Questions

1. You are designing a cloud hypervisor. A tenant VM is running untrusted code. Which attack classes (Spectre, Meltdown, MDS, Rowhammer) can it use to attack: (a) other VMs on the same physical host, (b) the hypervisor itself, (c) other tenants' network traffic passing through a shared NIC?

2. A secure key management service runs in an Intel SGX enclave. List five distinct attack vectors an adversary who controls the host OS can use to exfiltrate the keys. For each, describe the required attacker capabilities and the appropriate countermeasure.

3. A firmware engineer proposes: "We don't need KPTI because we run all user processes in ring 3 and the kernel in ring 0 as always. Access violations will catch any unauthorized access." What is wrong with this reasoning, and what specific CPU behavior does it fail to account for?

4. An IoT device uses an ARM Cortex-M33 with TrustZone-M. A security researcher discovers a memory corruption bug in the Trusted OS. Walk through the complete exploitation chain from initial bug to full device compromise, and describe which TrustZone security properties are defeated at each step.

5. You discover that a DRAM module in a server has no TRR implementation (older DDR4). The server does not use ECC memory. What is the complete attack chain from rowhammer to a privileged code execution? What OS-level mitigations exist for a system administrator who cannot replace the hardware immediately?

6. A cold boot attack is attempted against a laptop running full-disk encryption (LUKS with AES-XTS). The attacker has 60 seconds of physical access after power removal. The memory has not been cooled. What is the probability of successful key recovery? Which factors determine this? What software-level countermeasure most effectively reduces the key recovery window?

---

## 16. References

**Foundational Papers:**
- Kocher et al., "Spectre Attacks: Exploiting Speculative Execution," IEEE S&P 2019
- Lipp et al., "Meltdown: Reading Kernel Memory from User Space," USENIX Security 2018
- Yarom & Falkner, "Flush+Reload: A High Resolution, Low Noise, L3 Cache Side-Channel Attack," USENIX Security 2014
- Kim et al., "Flipping Bits in Memory Without Accessing Them," ISCA 2014
- Frigo et al., "TRRespass: Exploiting the Many Sides of Target Row Refresh," IEEE S&P 2020
- van der Veen et al., "Drammer: Deterministic Rowhammer Attacks on Mobile Platforms," CCS 2016
- Horn, "Speculative Store Bypass," Project Zero Blog, 2018
- Van Bulck et al., "RIDL: Rogue In-flight Data Load," IEEE S&P 2019
- Halderman et al., "Lest We Remember: Cold Boot Attacks on Encryption Keys," USENIX Security 2008
- Van Bulck et al., "LVI: Hijacking Transient Execution through Microarchitectural Load Value Injection," IEEE S&P 2020

**Vendor Documentation:**
- Intel: "Deep Dive: Intel Analysis of Speculative Execution Side Channels" (White Paper)
- Intel: IA-32 Architectures Software Developer's Manual, Vol. 3 (System Programming)
- AMD: "Software Techniques for Managing Speculation on AMD Processors"
- ARM: "Cache Speculation Side-channels" (ARM-KPN-01)

**CVE References:**
- CVE-2017-5753 (Spectre v1), CVE-2017-5715 (Spectre v2), CVE-2017-5754 (Meltdown)
- CVE-2018-3640 (SSB), CVE-2018-12130 (ZombieLoad), CVE-2018-12126 (Fallout)
- CVE-2019-11135 (TAA), CVE-2020-0551 (LVI)

**Mitigation Tracking:**
- Linux kernel: `/sys/devices/system/cpu/vulnerabilities/` — runtime vulnerability status
- `spectre-meltdown-checker` script: comprehensive system vulnerability audit

---

*This document covers vulnerabilities affecting hardware as of mid-2025. New microarchitectural vulnerabilities are disclosed regularly; subscribe to vendor security advisories and CVE feeds for updates.*
