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
<img src="assets/cards/parallax-kv.svg" width="100%" alt="A write reaches the leader server, which copies it to two other servers">

**A database on several machines**

Keeps working correctly when machines crash. Tested with 2.9 million simulated operations and no lost or wrong data.

</td>
<td width="33%" valign="top">

### 💾 [accretion-db](https://github.com/iwang-1/accretion-db)
<img src="assets/cards/accretion-db.svg" width="100%" alt="Writes collect in memory, then move to disk together as one block">

**A power-cut-proof database**

Anything it said was saved is still there after a power cut. Tested at 330 different moments with nothing lost.

</td>
<td width="33%" valign="top">

### 🧲 [lodestone](https://github.com/iwang-1/lodestone)
<img src="assets/cards/lodestone.svg" width="100%" alt="A search point connects to the few items closest to it">

**A fast search for similar things**

Finds the closest matches almost instantly. About 98% right, and roughly 33x faster than checking every item.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🔌 [nki-tiny-llama](https://github.com/iwang-1/nki-tiny-llama)
<img src="assets/cards/nki-tiny-llama.svg" width="100%" alt="The same model written two ways gives the same next word">

**A small AI model for AWS's chip**

A small language model rewritten for AWS's chip. It gave the same answers as the original in all 24 test cases.

</td>
<td width="33%" valign="top">

### 🧰 [nki-repair-bench](https://github.com/iwang-1/nki-repair-bench)
<img src="assets/cards/nki-repair-bench.svg" width="100%" alt="A program with a planted bug goes to a checker, which catches it">

**Can an AI write AWS chip code?**

With AWS's guide in the prompt, an AI wrote working chip code first try in 40 of 42 runs. Without the guide, only&nbsp;5&nbsp;of&nbsp;42.

</td>
<td width="33%" valign="top">

### 🧪 [relaybench](https://github.com/iwang-1/relaybench)
<img src="assets/cards/relaybench.svg" width="100%" alt="After a timeout, blind retry books twice while checking first books once">

**A lab for testing AI agents**

Shows what happens when a step fails halfway. Retrying blindly double-booked 12 of 12 times; checking first got 12 of 12.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🛡️ [agent-sandbox](https://github.com/iwang-1/agent-sandbox)
<img src="assets/cards/agent-sandbox.svg" width="100%" alt="An agent with a signed pass runs inside a locked container; an out of scope request is denied">

**A safe place for AI agents**

Each task gets a locked-down container and a pass that only works for it. 109 tests tried to break it and found real bugs.

</td>
<td width="33%" valign="top">

### 🚪 [llm-gateway](https://github.com/iwang-1/llm-gateway)
<img src="assets/cards/llm-gateway.svg" width="100%" alt="A request to a failing provider is retried on a backup provider">

**One front door for AI models**

Switches to a backup provider when one fails and remembers repeat answers. In a test, 112 errors became&nbsp;0.

</td>
<td width="33%" valign="top">

### 📒 [ledger-agent](https://github.com/iwang-1/ledger-agent)
<img src="assets/cards/ledger-agent.svg" width="100%" alt="An answer is checked against the real records before it is accepted">

**An AI that never invents numbers**

Every number is checked against the real records. A real AI model (Claude) got all 37 test questions right.

</td>
</tr>
</table>

More on my [repositories page](https://github.com/iwang-1?tab=repositories).

## 🌍 Open source and research

| Company | Project | What I did | Status |
|---|---|---|---|
| **Microsoft** | [Edit](https://github.com/microsoft/edit/pull/1009) | Fixed a bug where certain input made the text editor crash and lose unsaved work. | Merged |
| **NVIDIA** | [cudaq-pulse](https://github.com/NVIDIA/cudaq-pulse/pull/923) | Made quantum register objects print in a readable form. | Merged |
| **Uber** | [h3-go](https://github.com/uber/h3-go/pull/183) | Fixed a rounding error in area measurements near the North Pole. | Merged |
| **UMD Observatory** | [Data archive](https://github.com/warnerem/CCD-data-archive/pulls?q=is%3Apr+author%3Aiwang-1+is%3Amerged) | Four fixes accepted into a website that archives 50,000+ astronomy records. | 4 merged |
| **Apple, Spotify, Netflix, Google and more** | [Other projects](https://github.com/search?q=author%3Aiwang-1+-user%3Aiwang-1+is%3Apr+is%3Aopen&type=pullrequests) | Bug fixes sent to open source projects from these companies and others, including Datadog, Meta and Microsoft. | Waiting for review |
| **Research** | [Quantum language research](https://github.com/iwang-1/qnlp-optimizers) | A team project comparing ways to train quantum computing models to sort sentences into categories. I prepared the data, ran the experiments and wrote the documentation. | Research |
