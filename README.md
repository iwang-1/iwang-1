<div align="center">

<a href="https://iwang-1.github.io/"><img src="assets/hero.svg" alt="Ivan Wang. Computer Science Honors, University of Maryland. Trying out different CS projects on GitHub. Software Development Engineer Intern at AWS." width="100%"></a>

<p>
  <img alt="AWS SDE Intern, Summer 2026" src="https://img.shields.io/badge/AWS-SDE_Intern_·_Summer_2026-6B5BD6?labelColor=1B2750&style=for-the-badge&logo=amazonwebservices&logoColor=white">
  <img alt="UMD Computer Science Honors" src="https://img.shields.io/badge/UMD-Computer_Science_Honors-3D6FE0?labelColor=1B2750&style=for-the-badge">
</p>
<p>
  <a href="https://iwang-1.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-iwang--1.github.io-3D6FE0?labelColor=1B2750&style=for-the-badge&logo=githubpages&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/ivanwang1"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-ivanwang1-6B5BD6?labelColor=1B2750&style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:ivanwang8989@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-ivanwang8989@gmail.com-17859A?labelColor=1B2750&style=for-the-badge&logo=maildotru&logoColor=white"></a>
</p>

</div>

## 👋 About

Hi, I'm Ivan. I'm studying computer science at the University of Maryland, with minors in Data Science and Philosophy, and I'm in the department's honors program, which is built around research with a faculty mentor. I graduate in May 2027, and this past summer I interned at AWS as a software development engineer on the EC2 Networking team. I use my GitHub to try out different CS projects and learn how things work.

Outside of work I like mechanical keyboards, rock climbing, and keeping up with where the tech industry is heading.

## 🚀 What I built

<table>
<tr>
<td width="50%" valign="top">

### 🧭 [parallax-kv](https://github.com/iwang-1/parallax-kv)
**A database spread across several machines**

It stays correct even when some of the machines crash or lose their connection.

> I tested it with **2.9 million simulated operations** while machines crashed, messages got lost and the network split in two: no data errors. Grouping writes together took it from **102 to 1,408 writes per second**.

