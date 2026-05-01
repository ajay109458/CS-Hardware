# 📚 **CURATED RESOURCES**

The best books, courses, papers, and tools for hardware mastery.

---

## **🔗 Books (Tier-wise)**

### **Beginner Books**

**1. "Code: The Hidden Language of Computer Hardware and Software"**
- Author: Charles Petzold
- Length: 400 pages
- Level: Absolutely beginner-friendly
- Why: Explains computing from first principles, very engaging
- Chapters to focus: 1-10 (hardware fundamentals)

**2. "Digital Design"**
- Author: Morris M. Mano
- Length: 600 pages
- Level: Beginner-intermediate
- Why: Industry standard for digital logic
- Must-read chapters: 1-6 (combinational & sequential logic)

---

### **Intermediate Books**

**3. "Computer Organization and Design" (RISC-V Edition)**
- Authors: Patterson & Hennessy
- Length: 700 pages
- Level: Intermediate
- Why: Covers CPU architecture, pipeline, memory
- Key chapters: 1-7 (CPU, cache, virtual memory)
- **Must read for GATE exam prep**

**4. "The Art of Computer Systems Performance Analysis"**
- Author: Brendan Gregg
- Length: 350 pages
- Level: Intermediate-advanced
- Why: Real-world performance optimization
- Key: Flamegraph methodology, profiling tools

---

### **Advanced Books**

**5. "Computer Architecture: A Quantitative Approach" (6th Edition)**
- Authors: Hennessy & Patterson
- Length: 900 pages
- Level: Advanced
- Why: Deep dive into modern architecture
- For: Graduate students, researchers, architects
- Chapters: 2-5 (CPU design, memory, parallelism)

**6. "Modern Processor Design"**
- Authors: Shen & Lipasti
- Length: 400 pages
- Level: Advanced
- Why: Practical processor microarchitecture
- Focus: Out-of-order execution, speculation

**7. "CUDA by Example"**
- Authors: Sanders & Kandrot
- Length: 300 pages
- Level: Intermediate
- Why: Learn GPU programming from scratch
- Practical: Hands-on examples throughout

---

### **Research-Level Books**

**8. "The Architecture of Symbolic Computers"**
- Author: Kogge
- For: Architectural innovation

**9. "Memory Systems: Cache, DRAM, Disk"**
- Author: Jacob et al.
- For: Deep memory system knowledge

---

## **🎓 Online Courses (Free)**

### **MIT OpenCourseWare**

**1. MIT 6.004 - Computation Structures**
- Instructor: Chris Terman
- Duration: 14 weeks
- Content: Logic design, CPU, memory
- **Best for:** Getting fundamentals right
- Link: https://ocw.mit.edu/courses/6-004-computation-structures-spring-2009/

**2. MIT 6.172 - Performance Engineering**
- Instructor: Julian Shun
- Duration: 12 weeks
- Content: Profiling, optimization, parallelism
- **Best for:** Advanced performance work
- Link: https://ocw.mit.edu/courses/6-172-performance-engineering-of-software-systems-fall-2018/

---

### **UC Berkeley**

**1. CS61C - Great Ideas in Computer Architecture**
- Instructors: David Patterson, Dan Garcia
- Duration: 15 weeks
- Content: CPU, cache, memory, performance
- **Best for:** RISC-V architecture, practical concepts
- Link: https://inst.eecs.berkeley.edu/~cs61c/

**2. CS152 - Computer Architecture**
- Content: Advanced CPU design
- For: Graduate students

---

### **Stanford**

**1. CS149 - Parallel Computing**
- Content: GPU, multi-core, performance
- Duration: 10 weeks
- Link: https://gfxcourses.stanford.edu/cs149

---

### **Coursera**

**1. "Computer Architecture" - Princeton University**
- Instructor: David Wentzlaff
- Duration: Self-paced
- Fee: Free audit available
- Content: ISA, pipeline, memory

**2. "GPU Programming" - Course on Coursera**
- Content: CUDA, OpenCL
- Duration: 6 weeks
- Fee: Free audit

---

## **📺 YouTube Channels**

### **Technical Channels**

**1. Crash Course Computer Science**
- Episodes: 40 short videos (~10 min each)
- Best for: Quick fundamentals
- Episodes to watch: All of them!
- Channel: @CrashCourse

**2. MIT OpenCourseWare**
- Full lectures from MIT courses
- High quality, authoritative
- Channel: MIT OpenCourseWare

**3. Computerphile**
- Deep dives into specific topics
- Episode: "CPU Caches" is excellent
- Channel: @Computerphile

---

## **📄 Research Papers (Must Read)**

### **Seminal Papers**

**1. "The Roofline Model: An Insightful Visual Performance Model" (2009)**
- Authors: Williams, Waterman, Patterson
- Length: 8 pages
- Why: Framework for understanding performance
- Link: https://www.eecs.berkeley.edu/~waterman/papers/roofline.pdf

**2. "Spectre Attacks: Exploiting Speculative Execution" (2018)**
- Authors: Kocher et al.
- Length: 20 pages
- Why: Understand hardware vulnerabilities
- Link: https://spectreattack.com/

**3. "Meltdown" (2018)**
- Authors: Lipp et al.
- Length: 20 pages
- Why: Understand CPU privilege bypass
- Link: https://meltdownattack.com/

