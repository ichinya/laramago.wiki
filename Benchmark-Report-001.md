> Historical report migrated on 2026-11-20 from [docs/benchmarks/README.md at 36326ba6dbbc](https://github.com/ichinya/laramago/blob/36326ba6dbbcedf56466fb527299012d64acd224/docs/benchmarks/README.md). [Original bytes](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/README.md.txt). Capture-time statuses and limitations are retained.

# Benchmarks

## Current verified results

- [Linux performance and memory: current optimized source](https://github.com/ichinya/laramago/wiki/Benchmark-Report-014).
- [Current source: depth matrix](https://github.com/ichinya/laramago/wiki/Benchmark-Report-003).
- [Current source: complete Composer verification](https://github.com/ichinya/laramago/wiki/Benchmark-Report-038).

[Native Windows measurements on the same application](https://github.com/ichinya/laramago/wiki/Benchmark-Report-039) are collected separately; Windows Job Object committed memory and Linux cgroup memory including file cache are different metrics.

## Original protocol

- [Anonymous application benchmark](https://github.com/ichinya/laramago/wiki/Benchmark-Report-006).
- [Public depth witnesses and timing protocol](https://github.com/ichinya/laramago/wiki/Benchmark-Report-002).

## Archived experiments

Intermediate reports and rejected experiments were removed from the current tree to reduce repository clutter. Their exact original Markdown and JSON remain available in the immutable commit linked below. No analyzer source, test fixture, measurement or diagnostic record was edited by this cleanup. Historical receipts retain their capture-time publication state.

| Study | Summary | Complete observations |
| --- | --- | --- |
| analyzer-depth-optimized-2026-10-20 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-004) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/analyzer-depth-optimized-2026-10-20.json) |
| analyzer-depth-refresh-2026-10-20 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-005) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/analyzer-depth-refresh-2026-10-20.json) |
| cpu-coalesce-facts-and-larastan-2026-10-20 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-007) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-coalesce-facts-and-larastan-2026-10-20.json) |
| cpu-compact-issue-facts-and-larastan-2026-10-20 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-008) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-compact-issue-facts-and-larastan-2026-10-20.json) |
| cpu-compressed-syntax-and-larastan-2026-10-19 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-009) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-compressed-syntax-and-larastan-2026-10-19.json) |
| cpu-extra-scan-facts-and-larastan-2026-10-20 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-010) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-extra-scan-facts-and-larastan-2026-10-20.json) |
| cpu-inertia-eligibility-and-larastan-2026-10-19 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-011) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-inertia-eligibility-and-larastan-2026-10-19.json) |
| cpu-issue-source-and-larastan-2026-10-19 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-012) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-issue-source-and-larastan-2026-10-19.json) |
| cpu-memory-and-wsl-2026-10-19 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-013) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-memory-and-wsl-2026-10-19.json) |
| cpu-profile-and-optimization-2026-10-16 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-015) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-16.json) |
| cpu-profile-and-optimization-2026-10-17 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-017) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-17.json) |
| cpu-profile-and-optimization-2026-10-17-pass-2 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-016) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-17-pass-2.json) |
| cpu-profile-and-optimization-2026-10-18 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-033) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18.json) |
| cpu-profile-and-optimization-2026-10-18-pass-10 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-018) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-10.json) |
| cpu-profile-and-optimization-2026-10-18-pass-11 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-019) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-11.json) |
| cpu-profile-and-optimization-2026-10-18-pass-12 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-020) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-12.json) |
| cpu-profile-and-optimization-2026-10-18-pass-13 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-021) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-13.json) |
| cpu-profile-and-optimization-2026-10-18-pass-14 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-022) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-14.json) |
| cpu-profile-and-optimization-2026-10-18-pass-15 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-023) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-15.json) |
| cpu-profile-and-optimization-2026-10-18-pass-16 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-024) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-16.json) |
| cpu-profile-and-optimization-2026-10-18-pass-2 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-025) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-2.json) |
| cpu-profile-and-optimization-2026-10-18-pass-3 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-026) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-3.json) |
| cpu-profile-and-optimization-2026-10-18-pass-4 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-027) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-4.json) |
| cpu-profile-and-optimization-2026-10-18-pass-5 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-028) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-5.json) |
| cpu-profile-and-optimization-2026-10-18-pass-6 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-029) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-6.json) |
| cpu-profile-and-optimization-2026-10-18-pass-7 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-030) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-7.json) |
| cpu-profile-and-optimization-2026-10-18-pass-8 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-031) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-8.json) |
| cpu-profile-and-optimization-2026-10-18-pass-9 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-032) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-profile-and-optimization-2026-10-18-pass-9.json) |
| cpu-scan-facts-and-larastan-2026-10-20 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-034) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-scan-facts-and-larastan-2026-10-20.json) |
| cpu-shared-walk-and-larastan-2026-10-19 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-035) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-shared-walk-and-larastan-2026-10-19.json) |
| cpu-string-helper-and-larastan-2026-10-19 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-036) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/cpu-string-helper-and-larastan-2026-10-19.json) |
| native-full-check-2026-10-20 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-037) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/native-full-check-2026-10-20.json) |
| optimization-check-2026-10-16 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-040) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/optimization-check-2026-10-16.json) |
| retained-roots-2026-10-20 | [Markdown](https://github.com/ichinya/laramago/wiki/Benchmark-Report-041) | [JSON](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/retained-roots-2026-10-20.json) |
