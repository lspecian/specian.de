+++
title = "How I build software with agents: one prompt, a roadmap, and a lot of CI"
description = "My current workflow with Claude Code and GSD, with numbers from two projects: a roadmap, hundreds of plans written and checked by agents, parallel executors, and testing as the real bottleneck."
date = 2026-12-14
draft = false

[taxonomies]
tags = ["ai", "agents", "software-engineering", "testing", "claude-code"]

[extra]
toc = true
+++
Most people I talk to use AI for coding the same way: a chat, a prompt, a diff, another prompt. I did that too. These days I work differently, and I've built two products this way, [Ostro](https://github.com/lspecian/ostro), a durable workflow engine, and [AnvilID](https://github.com/specianic/anvil-id), an identity server. I went through the git history, the plan files, the CI logs and my own session logs to see what the workflow actually looks like in numbers.

My old self remembers this setup. In 2007 I was a specification analyst at a large bank: I wrote UML specs for COBOL-to-Java screens, a software factory built them, and up to fourteen developers' changes came back to me to review, test and deploy. What I do now has the same shape. The developers are agents.

## The prompt

Day to day, most of my input is one sentence to Claude Code:

> Use GSD and loop until the entire roadmap is implemented and tested. Ask me questions if you need decisions.

[GSD](https://github.com/gsd-build/get-shit-done) is an open-source set of commands and agent roles for Claude Code. Everything else in this post is what happens after that sentence.

Each project ran in a single Claude Code session. That session never wrote much code itself. It kept spinning up subagents and running them in parallel: 476 for Ostro and 301 for AnvilID, most of them executors working through one plan each, plus planners, plan checkers, verifiers and debuggers. When a plan left something broken, I didn't step in. The session wrote a follow-up plan and sent another agent to fix it. SiltDB, built in one session without a roadmap, used six subagents. With nothing planned there was little to split up, so the work stayed mostly serial.

There's no special setup behind this. AnvilID started with two messages: "Use gsd and initialize a project", then "Parallelise work if possible". After that, most of the conversation went the other way: the session asked me questions as multiple-choice options, 67 times on Ostro and 12 on AnvilID, and I answered in a few words ("Decision 1 do A, decision 2 do A"). My typed messages average about eight words. The one I sent most often on Ostro was "How is it going?"

## The pieces

**1. A roadmap.** Before the loop starts, I write the design documents together with an AI. For Ostro that was five files: background research, a product requirements document, the architecture, what to reuse from an older project of mine, and a roadmap in five big phases. This is the part I spend the most thought on.

Then GSD takes over. It sends four research agents out in parallel, one each on the technology stack, features, architecture and common pitfalls, merges what they find, and turns it all into numbered requirements and a finer roadmap of its own. Ostro's five phases became 15 GSD phases covering 138 requirements. AnvilID got 10 phases and 93 requirements.

**2. Plans.** I don't write the plans; GSD runs the same steps for every phase. First a research agent reads the roadmap, the requirements and the code that already exists, and writes a note for that phase: what earlier phases already provide, patterns to follow, things not to build by hand, pitfalls, decisions still open, and a proposed split into plans. Ostro's phase 5 note is about 12,600 words. Next to it goes a validation file that says how each requirement will be tested.

Then a planner agent writes the plans and a plan-checker agent reviews them against the phase goal. If the checker finds problems, the plans go back to the planner, for up to three rounds. Ostro needed about one planner run and one checker run per phase.

AnvilID had one more step before planning: GSD asked me questions about each phase and wrote my answers into a context file that the planner had to follow. Ostro's phases skipped it, since the design documents already covered most of those answers.

Each plan is a markdown file with a header like this (trimmed, from Ostro's phase 5):

```yaml
phase: 05-workflow-semantics-core-hardening
plan: 03
wave: 2
depends_on: ["05-01"]
files_modified:
  - crates/ostro-engine/src/replay/wait.rs
  - crates/ostro-engine/tests/patching.rs
  # ...15 more
requirements: [WF-03, WF-04, WF-08]
must_haves:
  truths:
    - "WaitTimedOut on a wait-signal or await-token op is delivered to the guest as Err(Timeout)"
    - "completion lookup is O(log n) through an op -> completion-seq index"
```

Three things in there do most of the work. `files_modified` says which files this plan owns, so two agents don't edit the same file. `wave` and `depends_on` say what can run in parallel. `must_haves` are the acceptance criteria the verifier checks later.

**3. Executors.** Plans in the same wave run at the same time, one executor agent per plan, each in its own git worktree. An executor implements the plan, writes the tests, runs them, commits, and writes a summary of what it did and where it deviated.

**4. A verifier.** When a phase is done, a verifier agent checks the code against the phase's criteria. Anything missing becomes a new "gap-closure" plan, and the loop runs again.

**5. Me.** I answer the decisions the agents can't make, test what only a human can test (a real cloud account, a real identity provider), and look at the summaries. According to my session logs that's about 30 to 50 minutes a day.

None of this depends on the chat remembering things. Over three weeks Ostro's session ran out of context and compacted itself 13 times, AnvilID's 4 times, and the work just carried on, because the state lives in the roadmap, plans and summaries on disk, not in the conversation.

## The results

| | Ostro (workflow engine) | AnvilID (identity server) |
|---|---|---|
| Days of heavy work | ~10 | ~7 |
| Commits | 1,472 | 1,042 |
| Plans | 284 in 15 phases | 242 in 10 phases |
| Test files | 606 | 298 |
| My hands-on time | ~12 h over 3 weeks | ~4 h |
| State | release candidate | release candidate, live, passing the OpenID conformance tests |

Both repos are large, and lines of code say little about quality, so here are the numbers I trust more. Only 2.6% (Ostro) and 6% (AnvilID) of all code written was later deleted. Neither has a revert. Fix commits are 11% and 6% of all commits. AnvilID passes the OpenID conformance suite in 114 of 122 CI runs.

The rough ratio: one hour of my time per 25 to 30 hours of agent work.

For contrast, the same month I built [SiltDB](https://github.com/lspecian/siltdb), an analytics database on DataFusion, as a plain experiment with no roadmap and no GSD. Four days, 40 commits, a working prototype. For an experiment that was the right call. Last year I had tried to build a product that way, the first AnvilID, and after two and a half months it still didn't work properly.

## Where it breaks

The first problem is that agents don't push back. Almost every plan deviated from what was written. The executors logged about two fixes per plan on their own: something blocking them, a bug, a piece the plan forgot. Only about 1% of those fixes came back to me as a question. The rest got a reasonable guess. Sometimes the guess was wrong, and the verifier is what catches it: in AnvilID it created 19 gap-closure plans, 8% of all plans.

The second is testing, which became the bottleneck. Ostro's full CI run (lints, the whole test suite, crash and fault-injection campaigns, fuzzing, a Jepsen smoke test, SDKs in three languages, the release build) takes about three hours on one machine, or about 35 minutes split across ten pods. Each executor gets a CI "lane" on my homelab cluster with its own checkout and warm build cache. Only two lanes run at once, so five agents queue for two slots.

The CI logs from three weeks (939 runs) add up to about 338 hours of machine time, close to the 343 hours the agents spent executing plans: the machines spent as long checking code as the agents spent writing it. A targeted run, one test or one crate, takes a median of 3 to 6 minutes; a larger group run takes 25, sometimes 75. A typical plan takes an hour, but the slowest tenth take five hours or more, mostly waiting for a slot or re-running a flaky test. In the agents' own summaries, 115 of 293 plans mention fighting over build locks or caches, and 23 mention a full disk.

The worst day: four full runs at once on a node with a single spinning disk. Runs went from 35 minutes to three or four hours, pods stopped responding, and I took the agents off the cluster for a week.

The last limit wasn't technical at all. Halfway through Ostro I wrote to the session that we were spending a lot of tokens and I was close to my subscription's weekly limit. With this many agents in parallel, usage caps arrive before anything else does.

## Fixing the queue

Each plan now runs only its targeted tests, and the full CI runs once per wave. Every lane keeps a warm build cache on NVMe, and a guard refuses a job when the disk passes 75%. I also went from five parallel agents to two or three, because more agents only made the queue longer.

The thing I'd invest in next is test environments. Worktrees made parallel development free; a parallel test environment is still expensive, and that's what decides how fast this goes.

## Is this "graph engineering"?

There's a new term going around for agent systems built as graphs: steps as nodes, conditions on the edges, parallel branches, a gate that sends failures back ([one overview](https://flowtivity.ai/blog/graph-engineering-2026-guide-openclaw-codex/)). My setup is partly that. The plans form a dependency graph, waves run in parallel, and the verifier is a gate that routes gaps back into new plans. But the graph is written down in markdown before anything runs, and one loop walks it. Nobody wires agents together at runtime. I'd call it spec-driven development with a parallel scheduler.

## Knowing what done looks like

Writing specs was never a new skill. Large organisations have always needed it: someone has to describe what fourteen people should build before they start. But many developers have spent their careers in smaller teams, where the person who wrote the code was also the person who decided what it should do, and nobody had to write that down.

Delegating to agents changes that for everyone. The way you delegate is by knowing what you want to see when the agents are done. Clear acceptance criteria give you software you can use. Cloudy requirements give you a lot of code that does something, quickly, and isn't worth much. More and more of my time goes into planning: deciding what done means, ordering the phases, and then optimising the setup that turns plans into working software.
