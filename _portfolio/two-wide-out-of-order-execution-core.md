---
title: "Two-Wide Out-of-Order Execution Core"
collection: portfolio
permalink: /portfolio/two-wide-out-of-order-execution-core/
display_year: "2026"
period: "Spring 2026"
sort_key: "2026-Spring"
date_precision: term
work_type: Coursework
work_category: coursework
venue: "Rensselaer Polytechnic Institute · ECSE 4780 Advanced Computer Hardware Design"
excerpt: "A 32-bit Tomasulo-style SystemVerilog core with two-wide dispatch and retirement. Rebuilt in December 2026 to improve memory scheduling and multiply throughput."
project_group: systems-hardware
tags: [SystemVerilog, Out-of-Order Execution, Verilator, Microarchitecture]
github_url: https://github.com/ChrisLvvvv/OoO-Processor-and-Memory-System-Design/tree/main/superscalar-out-of-order-core
summary_figure: ooo-core/performance.html
term: "Spring 2026"
work_source:
  organization: "RPI"
  course_code: "ECSE 4780"
  course_name: "Advanced Computer Hardware Design"
---

{% assign evidence = site.data.ooo_core %}
{% assign repo = 'https://github.com/ChrisLvvvv/OoO-Processor-and-Memory-System-Design' %}
{% assign source = repo | append: '/blob/' | append: evidence.revision | append: '/superscalar-out-of-order-core' %}

## Microarchitecture

I designed the original core for RPI’s ECSE 4780 in Spring 2026 and extended it in December 2026. The core executes a preloaded 32-bit instruction stream supporting `ADD`, `MUL`, `LW`, `SW`, and `NOP`.

{% include ooo-core/architecture.html %}

**Rename and dispatch.** Two decoders feed an in-order dispatcher. The register alias table (RAT) maps pending destinations to reorder buffer (ROB) tags, and the younger lane can see the older lane’s new tag in the same cycle. Operands come from the architectural register file, a completed ROB entry, or the current common data bus (CDB) broadcast. Unresolved operands wait on their producer tags. A blocked first lane holds the second lane.

**Issue and retire.** Each reservation station issues its oldest ready operation. The load/store queue (LSQ) issues from its FIFO head to preserve memory order. The single CDB broadcasts the oldest pending result and wakes dependent operands. The ROB retires up to two ready entries from its head each cycle, writes register results in order, and clears only RAT mappings that still point to the retiring tag.

[Microarchitecture documentation]({{ source }}/docs/MICROARCHITECTURE.md)

## Optimizations

- **Early store issue.** A store at the LSQ head can issue as soon as its base and data are ready. The baseline also waits for the store to reach the ROB head. The preloaded stream executes non-speculatively, and FIFO issue keeps younger loads behind the write even when memory updates before retirement.
- **Fast store ready.** The store’s ROB entry becomes ready on the memory-write edge, one cycle earlier than the baseline’s registered completion pulse.
- **Pipelined MUL.** The multiplier computes the product at issue and carries its value and ROB tag through six elastic result stages. It accepts up to one independent MUL per cycle when the first stage has room. CDB backpressure can hold the pipeline, and uncongested issue-to-writeback latency stays at six cycles.

## Verification

All **eight configurations** passed **31 directed tests**, **5 microbenchmarks**, and **1,000 random programs** each, for **8,288 successful configuration-test runs** in GitHub Actions.

The SystemVerilog testbench compares issued operands, CDB values, memory writes, and both retirement lanes against a sequential reference model. It also checks structural invariants and oldest-first selection in flight, then compares final registers and memory after the core drains. Directed cases cover same-cycle dependencies, tag reuse and wraparound, and LSU turnover.

[Passing GitHub Actions matrix]({{ repo }}/actions/runs/{{ evidence.ci_run }})

## Cycle-level simulation results

The reproducible random suite ran in Verilator 5.020 with seed 1. Baseline `000` disables all three optimizations and optimized `111` enables them all. Both execute the same {{ evidence.random_suite.instructions }} instructions across {{ evidence.random_suite.programs }} programs. Aggregate IPC divides those instructions by the total simulated cycles.

### Optimization attribution

{% include ooo-core/shapley.html %}

The Shapley calculation averages the marginal cycle savings over every order of enabling the optimizations. This accounts for interactions such as early store issue hiding some of the extra cycle eliminated by fast store completion.

### Microbenchmarks

{% include ooo-core/comparison.html rows=evidence.microbenchmarks label="Benchmark" comparison="Optimized" scale=99 caption="Simulated execution cycles. All bars use the same scale." %}

The independent MUL stream drops from **99 to 24 cycles** because consecutive operations can occupy different result stages. The dependent ADD chain stays at **82 cycles** because each ADD waits for the preceding result and the ADD latency stays at four cycles.

### Bottleneck analysis

{% include ooo-core/comparison.html rows=evidence.bottlenecks label="Counter" comparison="With changes" caption="Random-suite cycle counters. Each row uses its own scale." %}

Early store issue clears LSQ entries sooner, and the MUL pipeline reduces time spent waiting for the ROB head to finish. Together the optimizations expose more instruction-level parallelism. With all three enabled, more results are ready together, raising contention on the single-result-per-cycle writeback bus even as total execution cycles fall.

### Reproduce the results

At reviewed commit `{{ evidence.revision | slice: 0, 7 }}`, run `make regress` for the verification matrix and `make bench` to regenerate the benchmark and ablation results.

[GitHub project]({{ page.github_url }}) · [Benchmark CSV]({{ source }}/results/benchmark.csv) · [Ablation analysis]({{ source }}/results/ablation.md)
