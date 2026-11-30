<div align="center">

<img width="100%" alt="Ivan Wang, Software Engineer" src="https://capsule-render.vercel.app/api?type=waving&color=0:1C1B18,50:1E4B7A,100:A6431E&height=200&section=header&text=Ivan%20Wang&fontSize=60&fontColor=F5F2EC&animation=fadeIn&fontAlignY=36&desc=Software%20Engineer&descSize=18&descAlignY=57">

**Systems and backend engineer** · AWS SDE intern (Summer 2026) · UMD CS B.S./M.S. (May 2027)

Open to **Summer 2027 internships and new-grad roles** · relocating anywhere in the US

<p>
  <a href="https://iwang-1.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-A6431E?style=for-the-badge&logo=githubpages&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/ivanwang1"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:ivanwang8989@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-1E4B7A?style=for-the-badge&logo=maildotru&logoColor=white"></a>
</p>

</div>

## ⚡ Highlights

- **AWS, EC2 Networking:** built an agent that migrated **seven production canaries** from Scala to Java, cutting each from about a week of work to about a day.
- **Merged open source:** fixes in [**Microsoft Edit**](https://github.com/microsoft/edit/pull/1009) (a crash) and [**Uber h3-go**](https://github.com/uber/h3-go/pull/183) (a precision bug).
- **Built from scratch:** a [Raft key-value store](https://github.com/iwang-1/parallax-kv), an [LSM storage engine](https://github.com/iwang-1/accretion-db) and a [vector search engine](https://github.com/iwang-1/lodestone), each with reproducible benchmarks.

## 🚀 Featured projects

For each of these, I wrote the test harness before the thing it was meant to judge. Every number comes from a benchmark committed in the project's repo, including the unflattering ones.

### 🧭 [parallax-kv](https://github.com/iwang-1/parallax-kv): linearizable key-value store

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Raft](https://img.shields.io/badge/Raft-1E4B7A?style=flat-square)
![gRPC](https://img.shields.io/badge/gRPC-64625E?style=flat-square&logo=grpc&logoColor=white)

- **2.9M client operations** replayed under partitions, crashes and message loss: **zero safety violations** found.
- Batching writes raised durable throughput from **102 to 1,408 writes/s** at 64 clients (p99 764 ms → 60 ms).

<details>
<summary>How it works</summary>

Raft from scratch: PreVote, ReadIndex linearizable reads, persist-before-send ordering, snapshots, a durable WAL and a gRPC runtime. A deterministic harness injects partitions, crashes, message loss, delays and snapshot churn, and a linearizability checker (Porcupine) returned zero `Illegal` verdicts. The first bug the harness caught was in my own election-safety check, not in the consensus code.

Batching queued writes into one proposal cut fsyncs from 2.23 to 0.46 per write. Log compaction keeps each node at about 1.3 MB on disk instead of 11.5 MB, and a follower that falls behind catches up through `InstallSnapshot`.

</details>

### 💾 [accretion-db](https://github.com/iwang-1/accretion-db): crash-safe LSM storage engine

![Rust](https://img.shields.io/badge/Rust-CE422B?style=flat-square&logo=rust&logoColor=white)
![LSM tree](https://img.shields.io/badge/LSM_tree-1E4B7A?style=flat-square)
![proptest](https://img.shields.io/badge/proptest-64625E?style=flat-square)

- **Zero acknowledged-write loss** across **330 simulated crash points** (2,640 executions) and 160 property-based schedules.
- Group commit delivered a **~29x** gain in durable writes at 64 writers (write-ahead-log-bound benchmark).

<details>
<summary>How it works</summary>

A CRC-framed write-ahead log with group commit, memtables, block SSTables with bloom filters, and size-tiered compaction. `unsafe` is forbidden at the crate root, so the engine has no unsafe blocks. Atomic multi-key `WriteBatch`es stayed all-or-nothing across another 1,456 crash executions, index-seeking range scans run 81x faster, and optional background compaction cuts the worst single-writer stall from 760 ms to 208 ms.

Building it surfaced three bugs, each fixed with a regression test: one in crash recovery, a GC race, and one in the crash simulator itself. I benchmarked it against sled, which wins every matched comparison on this host.

</details>

### 🧲 [lodestone](https://github.com/iwang-1/lodestone): vector search engine

![Rust](https://img.shields.io/badge/Rust-CE422B?style=flat-square&logo=rust&logoColor=white)
![HNSW](https://img.shields.io/badge/HNSW-1E4B7A?style=flat-square)
![IVF-PQ](https://img.shields.io/badge/IVF--PQ-64625E?style=flat-square)
![SIMD](https://img.shields.io/badge/AVX--512_%2B_NEON-A6431E?style=flat-square)

- **0.976 recall@10 at ~31,800 queries/s** on one core (50,000 vectors, 128 dimensions).
- Hand-written NEON kernels run **6–12x faster** per distance call than scalar code.

<details>
<summary>How it works</summary>

An HNSW proximity graph and an IVF-PQ compressed index over AVX-512 and ARM NEON distance kernels with runtime feature dispatch, built for embeddings and RAG retrieval.

HNSW ran about 33x faster than exact brute-force search at 0.976 recall, and 9–33x across the 90%+ recall band. The catch: the brute-force baseline runs in parallel on all 48 vCPUs while the search runs on one, so the comparison isn't core-for-core. NEON cut HNSW index build time from 30.3 s to 8.9 s at identical recall, and both index types reload from checksummed files in under 100 ms.

</details>

## 🌍 Open source

| Project | Contribution | Status |
|---|---|---|
| **Microsoft Edit** | Fixed a panic that closed the editor and lost unsaved work on certain terminal input | ✅ [Merged](https://github.com/microsoft/edit/pull/1009) |
| **Uber h3-go** | Fixed precision loss in cell areas near the north pole (up to 3.8% error in tested cells) | ✅ [Merged](https://github.com/uber/h3-go/pull/183) |
| **UMD Observatory archive** | Four pull requests (Python, Flask, SQLite; 50,000+ records) | ✅ [Merged](https://github.com/warnerem/CCD-data-archive/pulls?q=is%3Apr+author%3Aiwang-1+is%3Amerged) |
| **Microsoft mimalloc** | Reported undefined behavior in `free(NULL)` on ARM; the maintainer fixed it, [crediting my PR](https://github.com/microsoft/mimalloc/commit/9743b2588) | ✅ [Fixed upstream](https://github.com/microsoft/mimalloc/pull/1491) |
| **Meta RocksDB** | Flush crash caused by `SetOptions()` skipping validation | 🟡 [Open](https://github.com/meta/rocksdb/pull/15675) |
| **Google Abseil** | Constructor overload bug | 🟡 [Open](https://github.com/abseil/abseil-cpp/pull/2501) |
| **Apple SwiftNIO** | Thread race behind a flaky test | 🟡 [Open](https://github.com/apple/swift-nio/pull/3791) |
| **lambeq** (Quantinuum) | Configurable model download URL | 🟡 [Open](https://github.com/Quantinuum/lambeq/pull/259) |

## 🔧 More projects

| Project | What it does | Result |
|---|---|---|
| [**relaybench**](https://github.com/iwang-1/relaybench) · Python | Injects faults into tool-using AI agents and replays their decisions | Blind retry double-books in **12/12** seeds; reconcile-first passes **12/12** |
| [**spillway-join**](https://github.com/iwang-1/spillway-join) · Rust | Joins data larger than its memory budget, with skew recovery | Matches SQLite row for row; adaptive fanout made it **2.6x faster** |
| [**batchwindow**](https://github.com/iwang-1/batchwindow) · Python | Simulates deadline-aware inference batching against an exact optimum on small traces | Late requests **12 → 4** of 12 vs FIFO, with **30% less** device time |
| [**leasepost**](https://github.com/iwang-1/leasepost) · Python | Durable job queue where a paused worker can't publish a stale result | **256** job histories validated across **8** workers, including killed processes |
| [**minuteledger**](https://github.com/iwang-1/minuteledger) · Python | Time-window totals that absorb late corrections and deletions | **40** double-crash trials recover to output identical to a clean run |
| [**testtrail**](https://github.com/iwang-1/testtrail) · Python | Picks the tests a Git change could affect and explains why | Selected **5 of 5** failing tests on injected faults in a real project |
| [**Quantum NLP**](https://github.com/iwang-1/FIRE-QML-WINNERS-QNLP) · Python | Four-person research project (UMD FIRE) using DisCoPy, Qiskit, pytket and JAX | My part: dataset preparation, experiment integration and documentation |

More ML, NLP and statistics work is on [my portfolio](https://iwang-1.github.io/projects/).

## 🧰 Skills

| | |
|---|---|
| **Languages** | Python · Java · Go · Rust · TypeScript/JavaScript · Scala · SQL · Bash |
| **Systems, backend & testing** | Raft · gRPC/Protobuf · LSM trees · PostgreSQL/SQLite · Flask/FastAPI · Node.js · JUnit 5 · Playwright |
| **ML, NLP & research** | PyTorch · Hugging Face · scikit-learn · LangChain · JAX · Qiskit · DisCoPy · pytket |
| **Cloud & CI** | AWS (EC2/VPC, SDK, CDK, CloudWatch) · Docker · Linux · GitHub Actions · Jenkins |

## 👋 Beyond code

I'm into **mechanical keyboards**, where you can customize every part and picking the right one is the fun of it. I also **boulder**, where a problem can usually be solved many ways and I like finding the one that costs the least. And I keep up with where tech is heading, from new hardware to how governments handle AI. At UMD I'm on the Departmental Honors research track.

<img width="100%" height="4" alt="" src="https://capsule-render.vercel.app/api?type=rect&color=0:1C1B18,50:1E4B7A,100:A6431E&height=4">

<div align="center">

📬 **Email is the fastest way to reach me:** [ivanwang8989@gmail.com](mailto:ivanwang8989@gmail.com) · Resume on request

</div>
