<div align="center">

<a href="https://iwang-1.github.io/"><img src="assets/hero.svg" alt="Ivan Wang. Computer Science Honors, University of Maryland. Trying out different CS projects on GitHub. Software Development Engineer Intern at AWS." width="100%"></a>

<p>
  <img alt="AWS SDE Intern, Summer 2026" src="https://img.shields.io/badge/AWS-SDE_Intern_·_Summer_2026-6B5BD6?labelColor=1B2750&style=for-the-badge&logo=amazonwebservices&logoColor=white">
  <img alt="UMD Computer Science Honors" src="https://img.shields.io/badge/UMD-Computer_Science_Honors-3D6FE0?labelColor=1B2750&style=for-the-badge">
</p>
<p>
  <a href="https://iwang-1.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-iwang--1.github.io-3D6FE0?labelColor=1B2750&style=for-the-badge"></a>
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
**A database that runs on several machines**

It keeps working correctly even when some of the machines crash.

> I tested it with 2.9 million simulated operations while machines crashed and the network failed, and found no lost or wrong data. Grouping writes together made it about 14x faster.

![Go](https://img.shields.io/badge/Go-3D6FE0?style=flat-square)
![Databases](https://img.shields.io/badge/Databases-6B5BD6?style=flat-square)
![Testing](https://img.shields.io/badge/Testing-6B5BD6?style=flat-square)

</td>
<td width="50%" valign="top">

### 💾 [accretion-db](https://github.com/iwang-1/accretion-db)
**A database that survives power cuts**

Anything it said was saved is still there after the power goes out.

> I simulated power loss at 330 different moments and no saved data was lost. I also compared it with a well-known database and published the results, including where mine comes up short.

![Rust](https://img.shields.io/badge/Rust-3D6FE0?style=flat-square)
![Databases](https://img.shields.io/badge/Databases-6B5BD6?style=flat-square)
![Testing](https://img.shields.io/badge/Testing-6B5BD6?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧲 [lodestone](https://github.com/iwang-1/lodestone)
**A fast search for finding similar things**

Given an item, it finds the closest matches among thousands almost instantly, and checks its own accuracy.

> On 50,000 items it found the right answers about 98% of the time, roughly 33x faster than checking every item one by one (and the slow check had far more computing power).

![Rust](https://img.shields.io/badge/Rust-3D6FE0?style=flat-square)
![Search](https://img.shields.io/badge/Search-6B5BD6?style=flat-square)

</td>
<td width="50%" valign="top">

### 🔌 [nki-tiny-llama](https://github.com/iwang-1/nki-tiny-llama)
**A small AI model for AWS's AI chip**

I rewrote a small AI language model in the language AWS uses for its Trainium chip, and ran it in AWS's simulator of that chip.

> It gave the same answers as the original in all 24 test cases. A memory trick cut the amount of math by about 20x (counted, not timed on a real chip).

![Python](https://img.shields.io/badge/Python-3D6FE0?style=flat-square)
![AI](https://img.shields.io/badge/AI-6B5BD6?style=flat-square)
![AWS](https://img.shields.io/badge/AWS-6B5BD6?style=flat-square)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧪 [relaybench](https://github.com/iwang-1/relaybench)
**A lab for testing AI agents that take actions**

It shows what happens when something goes wrong halfway through, like a booking confirmation getting lost.

> An agent that just retried double-booked in 12 of 12 runs. One that checked first got it right 12 of 12, and all 72 runs replay exactly.

![Python](https://img.shields.io/badge/Python-3D6FE0?style=flat-square)
![AI](https://img.shields.io/badge/AI-6B5BD6?style=flat-square)
![Testing](https://img.shields.io/badge/Testing-6B5BD6?style=flat-square)

</td>
<td width="50%" valign="top">

### 🧵 [testtrail](https://github.com/iwang-1/testtrail)
**Picks which tests to re-run after a change**

It follows what each file depends on, so after a code change you only re-run the tests that could be affected.

> On bugs I planted in a real project, it picked 5 of the 5 tests that really failed.

![Python](https://img.shields.io/badge/Python-3D6FE0?style=flat-square)
![Testing](https://img.shields.io/badge/Testing-6B5BD6?style=flat-square)

</td>
</tr>
</table>

## 🎮 More projects

| Project | What it is | Result |
|---|---|---|
| [**local-jeopardy**](https://github.com/iwang-1/local-jeopardy) · TypeScript | A trivia game for friends: write your own clues, put the board on a big screen, and buzz in from your phone. | Everyone plays on the same Wi-Fi and joins with a QR code |
| [**buzzer-ios**](https://github.com/iwang-1/buzzer-ios) · Swift | The iPhone buzzer app for local-jeopardy. | Tested against the real game server |
| [**professor-ratings**](https://github.com/iwang-1/professor-ratings) · Python | Predicts a professor's star rating from what students wrote about them. | Explains about 79% of the variation in ratings on held-out data |
| [**weather-attendance**](https://github.com/iwang-1/weather-attendance) · Python | Does weather change attendance? | A rain effect looked real, then disappeared once barely-wet days stopped counting as rain |
| [**spillway-join**](https://github.com/iwang-1/spillway-join) · Rust | Combines two huge tables without running out of memory. | Gives the same answers as SQLite, and 2.6x faster once I tuned it |
| [**batchwindow**](https://github.com/iwang-1/batchwindow) · Python | Groups AI requests into batches so fewer of them miss their deadline. | Late requests dropped from 12 to 4 out of 12 in my small tests |
| [**leasepost**](https://github.com/iwang-1/leasepost) · Python | A job queue that keeps a slow or paused worker from handing in an out-of-date result. | Checked 256 job runs across 8 workers, including ones I killed on purpose |
| [**minuteledger**](https://github.com/iwang-1/minuteledger) · Python | Running totals by time window that stay right even when late corrections arrive. | Crashed twice in a row 40 times and still matched a clean run every time |

## 🌍 Open source and research

| | |
|---|---|
| ![merged](https://img.shields.io/badge/merged-6B5BD6?style=flat-square) **[Microsoft Edit](https://github.com/microsoft/edit/pull/1009)** | Fixed a bug where certain keystrokes made the text editor crash and lose unsaved work. |
| ![merged](https://img.shields.io/badge/merged-6B5BD6?style=flat-square) **[Uber h3-go](https://github.com/uber/h3-go/pull/183)** | Fixed a rounding error in area measurements near the North Pole. |
| ![4 merged](https://img.shields.io/badge/merged_×4-6B5BD6?style=flat-square) **[UMD Observatory data archive](https://github.com/warnerem/CCD-data-archive/pulls?q=is%3Apr+author%3Aiwang-1+is%3Amerged)** | Four fixes accepted into a website that archives 50,000+ astronomy images from UMD's telescope. |
| ![research](https://img.shields.io/badge/research-3D6FE0?style=flat-square) **[Quantum language research](https://github.com/iwang-1/qnlp-optimizers)** | A team project comparing ways to train quantum computing models to sort sentences into categories. I prepared the data, ran the experiments and wrote the documentation. |
