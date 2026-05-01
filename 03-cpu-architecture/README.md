# CPU ARCHITECTURE

## Module Overview

**Duration:** 4-6 days
**Prerequisites:** 02-computer-organization/
**Outcomes:**
- Reason about pipelines and hazards
- Explain speculation and branch prediction
- Distinguish in-order from out-of-order execution

## Core Topics

### Pipelines and Hazards

- Instruction pipelines overlap work to raise throughput
- Data, control, and structural hazards limit ideal overlap
- Forwarding, stalls, and scoreboarding reduce pipeline penalties

### Branch Prediction and Speculation

- Predictors guess branch direction and target to keep the pipe full
- Speculative execution improves average performance but adds rollback complexity
- Misprediction penalties grow with deeper pipelines

### Superscalar and Out-of-Order CPUs

- Rename registers to eliminate false dependencies
- Reservation stations and reorder buffers enable out-of-order completion
- Precise exceptions require disciplined retirement logic

## Practice

- Draw a 5-stage pipeline for a simple loop and mark all hazards
- Classify each hazard as stallable, forwardable, or unavoidable
- Explain why branch prediction matters more as pipelines deepen
- Compare scoreboarding, Tomasulo, and simple in-order scheduling

## Lab

- Model a 5-stage pipeline in a spreadsheet or Python script and measure stall cycles for short programs.

## Assessment

- You should be able to explain why modern CPUs need speculation, renaming, and retirement logic.

## Next Step

- Continue with 04-memory-systems/