---

### **Architecture Papers**

**4. AMD Zen Architecture Papers**
- Official whitepapers from AMD
- Content: IPC improvements, cache, prefetch
- Link: https://www.amd.com/en

**5. Intel CPU Architecture Papers**
- Published in ISCA, MICRO conferences
- Content: Latest microarchitecture innovations

---

### **Cache/Memory Papers**

**6. "Cache Coherency in Multicore Processors" (MICRO 2019)**
- Comprehensive cache coherency overview

**7. "Virtual Memory in Perspective" (1994)**
- Historical but foundational

---

## **🛠️ Tools & Simulators**

### **Profiling Tools**

**Linux (Free)**
- `perf` - CPU profiling
- `valgrind` - Memory profiling
- `cachegrind` - Cache analysis

**Commercial (Academic Free)**
- Intel VTune Profiler
- NVIDIA Nsight Compute (GPUs)
- AMD uProf

---

### **Simulation Tools**

**CPU Simulators**
- SimpleScalar (educational)
- gem5 (advanced research simulator)
- QEMU (full system emulator)

**Cache Simulators**
- Cachegrind (part of Valgrind)
- DineroIV (educational)

**GPU Simulators**
- GPGPU-Sim (NVIDIA GPU simulation)
- SST (Sandia Simulation Toolkit)

---

### **Assembly/ISA Tools**

- GDB (debugger)
- Objdump (disassembler)
- Compiler Explorer (https://godbolt.org) - See assembly online!

---

## **🎤 Conferences & Publications**

### **Top-tier Conferences**

**Computer Architecture:**
- ISCA (International Symposium on Computer Architecture)
- MICRO (International Symposium on Microarchitecture)
- ASPLOS (Architectural Support for Programming Languages)

**Performance:**
- EuroSys
- FAST (File and Storage Technologies)
- OSDI (Operating Systems Design and Implementation)

**GPU/Parallel:**
- SC (Supercomputing Conference)
- PPoPP (Principles & Practice of Parallel Programming)

---

## **👨‍💼 Influential People to Follow**

**Twitter/Blogs (Performance):**
1. Brendan Gregg (@brendangregg) - Performance god
2. Daniel Lemire (@lemire) - Performance & algorithms
3. Linus Torvalds (@torvalds) - Linux kernel

**YouTube Channels (Educational):**
1. @MisjaRobot - Hardware explanations
2. @NightHawkInLight - Hardware tinkering

---

## **📰 Blogs & Websites**

**Brendan Gregg's Blog**
- Blog: http://www.brendangregg.com/
- Content: Profiling, Linux performance
- Must-read: Linux Performance

**Andrey Akinshin's Blog**
- Blog: https://aakinshin.net
- Content: .NET performance (but concepts apply universally)

**Travis Downs' Blog**
- Blog: https://travisdowns.github.io
- Content: CPU performance, deep dives

---

## **🏢 Company Resources**

### **Intel**

- **Optimization Manual**: Intel 64 and IA-32 Architectures Optimization Manual
- **ISA Docs**: All Intel instruction sets
- **VTune**: Free profiler for Windows/Linux

### **AMD**

- **EPYC Briefs**: Architecture whitepapers
- **Ryzen Design Guide**: Detailed specifications
- **uProf**: Free AMD profiler

### **NVIDIA**

- **CUDA C++ Programming Guide**: Free official guide
- **Nsight Compute**: Free profiler
- **CUDA Samples**: Thousands of code examples

### **ARM**

- **Cortex-A Series Documentation**: Free specs
- **ARM Online Courses**: Free educational materials

---

## **🎯 Quick Start Learning Path**

### **Week 1-2: Fundamentals**
1. Crash Course Computer Science (YouTube)
2. "Code" book by Petzold (Chapters 1-10)
3. MIT 6.004 Lecture 1-3

### **Week 3-4: Digital Logic**
1. "Digital Design" by Mano (Chapters 1-6)
2. MIT 6.004 Lecture 4-6
3. Build logic gate simulator (lab)

### **Week 5-6: CPU Architecture**
1. "Computer Organization & Design" (Chapters 1-4)
2. MIT 6.004 Lecture 7-10
3. Build CPU simulator (lab)

### **Week 7-8: Memory Systems**
1. "Computer Organization & Design" (Chapters 5-6)
2. Roofline Model paper
3. Cache simulator (lab)

### **Month 3: Advanced Topics**
1. Choose GPU (Chapter 7 of CO&D) or Parallelism
2. Courses on Coursera/edX
3. Research papers relevant to interest

---

## **✅ Checklist: Essential Reading**

- [ ] "Code" by Petzold (beginner foundation)
- [ ] "Digital Design" by Mano (digital logic)
- [ ] "Computer Organization & Design" (core content)
- [ ] MIT 6.004 (complete course)
- [ ] "The Roofline Model" (performance)
- [ ] Spectre/Meltdown papers (security)
- [ ] One research paper in area of interest

---

## **🚀 Next: Actually Learn**

Reading about hardware is different from **understanding** it. Use:

1. **MIT 6.004** for structured learning
2. **Labs** in this repo to build understanding
3. **Papers** to deepen knowledge
4. **Tools** to see it in action
5. **Projects** to master concepts

---

**Don't just read - practice! Build! Experiment! 🛠️**

