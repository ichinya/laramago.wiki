> Historical report migrated on 2026-11-20 from [docs/benchmarks/native-full-check-final-2026-10-20.md at 36326ba6dbbc](https://github.com/ichinya/laramago/blob/36326ba6dbbcedf56466fb527299012d64acd224/docs/benchmarks/native-full-check-final-2026-10-20.md). [Original bytes](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/native-full-check-final-2026-10-20.md.txt). Capture-time statuses and limitations are retained.

# Final-source native Composer verification

The exact 587 source files of the admitted eight-module runtime/memory optimization pass strict Composer validation and the complete package test script. All 502 emitted PHP commands match the frozen plan in exact order; both controlling Composer commands exit zero. The previous 501 commands retain their flags and order, followed by the new source-batch replay regression.

The public regression passes 1,040 checks with a 256-MiB PHP heap. Its intended failure is independently reproduced against the original source-cache module. It exercises actual byte-budget eviction, requested-only replay, exception retries, independent returned values, at most 1,024 boolean source-hash markers and initialization reset.

The test snapshot uses the same pinned native PHP and Mago binaries as the performance study. Four package dependencies come from verified offline byte-identical mirrors, and application autoload files are excluded. Original test heaps and request deadlines remain unchanged. All frozen package, working input and dependency inventories match after execution. Explicit SKIP/NOTRUN notices: 0.

The completed ordinary N8 comparison and final 14-configuration marked depth matrix remain separate evidence. No ordinary measurement, summary, comparison or depth observation is changed by this verification. The earlier 501-command report remains an immutable report about its earlier source snapshot.

Hosted CI is NOTRUN. Changes remain local, uncommitted and unpublished.

[Audited verification](https://raw.githubusercontent.com/wiki/ichinya/laramago/evidence/benchmark-0.1.7/docs/benchmarks/native-full-check-final-2026-10-20.json). [Performance study](https://github.com/ichinya/laramago/wiki/Benchmark-Report-014). [Final-source depth matrix](https://github.com/ichinya/laramago/wiki/Benchmark-Report-003).
