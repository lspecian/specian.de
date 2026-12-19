+++
title = "Ostro, Temporal and DBOS on one homelab cluster"
description = "Three ways to make a workflow survive a crash, measured on the same hardware, and how the third one got built."
date = 2026-12-19
draft = false

[taxonomies]
tags = ["durable-execution", "ostro", "temporal", "dbos", "benchmarks", "agents"]

[extra]
toc = true
+++
Durable execution means a workflow written as ordinary code keeps going after the process running it dies: it continues
from where it stopped instead of starting over or losing the work. Payments, order pipelines and AI agents that wait for
a human approval use it.

I wrote one of these systems, Ostro, which reached 1.0 on 16 December. I benchmarked it against Temporal and DBOS on the
same hardware, with the same load generator, after reviewing the other two configurations. This post has the numbers,
their limits, and some notes on how Ostro was built.

## Where it sits in an architecture

Most backends already have the pieces durable execution replaces: a queue, a cron job, a status column in a table, and
retry logic spread across services. A long process, such as an order that charges a card, reserves stock and books a
courier, is then split into handlers that pass messages and record their progress. When one step fails halfway, someone
has to write the code that notices, retries or undoes the earlier steps, and that code is usually the least tested part
of the system.

A durable execution engine takes over that coordination. The process is written as one function. Each call to the
outside world, such as a payment API, a database write or a model call, is recorded as a step. The engine stores the
result of every finished step, so after a crash the function is replayed, finished steps return their saved results
instead of running again, and execution continues from the first step that hadn't finished. Timers and waits for an
external signal, such as a human approval, are stored the same way, so a workflow can sleep for days without holding a
process.

In practice it sits between the API layer and the services it calls. The API starts a workflow and returns, workers
run the steps, and the engine keeps the history. When the caller needs the outcome, it asks the
engine: it can wait on the run's result, poll its status, or have the workflow's last step send a webhook or a message. The services themselves don't change, but their calls need to be safe
to retry, because a step that crashed after the call but before its result was saved will run again.

![A durable execution engine between the API layer and the workers that call payment, database and model services; a human approval arrives as a signal](durable-architecture.svg)

The public examples are mostly from Temporal, which has been around longest. Its users page lists Coinbase for crypto
transactions, ANZ for home-loan origination, Maersk for logistics, Netflix for infrastructure and media workflows, and
Vinted at 10 to 12 million workflows a day. AI agents are the newer case. An agent run is a long chain of model and tool
calls, each slow and paid for, often with a pause for a human, which is the pattern durable execution was built for.
OpenAI and Temporal built an integration that runs agents from OpenAI's Agents SDK as Temporal workflows, generally
available since March 2026. DBOS and LangGraph offer the same idea for agents in different forms: DBOS as a library
on top of Postgres, LangGraph as checkpoints saved between steps of an agent graph.

The repeated paid calls row in the results below comes from this case: when an agent crashes, every model call that
gets made again costs money.

## Three designs

Temporal runs a server cluster backed by a database. Workers poll it for tasks. Workflow code has to be deterministic,
because after a crash Temporal rebuilds the workflow's state by replaying it against the recorded event history.

DBOS is a library inside your application. Each step's result is checkpointed into your Postgres, and after a crash the
workflow resumes from the last completed step. There is no separate server.

Ostro is one static binary with its own replicated log and no external database. Workflows are WebAssembly components
with one interface contract, so they can be written in Rust, Python or TypeScript and replayed deterministically. It runs
as a single node or as a 3-node cluster that acknowledges a write once a quorum has it.

DBOS has the smallest footprint if you already run Postgres. Temporal has years of production use, a large ecosystem and
many SDKs. Ostro has one binary to deploy and nothing else to operate.

## The setup

- One Kubernetes cluster at home, three nodes, shared with other workloads. The system under test runs on one node
  (2× Xeon E5-2667 v4, NVMe storage); the load generator and a mock LLM service run on a second.
- The same envelope for every system: 8 vCPU and 16 GiB. Temporal and DBOS each fit one Postgres 17 inside it.
- Ostro 1.0 (measured on rc.5, which differs only in tests and the Helm chart), Temporal server 1.32.2 with the
  TypeScript SDK, DBOS Transact for TypeScript 5.7.0.
- Three runs of each test; the table shows the mean.

