# 🛠️ **TROUBLESHOOTING: Debug Hardware Issues**

Solutions to common problems and debugging strategies.

---

## **❌ Code Won't Compile**

### **Error: `undefined reference to main`**
```
Problem: Missing entry point

Fix:
cpp
#include <iostream>
int main() {
    std::cout << "Hello!" << std::endl;
    return 0;  // Don't forget!
}
```

### **Error: `variable 'x' used uninitialized`**
```
Problem: Variables used before assignment

Fix:
cpp
int x = 0;  // Initialize!
x = x + 1;
```

### **Error: `comparison with string literal`**
```
Problem: Wrong comparison

BAD:
cpp
if (str == "hello")  // String comparison!

GOOD:
cpp
if (strcmp(str, "hello") == 0)  // Use strcmp
// OR use C++
if (str == "hello")  // Works with std::string
```

---

## **⏱️ Program Runs But Slow**

### **Issue: Executable is slow (100x slower than expected)**

**Debug Steps:**
1. **Profile it:**
   ```bash
   perf stat ./program
   ```
   Look for: High cache miss rate, low IPC

2. **Check what's slow:**
   ```bash
   perf record ./program
   perf report
   ```
   Identify hot functions

3. **Common causes:**
   - [ ] Cache misses (optimize memory access)
   - [ ] Branch mispredictions (avoid branches in inner loops)
   - [ ] False sharing (in multi-threaded)
   - [ ] System swapping to disk (buy more RAM!)

### **Fix: Optimize Hot Loop**

**Before:**
```cpp
for (int i = 0; i < 1000; i++) {
    for (int j = 0; j < 1000; j++) {
        C[i][j] = A[i][j] + B[i][j];  // Cache-unfriendly!
    }
}
```

**After:**
```cpp
for (int i = 0; i < 1000; i += 64) {  // Block size = cache line
    for (int j = 0; j < 1000; j += 64) {
        for (int ii = i; ii < i+64; ii++) {
            for (int jj = j; jj < j+64; jj++) {
                C[ii][jj] = A[ii][jj] + B[ii][jj];  // Cache-friendly!
            }
        }
    }
}
```

**Result:** 5-10x speedup!

---

## **🐛 Weird Results/Bugs**

### **Issue: Program gives random results**

**Cause:** Uninitialized memory or race condition

**Multi-threaded bug:**
```cpp
// BAD: Race condition
int counter = 0;
// Thread 1 and 2 both do: counter++
// Result: counter might be 1 or 2 (non-deterministic!)

// GOOD: Use atomic
std::atomic<int> counter(0);
counter++;  // Thread-safe!
```

**Fix:**
- Use `valgrind --tool=helgrind` to detect race conditions
- Use atomic operations for shared variables
- Use mutexes to protect critical sections

### **Issue: Results correct on laptop but wrong on server**

**Cause:** Different CPU architecture, memory layout, or compiler optimization

**Debug:**
```bash
# Check CPU model
cat /proc/cpuinfo

# Compile with no optimization
gcc -O0 program.c -o program

# Check assembly
objdump -d program

# Use debugger
gdb program
(gdb) run
(gdb) breakpoint main
(gdb) step
```

---

## **🔥 Performance Bottlenecks**

### **Finding the bottleneck**

**Roofline Model:**
```
If MPKI > 10:        Memory-bound (optimize memory)
If IPC < 1.0:        Instruction-bound (parallelize)
If branch misses > 5%: Branch-bound (reduce branches)
If cache misses > 10%: Cache-bound (improve locality)
```

### **Memory-bound optimization**
```cpp
// Bad memory access pattern
for (int i = 0; i < N; i++)
    for (int j = 0; j < M; j++)
        result += matrix[j][i];  // Column-major = bad!

// Good: Row-major access
for (int i = 0; i < N; i++)
    for (int j = 0; j < M; j++)
        result += matrix[i][j];  // Sequential = good!

// Speedup: 5-10x
```

### **Branch-bound optimization**
```cpp
// Bad: Branches in inner loop
int sum = 0;
for (int i = 0; i < N; i++) {
    if (data[i] > 0)  // Branch misprediction!
        sum += data[i];
}

// Good: Branch-free
int sum = 0;
for (int i = 0; i < N; i++) {
    int mask = (data[i] > 0) ? -1 : 0;  // No branch
    sum += data[i] & mask;
}

// Speedup: 2-5x
```

---

## **🎯 CUDA GPU Issues**

### **Error: `CUDA device not found`**
```bash
# Check NVIDIA GPU
nvidia-smi

# Fix: Install NVIDIA drivers
sudo apt-get install nvidia-driver-525  # Ubuntu

# Compile with GPU support
nvcc -arch=sm_70 program.cu -o program
```

### **Error: `out of memory`**
```cuda
// Check GPU memory
cudaDeviceProp prop;
cudaGetDeviceProperties(&prop, 0);
printf("Total memory: %ld MB\n", prop.totalGlobalMem / (1024*1024));

// Reduce allocation
// OR use smaller data / batches
```

### **CUDA kernel is slow**
```bash
# Profile kernel
nsight-compute ./program

# Look for:
# - Memory bandwidth utilization (want >90%)
# - Occupancy (want >50%)
# - Register pressure (keep <200 per thread)
```