![Go](https://img.shields.io/badge/Go-3D6FE0?style=flat-square)
![Raft](https://img.shields.io/badge/Raft-6B5BD6?style=flat-square)
![Fault injection](https://img.shields.io/badge/Fault_injection-6B5BD6?style=flat-square)
![Distributed systems](https://img.shields.io/badge/Distributed_systems-17859A?style=flat-square)

</td>
<td width="50%" valign="top">

### 💾 [accretion-db](https://github.com/iwang-1/accretion-db)
**A database that survives power cuts**

Anything it has confirmed as saved is still there after the power goes out mid-write.

> I simulated power loss at **330 different moments** (2,640 runs) and no confirmed data was lost. I also compared it with a popular database, `sled`, which wins every matched comparison on my machine. I published that too.

![Rust](https://img.shields.io/badge/Rust-3D6FE0?style=flat-square)
![LSM tree](https://img.shields.io/badge/LSM_tree-6B5BD6?style=flat-square)
![Crash testing](https://img.shields.io/badge/Crash_testing-6B5BD6?style=flat-square)
![Storage](https://img.shields.io/badge/Storage-17859A?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧲 [lodestone](https://github.com/iwang-1/lodestone)
**A search engine for finding similar things**

Given an item, it finds the closest matches among tens of thousands, fast, and checks its own accuracy against a slow exact search.

> On 50,000 items it found the right answers **97.6% of the time at about 31,800 searches per second** on one CPU core, roughly **33x** faster than checking everything. (The exact check used 48 cores and the fast search used 1, so it isn't a core-for-core comparison.)

![Rust](https://img.shields.io/badge/Rust-3D6FE0?style=flat-square)
![SIMD](https://img.shields.io/badge/SIMD-6B5BD6?style=flat-square)
![HNSW](https://img.shields.io/badge/HNSW-6B5BD6?style=flat-square)
![Vector search](https://img.shields.io/badge/Vector_search-17859A?style=flat-square)

</td>
<td width="50%" valign="top">

### 🔌 [nki-tiny-llama](https://github.com/iwang-1/nki-tiny-llama)
**A small language model for AWS's Trainium chip**

I rewrote a small language model in the programming language for Trainium, AWS's AI chip, and ran it in AWS's chip simulator.

> It produced the **same output as the original in 24 of 24 test cases**. Adding a memory cache cut the arithmetic about **20x** (counted, not timed on a real chip).

![Python](https://img.shields.io/badge/Python-3D6FE0?style=flat-square)
![NKI](https://img.shields.io/badge/NKI-6B5BD6?style=flat-square)
![Simulator](https://img.shields.io/badge/Simulator-6B5BD6?style=flat-square)
![AWS Trainium](https://img.shields.io/badge/AWS_Trainium-17859A?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧪 [relaybench](https://github.com/iwang-1/relaybench)
**A lab for testing AI agents that take actions**

It shows what happens when something goes wrong halfway through, like a booking confirmation getting lost.

> An agent that just retried **double-booked in 12 of 12** runs. One that checked first got it right **12 of 12**, and all 72 runs replay exactly.

![Python](https://img.shields.io/badge/Python-3D6FE0?style=flat-square)
![Deterministic replay](https://img.shields.io/badge/Deterministic_replay-6B5BD6?style=flat-square)
![AI agents](https://img.shields.io/badge/AI_agents-17859A?style=flat-square)

</td>
<td width="50%" valign="top">

### 🧵 [testtrail](https://github.com/iwang-1/testtrail)
**Picks which tests to re-run after a change**

It follows what each file depends on, so after a code change you only re-run the tests that could be affected.

> On faults I injected into a real project, it picked **5 of the 5** tests that really failed.

![Python](https://img.shields.io/badge/Python-3D6FE0?style=flat-square)
![AST](https://img.shields.io/badge/AST-6B5BD6?style=flat-square)
![Test selection](https://img.shields.io/badge/Test_selection-17859A?style=flat-square)

</td>
</tr>
</table>

## 🎮 More projects

| Project | What it is | Result |
|---|---|---|
| [**local-jeopardy**](https://github.com/iwang-1/local-jeopardy) · TypeScript | A trivia game for friends: write your own clues, put the board on a big screen, and buzz in from your phone. | Same-Wi-Fi play with QR room invites |
| [**buzzer-ios**](https://github.com/iwang-1/buzzer-ios) · Swift | The iPhone buzzer app for local-jeopardy. | Race-tested against the real server |
| [**professor-ratings**](https://github.com/iwang-1/professor-ratings) · Python | Predicts a professor's star rating from what students wrote. | Best test R² of about 0.79 |
| [**weather-attendance**](https://github.com/iwang-1/weather-attendance) · Python | Does weather change attendance? | A rain effect (p=0.025) vanishes (p=0.07) once trace-rain days stop counting as rain |
| [**spillway-join**](https://github.com/iwang-1/spillway-join) · Rust | Joins two huge tables while using a fixed amount of memory. | Matches SQLite row for row; 2.6x faster with adaptive fanout |
| [**batchwindow**](https://github.com/iwang-1/batchwindow) · Python | Groups AI requests into batches so fewer miss their deadlines. | Late requests 12 → 4 of 12 vs first-come-first-served, on small traces |
| [**leasepost**](https://github.com/iwang-1/leasepost) · Python | A job queue where a paused worker can never submit a stale result. | 256 job histories validated across 8 workers, including killed processes |
| [**minuteledger**](https://github.com/iwang-1/minuteledger) · Python | Running totals by time window that absorb late corrections. | 40 double-crash trials recover to output identical to a clean run |

## 🌍 Open source and research

| | |
|---|---|
| ![merged](https://img.shields.io/badge/merged-2ea043?style=flat-square&logo=git&logoColor=white) **[Microsoft Edit](https://github.com/microsoft/edit/pull/1009)** | Fixed a crash on certain terminal input that lost unsaved work. |
| ![merged](https://img.shields.io/badge/merged-2ea043?style=flat-square&logo=git&logoColor=white) **[Uber h3-go](https://github.com/uber/h3-go/pull/183)** | Fixed precision loss in cell areas near the north pole. |
| ![4 merged](https://img.shields.io/badge/merged-×4-2ea043?style=flat-square&logo=git&logoColor=white) **[UMD Observatory data archive](https://github.com/warnerem/CCD-data-archive/pulls?q=is%3Apr+author%3Aiwang-1+is%3Amerged)** | Four merged pull requests to a web archive of astronomy data, 50,000+ records. |
| ![research](https://img.shields.io/badge/research-1E4B7A?style=flat-square) **[Quantum language research](https://github.com/iwang-1/qnlp-optimizers)** | A team project comparing ways to train quantum models for sentence classification. My part was dataset preparation, experiment integration and documentation. |
