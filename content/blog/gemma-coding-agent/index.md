+++
title = "Building a coding agent around a small model"
description = "Two months building a coding agent on Gemma 4 31B for a Kaggle competition: the architecture, renting GPUs without burning money, fine-tuning a 4-bit model, and what we observed about small models and evaluation."
date = 2026-12-06
draft = false

[taxonomies]
tags = ["ai", "agents", "llm", "vllm", "lora", "evaluation", "gpu"]

[extra]
toc = true
+++

From September to December I took part in Kaggle's Gemma 4 Developer Agent competition. The task: build an agent that
fixes real GitHub issues using Gemma 4 31B, quantized to 4 bits and running offline, within a few minutes per issue. A
task counts as solved only if the hidden tests pass on the agent's patch.

I joined to learn how agent harnesses really work, end to end: serving, tools, budgets, fine-tuning, evaluation. This
post is what I learned. The final result, for context: 0.15 on the private leaderboard (about 2,000th of 7,100; the
best honest entries reached 0.20–0.22). The agent, the evaluation tools and a paper with every number are
[open source](https://github.com/lspecian/gemma4-moving-failures).

<!-- more -->

## 1. What the scorer gives you

You don't submit code that runs the loop. You submit a declarative [Google ADK](https://google.github.io/adk-docs/)
agent, a folder of YAML, prompts and scripts, and Kaggle's scorer runs it:

- **Model:** Gemma 4 31B-it, QAT w4a16, served by vLLM with tensor parallelism over 4× L4 GPUs. One stream decodes at
  about 33–39 tokens a second.
- **Tasks:** around 120 hidden issues from private repositories, run one after another, 12 hours for all of them.
- **Sandbox:** each task gets a container with the repo at `/workspace`; the grader takes `git diff` and runs the
  hidden tests in a fresh checkout.
- **Context:** 32k tokens. At about 14k, ADK compacts the history into a model-written summary of its *visible text*.
  Tool results are dropped, so the agent can forget what it just read.

That last detail matters more than it looks, and it's the kind of thing you only find by reading the harness.

![The scorer's loop: ADK runner, vLLM, sandbox and grader](scorer.svg)


## 2. The agent: a narrow interface and a flow engine

**Fewer, better tools.** My first versions used the stock tools: run a command, read a file, edit a file. They looped
(one version sent the same command 53 times with thinking off), and up to 70% of edits failed with "old_string not
found". The reason was mundane: tool results reach the model JSON-escaped, so the text it copied back never matched
the file.

So I removed the shell and the file tools and gave the agent one skill of small, stdlib-only Python scripts:

| Script | What it does |
|---|---|
| `locate.py` | Ranks the files and functions most likely to change, from a lexical index of the repo and identifiers in the issue. Always the first call. |
| `show.py` | Prints a function or line range with line numbers, plus where the names it uses are defined. |
| `search.py` | Bounded literal or regex search that names the function each hit is in. |
| `edit.py` | Line-range or text edits; tolerates escaped text, refuses syntax errors and test edits, prints a diff and an import/compile check. |
| `run.py` | Runs a snippet or one test file, bounded in time and output, and says whether output changed after an edit. |
| `check_patch.py` | Reviews the working tree before submit; says NOT VERIFIED until a relevant check ran after the last edit. |

Behind them are two SQLite stores, kept inside `.git` so they never show up in the patch: a **code index** (symbols,
references, imports, which tests exercise what, co-change from git history, full-text search) and a **task memory**
(calls, reads, edits, checks).

**A flow engine instead of a clock.** The model has no clock and no memory beyond its context. So every script call goes
through a small state machine that appends a footer to the result (simplified):

```
BUDGET: call 13/~24 | 3m05s/7m40s | edit now
NEXT: edit your best candidate now: edit.py target=fastapi/dependencies/models.py start=105 end=118 new=<...>
```

- **NEXT** suggests the next call with its arguments filled in.
- **BUDGET** turns into "edit now" or "submit now" by time and call count.
- **Refusals** stop identical repeats and endless checking (never twice in a row, so it can't get stuck).
- **MEMO** lines restate the task, files and state after a compaction, because the tool results are gone.

This is the pattern I'd reuse anywhere: when the model is small, move policy out of the prompt and into the tools.

An honest footnote: in the end this narrow interface tied a much simpler public stock-tools agent (34 vs 34 of 99
unseen tasks). So my final leaderboard entries used that agent with small budget changes, and the flow-engine agent is
the one the paper studies. The interface guarded Gemma against its own failure modes; it didn't make it smarter.

## 3. Development infrastructure: renting GPUs without burning money

Kaggle gives you one scored run a day, and each takes about 12 hours. You can't develop against that, so I built a
local loop that reproduces the scorer's conditions:

- **Sandboxes** ran on my Mac, one container per task, with per-task Python environments. In a shared stock
  environment only 52 of 129 reference fixes pass their own tests; with per-task environments, 115 do.
- **The model** ran on rented GPUs, mostly on [vast.ai](https://vast.ai): an L40S for the first experiments, RTX 6000
  Ada for early evaluations and data generation, H100s and A100s for real-speed evaluation, H200s for LoRA training.
  In October most evaluation sessions ran on [Nebius](https://nebius.com) H200 spot VMs. Each session script installs the scorer's vLLM build and the model,
  tunnels the server back over SSH, runs the arms and destroys the machine.
- **A pacing proxy** sat between the agent and vLLM and slowed responses down to the scorer's measured speed: 35
  tokens a second decode, 1,400 a second uncached prefill, charging only the tokens the server reports as uncached.
  A rented H100 is much faster than 4 L4s, so without the proxy every result would have been optimistic.
- **A replay server** answers the harness with a recorded run's model responses, so the real tools re-run in real
  sandboxes with no GPU at all. It made debugging the harness nearly free.

![Local development setup: sandboxes, ADK harness and pacing proxy on the laptop; rented GPUs, a strong model API and a replay server behind it](devloop.svg)

**What it cost.** About $260 in total (GPU rentals ran from late September to mid-November): ~$222 on vast.ai, ~$20 on Nebius, ~$18 on DeepSeek's API. Some unit
costs worth knowing:

| Item | Cost |
|---|---|
| One real-speed evaluation of 113 tasks | ~$5–6 alone; ~$3–4 per arm when two arms share an H100 |
| One LoRA run on an H200 (10M tokens, 2.9 h) | ~$16.50 |
| 1,000 agent rollouts at full GPU speed | ~$15 (plus 17–20 h of laptop time for the sandboxes) |

**What I learned about rented GPUs:**
- Budget for failures: about a quarter of my vast.ai rentals (12 of 45) never produced a result (hosts that stopped,
  dead tunnels, a download hang, a thermal throttle). They cost under 3% of the money because I tore them down fast.
- Know your real concurrency: one H100 kept up with 35 tokens a second per stream at about 4 streams; at 8–9 streams
  it fell behind in about half the calls. Past that point, results quietly come from a slower agent than the one you
  think you're testing.
- Script everything: `up`, `run`, `down`, with a hard deadline that deletes the machine no matter what. I learned
  that one the expensive way: a hung SSH setup plus my laptop going to sleep left an idle H100 billing for six hours.
- Keep a ledger linking each rental to the decision it changed. Mine showed that the very first $16 rental found the
  bugs that moved the score most (a vLLM parser deadlock, malformed tool calls, the thinking budget).

## 4. Fine-tuning a 4-bit model with LoRA

I trained four LoRA adapters on Gemma's 4-bit weights and checked first that adapters actually apply on the scorer's
stack: in a free Kaggle notebook with the competition's wheels, a zero adapter left replies unchanged and a trained
one changed them.

Two of them show the lesson clearly:
- An adapter trained on scripted "ideal" trajectories raised the chance of editing once the right code was visible
  from 0.11 to 0.49. In real runs it solved 14 against 16, with twice as many failed edits.
- An adapter trained on a strong model's successful runs did the opposite: it explored long (32.7 shell commands per
  run against 9.0) and rarely edited. It solved 2 against 6.

One learned to edit early, the other to explore long; neither learned the judgement behind them. An adapter trained
on the agent's own passing runs did fix call formatting (malformed calls 6.7% → 1.9%).

So in this setup (small adapters, a few dozen to about 1,200 training sequences, one 4-bit model) LoRA changed
*format and behaviour* but not the *skill* of finding the right fix. That's a finding about these experiments, not a
law: larger datasets, RL or different targets may well do better. What it did teach me is to check whether an adapter
changes outcomes, not just behaviour, before training the next one.

## 5. What we observed

Around 6,000 local episodes, 2,800 of them at real speed. The main findings:

**Harness changes move failures around.** Changing when the agent is pushed to edit, adding a review step or giving
it more time shifted up to 14 of 113 tasks between "wrong patch" and "no patch". Solves stayed within ±1. Both
outcomes score zero, so it looks like progress in the logs and isn't. That became the paper's title.

**The budget binds, not the tasks.** I put a much stronger open model (DeepSeek V4) in the same harness through the
same pacing proxy. At our budget it gained only 4–5 tasks. With 30 minutes and 100 calls it solved 67 of 113, and 75
with stock tools. The tasks aren't impossible; 8 minutes is very little.

![Tasks solved out of 113: Gemma 45 at 8 minutes; DeepSeek V4 Pro 49 and V4.1 Flash 50 at 8 minutes; Flash 67 with 30 minutes and our tools, 75 with stock tools](fig1_strong_model.png)

**What the small model lacks is information.** On 23 tasks the strong model solved and Gemma almost never did (3.4% of
attempts), I let Gemma continue from the strong model's exploration: its tool calls and their results, but none of its
analysis. Gemma then wrote a correct fix 35% of the time, 44% with the reasoning too. The strong model ran 4.4
experiments per attempt before its first edit, against Gemma's 1.7, and designed them to expose the failure.

![Share of attempts that pass on 23 hard tasks: Gemma alone 3.4% at 8 minutes, 17% at 30 minutes; after the strong model's tool calls and results 35%; with its reasoning too 44%](fig2_handoff.png)

**Shown, not told.** Gemma acts on what's put in front of it, not on instructions to go and get it. It followed
"read the top candidate" 70% of the time and "edit now" 0–9%. A ready-made experiment tool, with the call filled in,
was used in 2 of 46 attempts. So the harness can deliver facts, but the experiments that produce the decisive facts
need a judgement the small model doesn't make.

**Why patches were wrong.** I classified 134 wrong patches: 49% missed a name, message or behaviour the hidden tests
expected but the issue never stated. Wrong logic was 19%, wrong location 14%. Size mattered too: no fix longer than
80 lines was ever solved on unseen repos.


## 6. Evaluation is the hard part

The most transferable lessons were about measuring, not building.

**Three pitfalls that cost me time:**
- **Wrong speed.** A community estimate said the scorer ran at 12 tokens a second. At that pace my agents produced
  empty patches 60% of the time, so I spent money training an adapter to edit earlier. At the measured 35, empty
  patches fell to 17–29% and the real problem was fix quality. Measure the real environment first.
- **Wrong inference.** I assumed the chat template defeated vLLM's prefix cache. The server counters showed 90% of
  prompt tokens cached. Read the counters before theorising.
- **A slow host.** One pair of runs spent ten times longer in my scripts on a loaded machine. The replay server
  reproduced identical outcomes at normal speed. I now gate every run on per-call tool time.

**Noise.** The same agent scored 46 of 113 twice locally with 6 tasks flipping each way. On Kaggle, my identical
submissions ranged from 7 to 14 of 58. A single A/B pair resolves only about ±10 tasks; resolving ±5 needs 3–4 repeats
per arm. And a leaderboard that shows each team's *best* run rewards submitting often: for an agent with a true rate of
0.13, the best of 8 submissions averages about 0.19. The final private scores re-sorted the field accordingly.

**Read the benchmark, not just the agent.** About a third of the task statements were a PR title plus "Fixes <link>",
which an offline agent can't open. I had listed those tasks in my notes but treated them as unfixable. Another entry
tested it properly: adding the linked issue text, against a placebo with a different task's issue, raised solves from
1–2 to 8 of 18. A cheap controlled experiment, with a placebo arm and a pre-registered prediction, is what turned an
observation into a finding. The scorer itself could also be gamed, and the top score came from doing that. Both point
the same way: the whole system (scorer, task statements, data) deserves as much study as the model.

## 7. Takeaways for building agents on small models

1. **Design the interface for the model you have.** Plain-text, bounded tool output and a few well-shaped tools beat a
   generic toolbox.
2. **Put policy in the tools.** Budgets, next steps, refusals and memory belong in the harness, not the prompt.
3. **Hand the model facts; don't ask it to go find them.** Small models use what they see.
4. **Evaluate at real conditions,** with a pacing proxy, per-task environments and a replay server.
5. **Measure your noise before you optimise,** and report failure modes, not only pass rates.
6. **Check that fine-tuning changes outcomes, not just behaviour.** In my runs, small LoRA adapters fixed format and
   shifted habits but didn't solve more tasks.
7. **Treat GPUs as cattle:** scripted up/down, a spend ledger tied to decisions, and expect a quarter of rentals to fail.

Was it worth it? For what I set out to do, very much. I came out knowing agent harnesses, vLLM and llama.cpp serving,
LoRA on a 4-bit model, GPU rental with cost control, and above all how noisy agent benchmarks are.

**Code, tools and paper:** [github.com/lspecian/gemma4-moving-failures](https://github.com/lspecian/gemma4-moving-failures):
the agent, the pacing proxy, per-task environments, the replay and handoff server, and per-task outcomes of every run.
