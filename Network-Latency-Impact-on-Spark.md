# Test Plan: GCE Regional Virtualization — Network Latency Impact on Dataproc Spark

## Background & Motivation

GCE is launching **regional virtualization**, which will increase VM-to-VM network roundtrip
latency from ~1ms to **2–5ms** (a 2–5× increase). While this may seem minor in absolute terms,
Spark jobs are highly sensitive to this change because they rely heavily on fast inter-machine
communication to move data during computation.

This document:
1. Explains which types of Spark jobs are at risk and **why**
2. Describes the expected 2-group rollout scenario and its unique implications
3. Provides a structured test plan to measure actual impact before GCE rollout

**Target audience:** Engineering leadership, product managers, and Dataproc SREs.

---

## How Spark Uses the Network (Key Concept)

A Spark job breaks work into **stages**. Within a single stage, each machine processes its
local data independently — no network needed. But when moving between stages (e.g., grouping
records by key, joining two tables), Spark must **shuffle** data: every machine sends some of
its data to every other machine over the network.

```
Stage 1 (local)         Shuffle (network)        Stage 2 (local)
  Node A: process        A→B, A→C, A→D            Node B: aggregate
  Node B: process   →    B→A, B→C, B→D    →       Node C: aggregate
  Node C: process        C→A, C→B, C→D            Node D: aggregate
```

Higher network latency directly slows down this shuffle phase. The more a job shuffles,
the more it is affected.

---

## Part 1: Impact Analysis — Which Jobs Are Affected?

### Scenario A: Uniform Latency Increase (All VMs affected, 1ms → 2–5ms)

#### High Impact

**1. Shuffle-heavy SQL jobs (joins, GROUP BY, ORDER BY)**

*Why it matters:* When Spark joins two tables or groups rows by a key, it must redistribute
all rows across the entire cluster — every machine sends data to every other machine. With
10 workers, a single shuffle involves up to 10×10 = 100 network connections. Each connection
now takes 2–5× longer to establish and receive an acknowledgement.

For a query that does 5 joins (e.g., TPC-DS Q64), this multiplies: 5 shuffle stages × 100
connections × 3× latency = significantly higher wait time, especially when each shuffle block
is small (kilobytes) so the latency cost is large relative to transfer time.

*Typical example:* An analytics dashboard query joining orders, customers, and products
tables could slow by 10–30% depending on data size and partition count.

**2. Jobs with many small shuffle blocks**

*Why it matters:* Think of shuffle as sending many small packages vs. a few large ones.
When latency increases, the cost of "knocking on the door" for each package becomes
proportionally higher. A job that produces 10,000 shuffle blocks of 10KB each will feel
the latency hit 10,000 times. A job with 100 blocks of 1MB each feels it only 100 times.

*Who is affected:* Jobs on large clusters (50+ nodes) or jobs with many distinct keys
(high-cardinality aggregations, user-level analytics) tend to produce many small shuffle blocks.

**3. Iterative machine learning jobs (k-means, ALS, logistic regression)**

*Why it matters:* ML training algorithms repeat the same shuffle pattern dozens to hundreds
of times — once per training iteration. Each iteration ends with all machines aggregating
their gradient/model updates over the network. If 3× latency adds 50ms per iteration and
the model trains for 100 iterations, total overhead is 5 seconds extra per job.

*Typical example:* A recommendation model trained nightly with 50 iterations, where each
iteration currently takes 30s (30% of time is shuffle), could see 10–15% total runtime increase.

**4. Structured Streaming / real-time jobs**

*Why it matters:* Streaming jobs process micro-batches every few seconds. Their entire
value depends on low end-to-end latency. A 3× increase in network latency can push
per-batch processing time above the trigger interval, causing **batch backlog** — where
new data arrives faster than old batches complete. This triggers a downward spiral of
increasing lag that cannot self-recover without manual intervention.

*SLA risk:* Any streaming job with a latency SLA under 30s is at elevated risk.

**5. Jobs with high task counts**

*Why it matters:* Every task requires the driver to send instructions to a worker and
receive a completion signal — two network roundtrips. For a job with 50,000 tasks running
on 50 machines (1,000 tasks per machine), task scheduling alone involves 100,000 RPCs.
At 1ms each, this is 100s of overhead amortized across parallel workers. At 3ms, it's 300s.

**6. Dynamic resource allocation (auto-scaling)**

*Why it matters:* Dataproc automatically adds/removes executors based on load. Each
executor addition or removal involves registration handshakes over the network. Increased
latency slows down how quickly the cluster can react to demand spikes, potentially causing
jobs to wait longer before compute resources are available.

#### Moderate Impact

**7. Broadcast joins (small table joined to large table)**

*Why:* Spark sends a copy of the small table to every worker once. This is a single
fan-out operation, not all-to-all, so the impact is proportional to cluster size but
happens only once per query. A 10-worker cluster sending a 500MB broadcast table will
feel the latency at all 10 connections, but only at the start of that stage.

#### Low / No Impact

**8. CPU/compute-bound jobs without shuffle**