**Common CUDA optimizations:**
1. **Coalescing:** Access memory sequentially
2. **Shared memory:** Use local cache
3. **Occupancy:** Reduce registers/thread
4. **Synchronization:** Minimize __syncthreads()

---

## **📊 Linux perf Issues**

### **Error: `Permission denied` when running perf**
```bash
# Enable perf (requires root)
echo 0 | sudo tee /proc/sys/kernel/perf_event_paranoid

# Or use sudo
sudo perf record ./program
sudo perf report
```

### **Error: `symbol not found` in perf output**
```bash
# Compile with debug symbols
gcc -g program.c -o program

# Then perf will show function names
perf record ./program
perf report  # Shows symbol names
```

---

## **🔍 Debugging with gdb**

### **Common gdb commands**
```bash
gdb ./program

(gdb) run                    # Start program
(gdb) break main            # Set breakpoint at main
(gdb) break 42              # Set breakpoint at line 42
(gdb) continue              # Continue execution
(gdb) step                  # Step into function
(gdb) next                  # Step over function
(gdb) print variable        # Print variable value
(gdb) backtrace             # Show call stack
(gdb) info registers        # Show CPU registers
(gdb) disassemble           # Show assembly
(gdb) quit                  # Exit
```

### **Debugging segmentation fault**
```bash
gdb ./program
(gdb) run
# Crash happens
(gdb) backtrace  # Shows call stack at crash
(gdb) frame 0    # Go to first frame
(gdb) print *ptr # Check pointer value
# If ptr is NULL or garbage → Found bug!
```

---

## **🧵 Multi-threaded Debugging**

### **Detecting race conditions**
```bash
valgrind --tool=helgrind ./program

# Output shows:
# - Data races
# - Lock issues
# - Memory conflicts
```

### **Detecting memory leaks**
```bash
valgrind --leak-check=full ./program

# Shows:
# - Unreleased memory
# - Where allocated
# - How much leaked
```

---

## **💾 Memory Issues**

### **Issue: Out of memory even though data is small**
```cpp
// Check memory usage
#include <cstring>
int* arr = new int[1000000];  // 4 MB

// Leak: Forgot delete!
delete[] arr;

// Better: Use smart pointers
std::unique_ptr<int[]> arr(new int[1000000]);
// Auto-freed when arr goes out of scope
```

### **Issue: Slow malloc/free in tight loop**
```cpp
// Bad: Allocate in loop
for (int i = 0; i < 1000000; i++) {
    int* temp = new int[100];
    process(temp);
    delete[] temp;  // Slow!
}

// Good: Pre-allocate
std::vector<int> temp(100);
for (int i = 0; i < 1000000; i++) {
    process(temp);
    // Reuse same memory
}

// Speedup: 10-100x
```

---

## **🎮 Cache Issues**

### **Issue: Can't figure out why cache miss rate is high**

**Use Cache Simulator:**
```bash
valgrind --tool=cachegrind ./program
cg_annotate cachegrind.out.12345

# Shows:
# - Instruction cache misses
# - Data cache L1/L2/L3 misses
# - Which lines cause misses
```

### **Issue: False sharing between threads**
```cpp
// Bad
struct {
    long counter1;
    long counter2;
};  // Same cache line → thrashing!

// Good
struct {
    __declspec(align(64)) long counter1;
    __declspec(align(64)) long counter2;
};  // Different cache lines
```

---

## **⚡ Performance Regression**

### **Finding when code got slower**

```bash
# Git bisect finds bad commit
git bisect start
git bisect bad HEAD
git bisect good v1.0.0

# Git will suggest commits to test
git bisect bad    # Performance is bad
# OR
git bisect good   # Performance is good

# Eventually finds exact commit!
```

---

## **📈 Profiling Best Practices**

1. **Profile before optimizing** - Don't guess!
2. **Measure in release mode** - `-O3` optimization
3. **Run multiple times** - Average results
4. **Control environment** - Close other programs
5. **Use realistic data** - Your actual workload
6. **Check for thermal throttling** - `watch -n1 "cat /proc/cpuinfo | grep MHz"`

---

## **🆘 When All Else Fails**

1. **Check Stack Overflow** - Someone had this problem
2. **Read error message carefully** - Contains clues
3. **Simplify code** - Remove non-essential parts
4. **Add debug prints** - `printf("Here at step 1\n")`
5. **Use binary search** - Comment out half, find guilty part
6. **Ask for help** - StackOverflow, GitHub Discussions

---

## **📞 Getting Help**

**When posting for help:**
- [ ] Show complete error message
- [ ] Show minimal reproducible example
- [ ] Show what you already tried
- [ ] Show environment (OS, compiler, GPU, etc.)
- [ ] Describe expected vs actual behavior

**Good example:**
```
"Compiling with gcc on Linux 5.10, getting:
error: undefined reference to 'main'

Code:
#include <stdio.h>
void my_function() {
    printf(\"Hello\");
}

Command:
gcc program.c -o program

I haven't used C in 5 years, what's wrong?"
```

---

**Remember:** The best debugger is patience! 🧘

