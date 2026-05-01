# STORAGE SYSTEMS

## Module Overview

**Duration:** 3-5 days
**Prerequisites:** 04-memory-systems/
**Outcomes:**
- Compare HDD, SSD, and NVMe behavior
- Explain filesystem and I/O stack basics
- Analyze storage latency and throughput

## Core Topics

### Storage Media

- HDDs optimize capacity and sequential transfer, not random access
- SSDs use flash with wear leveling and erase-before-write behavior
- NVMe reduces protocol overhead relative to legacy storage stacks

### I/O Path and Filesystems

- Applications reach storage through buffers, drivers, controllers, and filesystems
- Caching and journaling improve reliability and performance
- Queue depth and batching affect latency and throughput tradeoffs

### Reliability and Optimization

- RAID, replication, and checksums protect data availability and integrity
- Write amplification and garbage collection influence SSD endurance
- Access pattern tuning can improve effective storage performance

## Practice

- Estimate latency for random versus sequential I/O workloads
- Explain how journaling protects a filesystem after power loss
- Compare RAID 0, 1, 5, and 10 for a sample workload
- Interpret IOPS and bandwidth numbers from a storage benchmark

## Lab

- Profile a sample workload and propose a better layout for hot and cold data.

## Assessment

- You should be able to explain why SSDs outperform disks on random workloads and why filesystems still matter.

## Next Step

- Continue with 06-gpu-architecture/