*Why not affected:* If a job only filters, transforms, or aggregates data that is already
local on each machine (no redistribution required), there is no inter-machine communication
to be slowed by latency. ETL jobs that read from GCS, apply transformations, and write back
to GCS fall into this category.

**9. GCS I/O-dominated jobs**

*Why not affected:* GCS access latency (~10–100ms) already dwarfs the VM-to-VM latency
change (1ms → 5ms). These jobs are bottlenecked on storage, not network-between-VMs.

---

### Scenario B: Two-Group Rollout (Only Cross-Group Traffic Affected)

#### What This Means

In a phased rollout, GCE may migrate a **subset of VMs** to regional virtualization first,
creating two groups:
- **Group A** (old): intra-group roundtrip remains ~1ms
- **Group B** (new): intra-group roundtrip remains ~1ms
- **A↔B cross-group**: roundtrip increases to 2–5ms

```
Group A (1ms RTT)         │        Group B (1ms RTT)
  Node A1                 │          Node B1
  Node A2   ←──────── 2-5ms ──────→  Node B2
  Node A3                 │          Node B3
```

When Dataproc launches a cluster, workers are typically distributed across the cluster's
node pool. Unless there is explicit affinity configuration, **a single Spark cluster will
likely have workers in both groups**, meaning shuffle traffic will regularly cross the
group boundary.

#### Why This Is Still Risky

Even though latency between same-group nodes stays at 1ms, Spark shuffle is inherently
**all-to-all**: every reducer fetches blocks from every mapper regardless of group affinity.
For a 20-node cluster split evenly (10 in Group A, 10 in Group B), roughly **50% of all
shuffle fetch requests will be cross-group** and experience the higher latency.

The effective average latency increase for shuffle is therefore proportional to the fraction
of cross-group traffic, not a simple binary. In practice:
- 50/50 cluster split → ~50% of fetches affected → roughly 1.5–3× effective latency for shuffle
- 80/20 cluster split → ~32% of fetches affected → smaller but still measurable regression

#### Unique Risks in the Two-Group Case

**Straggler amplification:** A task that happens to be a reducer on Group A, fetching from
many Group B mappers, will consistently finish later than tasks with same-group data. Spark's
straggler detection may speculatively re-run these tasks, wasting resources and inflating
runtime further.

**Inconsistent job duration:** Two identical jobs submitted at different times may have
different runtime depending on how Spark schedules tasks to machines. This makes performance
inconsistency harder to diagnose.

**Broadcast join penalty:** The driver sends the broadcast to all workers. Workers in the
opposite group incur the full 2–5ms penalty for receiving the broadcast table.

**Testing implication:** For Scenario B, we must capture **per-task shuffle fetch locality**
to understand what fraction of fetches were cross-group, and correlate this with the
regression magnitude.

---

## Part 2: Test Plan

### Objectives

| # | Objective |
|---|-----------|
| 1 | Quantify end-to-end job duration regression for each workload category |
| 2 | Identify which Spark internal metrics (shuffle fetch time, scheduling delay) drive the regression |
| 3 | Validate or refute whether existing Spark timeout/retry configs are adequate |
| 4 | For Scenario B, measure how cross-group traffic fraction correlates with regression |
| 5 | Identify configuration mitigations that reduce regression to acceptable levels |

---

### Test Environments

#### Environment Setup

| | Baseline | Scenario A (Uniform) | Scenario B (Two Groups) |
|--|----------|----------------------|--------------------------|
| Network RTT | ~1ms | 2ms and 5ms | 1ms intra-group, 2–5ms cross-group |
| How to emulate | — | `tc netem` on all VMs | `tc netem` on cross-group traffic (mark VMs with labels) |
| Cluster size | 20 workers (n2-standard-8) | Same | Same, split 10+10 |
| Spark version | Dataproc 3.5.x defaults | Same | Same |
| Data storage | GCS | Same | Same |

**Latency emulation command (on each VM for Scenario A):**
```bash
# Add 1ms one-way delay (= 2ms RTT) to all outbound traffic
tc qdisc add dev eth0 root netem delay 1ms
# For 5ms RTT:
tc qdisc add dev eth0 root netem delay 2.5ms
```

**For Scenario B:** Apply the delay only to cross-group traffic using IP-range-based rules
(Group A VMs get delay only for packets destined to Group B IP range).

---

### Workloads to Test

#### W1: TPC-DS SQL (shuffle-heavy analytics)
- **Purpose:** Representative of typical BI/analytics Spark jobs
- **Data:** 100GB (Scale Factor 100) Parquet on GCS
- **Queries:** Full TPC-DS suite; prioritize Q7, Q19, Q27, Q42, Q52, Q64, Q88
- **Why these queries:** They involve 3–6 joins and multi-level aggregations, maximizing shuffle
- **Tool:** `spark-submit` with `TPCDSQueryBenchmark.scala` (existing in this repo at
  `sql/core/src/test/scala/org/apache/spark/sql/execution/benchmark/TPCDSQueryBenchmark.scala`)

