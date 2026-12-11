<div align="center">

<a href="https://iwang-1.github.io/"><img src="assets/hero.svg" alt="Ivan Wang. Computer Science Honors, University of Maryland. Trying out different CS projects on GitHub. Software Development Engineer Intern at AWS." width="100%"></a>

<p>
  <img alt="AWS SDE Intern, Summer 2026" src="https://img.shields.io/badge/AWS-SDE_Intern_·_Summer_2026-A6431E?labelColor=7A2F14&style=for-the-badge&logo=amazonwebservices&logoColor=white">
  <img alt="UMD Computer Science Honors" src="https://img.shields.io/badge/UMD-Computer_Science_Honors-3D6FE0?labelColor=2A4FA8&style=for-the-badge">
</p>
<p>
  <a href="https://iwang-1.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-iwang--1.github.io-2F7D5B?labelColor=1F5A41&style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/ivanwang1"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-ivanwang1-7A4A8C?labelColor=57336A&style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:ivanwang8989@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-ivanwang8989@gmail.com-1F7F8C?labelColor=14585F&style=for-the-badge&logo=maildotru&logoColor=white"></a>
</p>

</div>

## 👋 About

Hi, I'm Ivan. I'm studying computer science at the University of Maryland, with minors in Data Science and Philosophy, and I'm in the department's honors program, which is built around research with a faculty mentor. I graduate in May 2027, and this past summer I interned at AWS as a software development engineer on the EC2 Networking team. I use my GitHub to try out different CS projects and learn how things work.

Outside of work I like mechanical keyboards, rock climbing, and keeping up with where the tech industry is heading.

## 🚀 What I built

<table>
<tr>
<td width="33%" valign="top">

### 🧭 [parallax-kv](https://github.com/iwang-1/parallax-kv)
**A database that runs on several machines**

Stays correct when machines crash. 2.9 million simulated operations, no lost or wrong data.

</td>
<td width="33%" valign="top">

### 💾 [accretion-db](https://github.com/iwang-1/accretion-db)
**A database that survives power cuts**

Simulated power loss at 330 different moments. No saved data was lost.

</td>
<td width="33%" valign="top">

### 🧲 [lodestone](https://github.com/iwang-1/lodestone)
**A fast search for similar things**

Right answers about 98% of the time, roughly 33x faster than checking every item.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🔌 [nki-tiny-llama](https://github.com/iwang-1/nki-tiny-llama)
**A small AI model for AWS's AI chip**

Same answers as the original in all 24 test cases, run in AWS's chip simulator.

</td>
<td width="33%" valign="top">

### 🧰 [nki-repair-bench](https://github.com/iwang-1/nki-repair-bench)
**Can an AI write code for AWS's AI chip?**

A setup that runs an AI's code in AWS's chip simulator and feeds the errors back. I planted 116 bugs to test the tests: the simulator rejected 48, and my strict checker caught all 62 that gave wrong answers. The AI experiment itself is still to run.

</td>
<td width="33%" valign="top">

### 🧪 [relaybench](https://github.com/iwang-1/relaybench)
**A lab for testing AI agents that take actions**

It shows what happens when something goes wrong halfway through, like a booking confirmation getting lost. An agent that just retried double-booked in 12 of 12 runs. One that checked first got it right 12 of 12. A real AI model passed 15 of 18 runs across six kinds of failure.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🛡️ [agent-sandbox](https://github.com/iwang-1/agent-sandbox)
**A safe place for AI agents to run code**

Each task gets a throwaway container with no internet, a pass that only works for that task, and a log that shows if anyone edited it. I wrote 109 tests that try to break it, and they found and fixed 8 real bugs.

</td>
<td width="33%" valign="top">

### 🚪 [llm-gateway](https://github.com/iwang-1/llm-gateway)
**One front door for AI models**

Apps talk to one service, which can switch to a backup provider when one fails and remembers repeat answers. In a test with a pretend provider that failed 1 call in 4, the backup turned 112 errors into 0, and remembering answers skipped about 85% of calls to the provider.

</td>
<td width="33%" valign="top">

### 📒 [ledger-agent](https://github.com/iwang-1/ledger-agent)
**An AI that answers money questions without making up numbers**

Every number in an answer is checked against the real records first. A real AI model (Claude) answered all 37 test questions correctly and never invented a number. In a separate test with a model rigged to invent numbers, the check blocked all 8 of them.

</td>
</tr>
</table>

## 🌍 Open source and research

| Project | What I did | Status |
|---|---|---|
| **[Microsoft Edit](https://github.com/microsoft/edit/pull/1009)** | Fixed a bug where certain input made the text editor crash and lose unsaved work. | Merged |
| **[Uber h3-go](https://github.com/uber/h3-go/pull/183)** | Fixed a rounding error in area measurements near the North Pole. | Merged |
| **[UMD Observatory data archive](https://github.com/warnerem/CCD-data-archive/pulls?q=is%3Apr+author%3Aiwang-1+is%3Amerged)** | Four fixes accepted into a website that archives 50,000+ astronomy records from the UMD Observatory. | 4 merged |
| **[Other open source projects](https://github.com/pulls?q=is%3Apr+author%3Aiwang-1+is%3Aopen+-user%3Aiwang-1)** | Bug fixes sent to projects from companies like Apple, Spotify, Netflix, Datadog, Google and Microsoft. | 20 waiting for review |
| **[Quantum language research](https://github.com/iwang-1/qnlp-optimizers)** | A team project comparing ways to train quantum computing models to sort sentences into categories. I prepared the data, ran the experiments and wrote the documentation. | Research |
