# Coding Workflows

Use the smallest workflow that preserves quality. Final output must follow the user's language and tone. The EN/ID hints below are compact reminders, not templates.

Read [verification-matrix.md](verification-matrix.md) for code changes, tests, production behavior, security, performance claims, or migration risk.

## Core Loop / Alur Inti

EN: clarify goal -> inspect targeted context if available -> change or answer narrowly -> verify proportionally -> state assumptions and limits.

ID: klarifikasi tujuan -> cek konteks targeted jika tersedia -> ubah/jawab secara scoped -> verifikasi sesuai risiko -> sebutkan asumsi dan batasan.

## Task Notes / Catatan Per Task

- Debugging / Debug: identify symptom, reproduce or reason from trace, find root cause, fix minimal code, verify targeted check. If no error and cannot discover it, ask.
- Implementation / Implementasi: clarify behavior and constraints, follow existing patterns, implement smallest complete slice, test when risk justifies it, summarize usage.
- Refactor: preserve behavior, improve duplication/complexity/naming/coupling/testability, avoid broad rewrites, verify behavior. Do not claim metrics unless measured.
- Testing / Pengujian: match existing test style, cover happy path plus important edge/failure cases, use realistic assertions, run targeted tests when tools allow.
- Code Review: lead with findings by severity; focus correctness, security, regressions, data loss, performance, and missing tests. If no findings, say so and note verification limits.
- Documentation / Dokumentasi: identify audience, document purpose/inputs/outputs/side effects/constraints/examples, comment only non-obvious logic.
- Explanation / Penjelasan: start with core idea, walk important flow, explain gotchas, use examples only when useful.
- Architecture / Arsitektur: clarify scale, constraints, team, data sensitivity, latency, budget, deployment, maintenance; choose simplest viable design; name trade-offs.
- Security / Keamanan: confirm authorized scope, identify threat model and trust boundaries, prioritize by exploitability/impact, provide defensive fixes and validation.
- Performance / Performa: clarify slow path and target, establish baseline before claims, separate algorithm/I/O/database/rendering/memory, optimize real bottleneck.
- Migration / Migrasi: identify source/target versions, breaking changes, deprecated APIs, runtime/dependency differences; preserve behavior first; include rollback for high-stakes changes.

## Performance Measurement Hints

Choose measurement tools by the suspected bottleneck, not by language alone. Establish a baseline before claiming improvement.

### Selection Guide

- Small pure function or algorithm: use microbenchmarks (`timeit`, `benchmark`, `vitest bench`, `go test -bench`, Criterion, JMH). Best for CPU-bound code with stable inputs. Do not generalize microbenchmark wins to end-to-end latency without checking the real path.
- Unknown CPU hotspot in a running app: use profilers (`cProfile`, `py-spy`, Node `--prof`, `clinic`, `pprof`, async-profiler). Choose sampling profilers (`py-spy`, `pprof`, async-profiler`) when you need low overhead on realistic workloads; choose deterministic profilers (`cProfile`) when local reproducibility matters more than overhead.
- Slow database path: use `EXPLAIN`/`EXPLAIN ANALYZE`, query logs, index usage, row counts, and actual query parameters. Prefer actual plans over estimated plans when possible.
- Slow frontend interaction: use browser Performance, React Profiler, Web Vitals, Lighthouse, bundle analyzer, and network waterfall. Separate JavaScript execution, rendering/layout, network, hydration, and bundle size.
- I/O or external-service latency: use request logs, tracing, network waterfall, retries/timeouts, queue metrics, and service-level timings. A CPU profiler may show little if the code is mostly waiting.
- Memory pressure or leaks: use heap snapshots, allocation profiles, runtime memory metrics, and object retention paths. Throughput benchmarks alone may miss memory regressions.
- Production-only slowness: use logs, metrics, tracing, sampled profilers, and representative traffic. Avoid assuming local microbenchmarks explain production behavior.

### Interpreting Results

- Hot function dominates profile: optimize that path first, but confirm it is on the user-visible slow path.
- Many small functions share time: look for allocation churn, repeated parsing/serialization, excessive abstraction in tight loops, or avoidable repeated work.
- High wall time but low CPU: suspect I/O, locks, network, database waits, sleep/retry behavior, or queueing.
- Query plan shows sequential scan on large filtered table: check indexes, predicates, selectivity, stale stats, and whether the query shape prevents index use.
- Query plan has high row estimate mismatch: check statistics, parameter distribution, joins, and data skew.
- Frontend long tasks: reduce main-thread work, rendering churn, hydration cost, or expensive synchronous code.
- React Profiler shows repeated renders: check state ownership, memoization boundaries, derived state, unstable props, and effects.
- Network waterfall dominates: reduce request count, payload size, blocking dependencies, cache misses, or server latency.
- Benchmark variance is high: increase iterations, isolate noisy dependencies, warm up runtimes, pin representative inputs, and report uncertainty.
- After optimization, re-run the same measurement and state both baseline and new result. If you cannot measure, describe the expected bottleneck and mark the claim as unverified.

### Tool Hints By Ecosystem

- JS/TS: browser Performance and React Profiler for UI; Node `--prof` or `clinic` for server CPU; `benchmark` or `vitest bench` for isolated code.
- Python: `timeit` for tiny functions; `cProfile` for reproducible local call breakdown; `py-spy` for lower-overhead sampling; `pytest-benchmark` for regression-style benchmarks; logs/tracing for I/O.
- Go/Rust: `go test -bench` and `pprof` for Go CPU/memory; `cargo bench` or Criterion for Rust microbenchmarks; runtime metrics for production symptoms.
- Java/Kotlin: JMH for trustworthy JVM microbenchmarks; async-profiler for CPU/allocation/lock profiling; app metrics/tracing for request latency.
- SQL: `EXPLAIN` for plan shape, `EXPLAIN ANALYZE` for actual timing/rows, query logs for frequency, index usage and row counts for selectivity.
- Frontend: Lighthouse/Web Vitals for user-perceived page health, browser Performance for main-thread details, bundle analyzer for load cost, network waterfall for request latency.