#### W2: Sort / TeraSort (pure shuffle benchmark)
- **Purpose:** Isolate shuffle impact with no SQL overhead or GCS bottleneck
- **Data:** 100GB random key-value pairs
- **Why:** Sort requires a full redistribution of all data — 100% of job time is shuffle
- **Metric:** Total time, fetch wait time; regression here directly reflects latency impact

#### W3: K-Means ML Training (iterative ML)
- **Data:** 50M points × 100 features
- **Config:** 10 clusters, 20 iterations
- **Why:** Captures latency amplification across iterations
- **Metric:** Total time **and** per-iteration time (to see if latency accumulates linearly)

#### W4: Structured Streaming (real-time latency)
- **Setup:** Rate source → windowed aggregation → stateful join → memory/file sink
- **Trigger interval:** 10 seconds
- **Duration:** 30 minutes (steady state)
- **Metric:** Batch processing time (p50/p95/p99), input lag

#### W5: Small Shuffle Block Stress Test (microbenchmark)
- **Purpose:** Directly test how block count × latency interacts
- **Setup:** Synthetic job producing N blocks of size S
  - N: 1,000 / 10,000 / 100,000 blocks
  - S: 1KB / 100KB / 1MB
- **Metric:** Total fetch time per configuration → reveals the latency × count interaction curve

#### W6: Dynamic Allocation Scale-Up
- **Setup:** Submit a job that starts underutilizing then spikes in resource demand
- **Metric:** Time from demand spike to new executors becoming active (executor registration latency)

---

### Key Metrics

| Metric | Where to Find | What It Tells Us |
|--------|---------------|------------------|
| Total job wall-clock time | Spark History Server → Application tab | Top-level user impact |
| Stage duration | Stage tab | Which stages regress most |
| **Shuffle fetch wait time** | Stage → Task metrics | Pure latency cost of shuffle |
| Shuffle remote bytes read | Stage metrics | Volume of cross-machine data |
| Task scheduling delay | Stage timeline | Driver→executor RPC overhead |
| Executor heartbeat failures | Event logs | Whether timeout configs need adjustment |
| GC time | Executor tab | Rule out memory pressure as confound |
| Per-task duration distribution | Task list | Identify stragglers in Scenario B |

**For Scenario B additionally:**
- Fraction of shuffle fetches to cross-group nodes (requires custom instrumentation or
  correlating task-to-node assignment with group membership)
- Straggler rate (tasks that took >2× median task time in the same stage)

---

### Test Execution Protocol

1. **Warm-up run:** Run each workload once before recording results (JIT compilation warm-up,
   GCS metadata caching)
2. **Repetitions:** 3 runs per workload per configuration; report median and p95
3. **Isolation:** One workload at a time; no competing jobs; stable cluster state
4. **Log collection:** Save full Spark event logs after each run for offline analysis
5. **Config snapshot:** Record all `spark.*` properties and cluster configuration at test time
6. **Order:** Run baseline → 2ms → 5ms → Scenario B in sequence on the same cluster image

---

### Analysis Framework

For each workload, report:

| Metric | Baseline | 2ms RTT | 5ms RTT | Scenario B |
|--------|----------|---------|---------|------------|
| Job duration (median) | | | | |
| Shuffle fetch wait (p95) | | | | |
| Regression % vs. baseline | — | | | |
| Straggler rate | | | | |

**Regression classification:**
- **Green (< 5%):** No action needed
- **Yellow (5–15%):** Investigate mitigations; re-test
- **Red (> 15%):** Escalate; evaluate blocking or architectural changes

---

### Configuration Mitigations to Evaluate

If regressions are found, test the following configuration changes against the affected workloads:

| Configuration | Change | Expected Effect |
|--------------|--------|-----------------|
| `spark.sql.shuffle.partitions` | Reduce (e.g., 200→100) | Fewer, larger blocks reduce latency hit count |
| `spark.reducer.maxSizeInFlight` | Increase (48m→96m) | Larger batch fetches amortize per-RTT overhead |
| `spark.shuffle.push.enabled` | Enable | Converts random small reads to sequential; reduces per-block RTT cost |
| `spark.shuffle.io.maxRetries` | 3→5 | Tolerate transient fetch failures at higher latency |
| `spark.network.timeout` | 120s→180s | Prevent false executor timeouts |
| `spark.locality.wait` | Tune for Scenario B | Prefer local (same-group) task placement |

---

### Deliverables

1. **Regression summary table** — one row per workload, columns for each latency scenario
2. **Root cause breakdown** — what fraction of regression is shuffle fetch vs. scheduling vs. other
3. **Scenario B analysis** — cross-group traffic fraction vs. observed regression
4. **Recommendation** — one of:
   - Proceed with rollout (green across the board)
   - Proceed with specific config changes applied to all Dataproc clusters
   - Block rollout pending further investigation or architectural mitigations
5. **Updated Spark config recommendations** for clusters in 2–5ms latency environments

---

### Timeline

| Week | Activity |
|------|----------|
| W1 | Environment setup, latency emulation validation, baseline runs |
| W2 | Scenario A tests (W1–W5 workloads at 2ms and 5ms) |
| W3 | Scenario B tests (two-group split), straggler analysis |
| W4 | Mitigation testing, analysis, report writeup |