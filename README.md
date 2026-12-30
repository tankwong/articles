# Data & AI Articles

A curated collection of articles on data and artificial intelligence, chosen for practical, production-relevant insight.

## Data

| Article | Source | Author | Date | Key topics |
| --- | --- | --- | --- | --- |
| [Storage Is Dead. Long Live Data.](https://muratkarslioglu.com/blog/storage-is-dead-long-live-data/) | Murat Karslioglu Blog | Murat Karslioglu | 1 Mar 2026 | Evolution of storage eras (NAS, SAN, S3), Iceberg on object storage, vector embeddings as a storage primitive, data-aware storage |
| [Pull the Plug on POSIX](https://muratkarslioglu.com/blog/posix-pull-the-plug/) | Murat Karslioglu Blog | Murat Karslioglu | 7 Mar 2026 | POSIX limits at scale (metadata, locking, consistency), POSIX-over-object gateways, native object storage without a metadata server |
| [A Field Guide to Storage Protocols in the AI Era](https://muratkarslioglu.com/blog/storage-protocols-ai-era/) | Murat Karslioglu Blog | Murat Karslioglu | 8 Mar 2026 | Local storage (HDD, SATA, NVMe), NFS and SAN block protocols, NVMe-oF transports, object storage and lakehouses, protocol choice per AI workload |
| [Why Object Storage Won, And Why the S3 API Is Holding It Back](https://muratkarslioglu.com/blog/s3-api-holding-storage-back/) | Murat Karslioglu Blog | Murat Karslioglu | 15 Mar 2026 | S3 API limitations (no append or partial update, costly LIST, no transactions), ML checkpoint and data-loading workarounds, S3 compatibility lock-in, alternatives |
| [The Hash That Holds Your Data Together](https://muratkarslioglu.com/blog/hashing-algorithms-the-next-five-years/) | Murat Karslioglu Blog | Murat Karslioglu | 18 Mar 2026 | Cryptographic vs. non-cryptographic hashes, BLAKE3 vs. SHA-256 and FIPS, CRC32C and MD5 limits, bitrot detection |
| [Why SIMD Should Be Mandatory for Erasure Coding](https://muratkarslioglu.com/blog/simd-mandatory-erasure-coding/) | Murat Karslioglu Blog | Murat Karslioglu | 23 Mar 2026 | Reed-Solomon over GF(2^8), SIMD table-lookup multiply (PSHUFB, NEON), scalar vs. AVX2 throughput, Cauchy vs. Vandermonde matrices |
| [The Rebuild Time Crisis: Why 100TB Drives Will Break Your Storage System](https://muratkarslioglu.com/blog/rebuild-time-crisis/) | Murat Karslioglu Blog | Murat Karslioglu | 26 Mar 2026 | Drive capacity vs. rebuild throughput, MTTDL and double-failure risk, UREs during rebuild, wide erasure coding with declustered placement, repair-efficient codes |
| [The Form Factor Nobody Is Talking About](https://muratkarslioglu.com/blog/edsff-e2-next-gen-drives/) | Murat Karslioglu Blog | Murat Karslioglu | 28 Mar 2026 | EDSFF form factors (E1, E3, E2), petabyte-class E2 drives, chassis power and thermal limits, QLC endurance, failure-domain implications |
| [io_uring, SPDK, and the Kernel Bypass Wars](https://muratkarslioglu.com/blog/io-uring-spdk-kernel-bypass/) | Murat Karslioglu Blog | Murat Karslioglu | 4 Apr 2026 | SPDK kernel bypass costs, io_uring rings and SQPOLL, io_uring NVMe passthrough vs. SPDK, io_uring security and seccomp |
| [NVMe-oF: The Promise, The Pain, and What Actually Works in 2026](https://muratkarslioglu.com/blog/nvme-of-promise-and-pain/) | Murat Karslioglu Blog | Murat Karslioglu | 7 Apr 2026 | NVMe-oF transports (RoCEv2, NVMe/TCP, FC-NVMe), lossless fabric pain, discovery and ANA multipath, NVMe-oF security, NVMe/TCP vs. RDMA latency |
| [Agentic analytics starts with query-ready data: the write-side cost of Snowflake vs. ClickHouse](https://clickhouse.com/blog/write-side-cost-performance-snowflake-clickhouse) | ClickHouse Blog | Tom Schreiber, Lionel Palacin | 6 May 2026 | Query-ready data layout, continuous ingest cost, Snowflake clustering vs. ClickHouse write-path ordering |
| [The end-to-end cost-performance of real-time analytics: Snowflake vs. ClickHouse Cloud](https://clickhouse.com/blog/real-time-analytics-cost-performance-snowflake-vs-clickhouse) | ClickHouse Blog | Tom Schreiber, Mark Needham, Lionel Palacin | 23 Jun 2026 | Full-path real-time benchmark, continuous ingest with materialized views, data freshness, dashboard query latency |
| [From monolith to Lakebase to LTAP: rethinking the database from storage up](https://www.databricks.com/blog/lakebase-ltap-rethinking-database-storage) | Databricks Blog | Reynold Xin | 30 Jun 2026 | Database storage architecture, Lakebase, LTAP, open table formats |
| [Dispelling LTAP myths](https://www.databricks.com/blog/dispelling-ltap-myths) | Databricks Blog | Sergey Melnik | 12 Nov 2026 | LTAP, replication vs. CDC, consistency, open table formats |
| [A practical guide to ClickHouse](https://flaviocopes.com/clickhouse/) | Flavio Copes Blog | Flavio Copes | 14 Dec 2026 | Columnar storage for analytical (OLAP) queries, MergeTree sorting key and sparse primary index, ClickHouse vs. Postgres covering index, materialized views for dashboards, batched and async inserts with retry deduplication, updates, deletes and TTL retention |

## AI

| Article | Source | Author | Date | Key topics |
| --- | --- | --- | --- | --- |
| [CXL 3.0 and the Death of the Memory Hierarchy](https://muratkarslioglu.com/blog/cxl-death-of-memory-hierarchy/) | Murat Karslioglu Blog | Murat Karslioglu | 10 Apr 2026 | CXL 1.1 to 3.0 evolution, CXL latency vs. DRAM, RDMA and NVMe, memory pooling and stranded DRAM, Linux CXL and NUMA software gaps |
| [The GPU Is the New Storage Controller](https://muratkarslioglu.com/blog/gpu-is-the-new-storage-controller/) | Murat Karslioglu Blog | Murat Karslioglu | 22 Apr 2026 | GPU-initiated NVMe I/O (BaM, P2P DMA), KV cache tiering for LLM inference, PCIe topology for GPU-NVMe P2P, DPU-based workarounds |
| [Why AI agents don't always need long contexts](ai/why-ai-agents-dont-always-need-long-contexts.md) | AlphaSignal | Ben Dickson | 16 Nov 2026 | Context compaction, agent memory, retrieval, inference cost |
| [RAG gets a 70-year upgrade with Meta's e-means algorithm](ai/rag-gets-a-70-year-upgrade-with-meta-e-means-algorithm.md) | AlphaSignal | Ben Dickson | 22 Nov 2026 | k-means clustering for vector indexes, EMA centroid updates, zero-tuning scaling laws, dead-cluster splitting, fused GPU kernels, Faiss IVF |
| [Three new efficiency playbooks for AI agents running on local LLMs](ai/3-new-efficiency-playbooks-for-ai-agents-running-on-local-llms.md) | AlphaSignal | Ben Dickson | 6 Dec 2026 | Sub-4-bit quantization and agent error compounding, agent-calibrated PTQ (NariQ), ternary weights with MTP speculative decoding (Bonsai 2.5), latent MoE with SSD/RAM/VRAM tiering (Edge0), choosing models by hardware memory |
| [How Qwen4-35B brings cloud-grade intelligence to your device](ai/how-qwen4-35b-brings-cloud-grade-intelligence-to-your-device.md) | AlphaSignal | Ben Dickson | 14 Dec 2026 | Local agentic coding and long-context workflows, per-layer n-gram embeddings offloaded to RAM/SSD, 3:1 hybrid linear/sparse attention, sparse MoE with multiple residual streams, MTP speculative decoding, reasoning-effort settings |
| [How looped transformers are reshaping local AI](ai/how-looped-transformers-are-reshaping-local-ai.md) | AlphaSignal | Ben Dickson | 20 Dec 2026 | Looped transformers trading compute for memory, shared recurrent layer blocks (Inkling 2 Mini, Dory 1.0 4B), inference-time loop counts, retrofitting dense models with on-policy self-distillation, KV cache growth and runtime support |
| [Why 2027 can be the breakout year for local AI](ai/why-2027-can-be-the-breakout-year-for-local-ai.md) | AlphaSignal | Ben Dickson | 27 Dec 2026 | Open models under 40B trailing frontier models by ~11 months, looped transformers, offloadable n-gram knowledge stores, distillation from frontier models, automated fine-tuning and unmetered local agents, three-tier local/flash/frontier AI stack |

## Disclaimer

All articles remain the work and property of their original authors and publishers. They are collected here for personal reference and learning.