The first run was unfair to Temporal: I had left the TypeScript SDK's default of 100 concurrent activities per worker,
which capped it well below its envelope. For the numbers below I reviewed the Temporal and DBOS configurations against
their docs and reran them with more activity slots, more worker heap, the web UI off (Ostro's is off too), and a finer
load ladder so no system is rounded down between steps. Temporal's numbers went up; it is still the slowest in most
rows. If you run Temporal in production and see something else I should change, I'd like to know.

The data comes from five campaigns:

1. 4–5 December: a pass over all three systems, and calibrating the mock LLM against a real local model.
2. 10 December: the crash phases with a real 35B model behind a proxy that counts paid calls. The "repeated paid
   calls" row comes from these.
3. 11–13 December: Ostro rc.3.
4. 13–14 December: the Temporal and DBOS fairness rerun.
5. 15–16 December: Ostro rc.5, the candidate that became 1.0.

## Results

| | Ostro HA (3 nodes) | Ostro single | DBOS | Temporal |
|---|---|---|---|---|
| Saga workflows/s sustained | 500 | 500 | 150 | 20 |
| 10,000 parked agents: drain after release | 63 s | 59 s | 57 s | 315 s |
| 10,000 parked agents: peak memory | 4.9 GB | 1.4 GB | 1.6 GB | 5.7 GB |
| Storage per parked agent | 293 KiB | 97 KiB | 66 KiB | 312 KiB |
| 20,000 timers at 25/s: peak memory | 1.6 GB | 0.5 GB | 0.8 GB | 4.5 GB |
| 20,000 timers at 25/s: storage per workflow | 50 KiB | 17 KiB | 6.6 KiB | 191 KiB |
| Setup to ready | 25 s | 19 s | 31 s | 50 s |
| Paid LLM calls repeated after 3 crashes* | 4 | 18 | 4 | 4 |
| Lost runs under kill -9 | 0 | 0 | 0 | 0 |

\* Ostro's third repetition ran while the model server was slow and repeated more calls (32 for HA, 56 for single), so
this row shows the first two. With all three, the means are 13 and 31.

![Sustained saga throughput: Ostro HA 500, Ostro single 500, DBOS 150, Temporal 20 workflows per second](throughput.svg)

![10,000 parked agents: drain time, peak memory and storage per agent for each system](parked-agents.svg)

"Sustained" is the highest ladder step where the system kept up with the offered rate and latency stayed flat. At the
next step, Ostro reached 675/s of 750 offered, DBOS 225 of 250 and Temporal 27 of 30.

On throughput, Ostro has no round trip to a separate database per step, which on this hardware comes to about 3×
DBOS and 25× Temporal. DBOS stores the least per workflow and drains parked agents slightly faster than Ostro.

Ostro HA uses about three times the memory of the single node while 10,000 agents are parked. That doubled between rc.3
and rc.5 because of a change that releases a worker slot before waiting for the commit. The same change cut the drain
time from 132 s to 63 s, so I kept it, and memory is next on the list.

Single-node Ostro repeats the most paid model calls after a crash. One process holds every call in flight, so killing
it replays all of them, while Temporal and DBOS spread in-flight work over several worker pods and only the killed pods
replay. As a 3-node cluster Ostro repeats 4, like the other two.

No system lost a run after its process or database was killed. Temporal produced 3 duplicate idempotency keys when its
database was killed; the others produced none.

## Limits

- The systems ran on different days: Temporal and DBOS on 13–14 December, Ostro on 16 December. Other workloads on
  the cluster may have differed.
- Not every row was rerun. The DBOS agent-throughput phases and the real-model crash phases for Temporal and DBOS come
  from earlier campaigns.
- The agent test tops out at 32 agents per second. All four kept up at that rate, so it doesn't separate them.
- Ostro HA acknowledges after a quorum of three; Temporal and DBOS here use one unreplicated Postgres. Ostro's listener
  uses TLS; the other two are plaintext.
- Temporal limits payloads to 2 MB by default; that's configurable, and I kept the default. Open-source DBOS keeps
  sleeping workflows in process memory, so losing a pod permanently needs its paid control plane or a manual recovery
  call; the benchmark restarts the same pod.
- One homelab with old Xeons. Absolute numbers will differ on other hardware, and the ratios come from one setup.

The configurations and raw results are in the
[durable-bench repository](https://github.com/lspecian/durable-bench).

## How Ostro was built

Ostro went from an empty repository on 18 November to 1.0 on 16 December: 28 days and 1,494 commits. Most of the code
wasn't written by hand. I wrote the roadmap with an AI assistant and handed it to Claude Code running the GSD workflow,
which split it into 15 phases and 284 plans and executed them with parallel agents, each in its own git worktree.

Testing carried most of the weight. A Jepsen-style checker injects partitions, kill -9, clock skew and stalled disks,
and the 1.0 gate ran two seeds for 30 minutes each with no lost or duplicated acknowledged runs. Crash-injection
campaigns add thousands of faults, with an oracle that checks every acknowledged run. Fifteen fuzz targets found a
denial-of-service bug in cron parsing and a bug in reading signature files, both fixed. The release build also enforces
benchmark thresholds: 142,091 steps/s on a single node and 89,497 on a 3-node cluster with commit p99 of 17.6 ms, on a
48-core machine.

My part was mostly decisions. CI was running on a nearly full hard disk on the cluster until I restricted it to NVMe. I
dropped macOS from 1.0, cut release candidates early, and deferred fairness tuning. A Jepsen failure that looked like data
loss was a bug in the test harness. The 2-hour soak test failed shortly before 1.0, on a full-snapshot slowdown the
benchmarks hadn't caught. No data was lost, so I released and put it first on the 1.0.x list.

More on the general workflow in [how I build software with agents](/blog/building-software-with-agents/).

Ostro is Apache-2.0 at [github.com/lspecian/ostro](https://github.com/lspecian/ostro). Next for 1.0.x: the soak tests,
the snapshot slowdown, a benchmark across three separate machines, and the Python and TypeScript SDK packages on PyPI
and npm.
