+++
title = "Luis Specian"

[extra]
projects = [
  { name = "Ostro", lang = "Rust", url = "https://github.com/lspecian/ostro", desc = "A durable-execution engine in one binary: workflows in Rust, Python or TypeScript compile to Wasm and survive crashes, with no database or queue to run." },
  { name = "AnvilID", lang = "Rust", url = "https://github.com/specianic/anvil-id", desc = "An open-source identity platform that's easy to self-host: one binary with an OpenID Connect provider, sign-in pages, a management API and an admin console." },
  { name = "SiltDB", lang = "Rust", url = "https://github.com/lspecian/siltdb", desc = "A single-node OLAP SQL engine over Parquet on local disk or S3, built on DataFusion and speaking the PostgreSQL wire protocol." },
  { name = "VexFS", lang = "Rust", url = "https://github.com/lspecian/vexfs", desc = "A Linux filesystem with built-in vector search, aimed at AI agent and RAG workloads." },
  { name = "Chronik Stream", lang = "Rust", url = "https://github.com/lspecian/chronik-stream", desc = "A Kafka-compatible event platform that serves SQL, full-text and vector queries straight from the log." },
  { name = "Moving Failures Around", lang = "Python", url = "https://github.com/lspecian/gemma4-moving-failures", desc = "Code and data for a paper on a small Gemma 4 coding agent: it acts on information it is shown, not on instructions to go find it." },
  { name = "CrabInfer", lang = "Rust", url = "https://github.com/lspecian/crabinfer", desc = "On-device LLM inference for iOS that keeps an eye on memory. Built on Candle and UniFFI." },
  { name = "MAAS MCP Server", lang = "Go", url = "https://github.com/lspecian/maas-mcp-server", desc = "Lets AI assistants list, allocate and deploy physical servers through MAAS." },
  { name = "linux-hardware", lang = "Shell", url = "https://github.com/lspecian/linux-hardware", desc = "A hands-on lab for the Linux diagnostic toolchain, from PCIe and IRQs to the network stack." },
]
+++

I'm a Staff Site Reliability Engineer based in Berlin, and I've been building software for more than 25 years. I started at e-Builders, a small company I ran with my dad, where I built an e-commerce site in ASP. Then I spent a few years at a CRM and advertising agency, building web systems and running their IT infrastructure. At NEC I wrote a Linux kernel driver for a PCI I/O board that emulated the Pertec tape protocol, so the old tape drives on digital telephone exchanges still running across Brazil could be replaced. Later I customized VoIP switching equipment in C++.

After that came J2EE systems wired into bank mainframes, several startups that I co-founded or ran tech for, and the last several years doing SRE in fintech and e-commerce: OLX, Trade Republic, Billie, and now Shopware.

This is where I write about what I learn along the way: reliability engineering, systems and software architecture, the production-grade homelab I run at home (Dell R630s with Tesla P4s, MAAS, MicroK8s, PowerDNS), and the infrastructure behind AI systems.
