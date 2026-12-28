<div align="center">

<a href="https://iwang-1.github.io/"><img src="assets/hero.svg" alt="Ivan Wang. Computer Science Honors, University of Maryland. Trying out different CS projects on GitHub. Software Development Engineer Intern at AWS." width="100%"></a>

<p>Open source fixes merged at <a href="#open-source-and-research"><b>Databricks, Google, NVIDIA, Apple, Meta, Microsoft, Netflix</b> and more</a>.</p>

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

## About

Hi, I'm Ivan. I'm studying computer science at the University of Maryland, with minors in Data Science and Philosophy, and I'm in the department's honors program, which is built around research with a faculty mentor. I graduate in May 2027, and this past summer I interned at AWS as a software development engineer on the EC2 Networking team.

Outside of work I like mechanical keyboards, rock climbing, and keeping up with where the tech industry is heading.

## What I built

<table>
<tr>
<td width="33%" valign="top">

### [parallax-kv](https://github.com/iwang-1/parallax-kv)
<img src="assets/cards/parallax-kv.svg" width="100%" alt="A write reaches the leader server, which copies it to two other servers">

**A database on several machines**

Keeps working when machines crash. Tested on 2.65 million simulated actions, nothing lost.

</td>
<td width="33%" valign="top">

### [accretion-db](https://github.com/iwang-1/accretion-db)
<img src="assets/cards/accretion-db.svg" width="100%" alt="Writes collect in memory, then move to disk together as one block">

**A power-cut-proof database**

Anything it said was saved is still there after a power cut. Tested at 330 different moments.

</td>
<td width="33%" valign="top">

### [lodestone](https://github.com/iwang-1/lodestone)
<img src="assets/cards/lodestone.svg" width="100%" alt="A search point connects to the few items closest to it">

**A fast search for similar things**

Finds the closest matches instantly. About 98% right, and about 10x faster than checking all.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### [nki-tiny-llama](https://github.com/iwang-1/nki-tiny-llama)
<img src="assets/cards/nki-tiny-llama.svg" width="100%" alt="The same model written two ways gives the same next word">

**A small AI model for AWS's chip**

A small language model rewritten for AWS's chip. It matches the original; 36 of 36 bugs caught.

</td>
<td width="33%" valign="top">

### [nki-repair-bench](https://github.com/iwang-1/nki-repair-bench)
<img src="assets/cards/nki-repair-bench.svg" width="100%" alt="A program with a planted bug goes to a checker, which catches it">

**Can an AI write AWS chip code?**

With AWS's guide, an AI wrote working chip code first try in 100 of 102 runs; without, 18.

</td>
<td width="33%" valign="top">

### [relaybench](https://github.com/iwang-1/relaybench)
<img src="assets/cards/relaybench.svg" width="100%" alt="After a timeout, blind retry books twice while checking first books once">

**A lab for testing AI agents**

When a step fails halfway, blind retries double-booked 12 of 12 times; checking first never did.

</td>
</tr>
<tr>
<td width="33%" valign="top">

### [agent-sandbox](https://github.com/iwang-1/agent-sandbox)
<img src="assets/cards/agent-sandbox.svg" width="100%" alt="An agent with a signed pass runs inside a locked container; an out of scope request is denied">

**A safe place for AI agents**

Each task gets a locked-down container and a pass that only works for it. 185 tests check it.

</td>
<td width="33%" valign="top">

### [llm-gateway](https://github.com/iwang-1/llm-gateway)
<img src="assets/cards/llm-gateway.svg" width="100%" alt="A request to a failing provider is retried on a backup provider">

**One front door for AI models**

Switches to a backup provider when one fails and remembers repeat answers. Errors 25% to 0%.

</td>
<td width="33%" valign="top">

### [ledger-agent](https://github.com/iwang-1/ledger-agent)
<img src="assets/cards/ledger-agent.svg" width="100%" alt="An answer is checked against the real records before it is accepted">

**An AI that checks its numbers**

Every number is checked against the real records. Of 109 hard questions it got 106 right.

</td>
</tr>
</table>

More on my [repositories page](https://github.com/iwang-1?tab=repositories).

## Open source and research
<!-- counted: https://github.com/Azure/acr-cli/pull/775 -->
<!-- counted: https://github.com/NVIDIA-NeMo/Automodel/pull/5524 -->
<!-- counted: https://github.com/NVIDIA/AutoFA/pull/92 -->
<!-- counted: https://github.com/NVIDIA/AutoFA/pull/93 -->
<!-- counted: https://github.com/NVIDIA/NVSentinel/pull/2874 -->
<!-- counted: https://github.com/NVIDIA/NVSentinel/pull/2875 -->
<!-- counted: https://github.com/NVIDIA/aistore/pull/446 -->
<!-- counted: https://github.com/NVIDIA/cudaq-pulse/pull/1318 -->
<!-- counted: https://github.com/NVIDIA/cudaq-pulse/pull/923 -->
<!-- counted: https://github.com/NVIDIA/cudaq-pulse/pull/928 -->
<!-- counted: https://github.com/Netflix/atlas/pull/2091 -->
<!-- counted: https://github.com/Netflix/spectator/pull/1368 -->
<!-- counted: https://github.com/databricks/sjsonnet/pull/1130 -->
<!-- counted: https://github.com/google/go-cloud/pull/3928 -->
<!-- counted: https://github.com/google/keep-sorted/pull/162 -->
<!-- counted: https://github.com/microsoft/mimalloc/pull/1491 -->
<!-- counted: https://github.com/superfly/flyctl/pull/6441 -->
<!-- counted: https://github.com/superfly/flyctl/pull/6448 -->
<!-- counted: https://github.com/uber/h3-js/pull/257 -->

| Where | Highlight | Merged |
|---|---|---|
| **Databricks**<br>[sjsonnet](https://github.com/databricks/sjsonnet/pull/1129) · [ontobricks](https://github.com/databrickslabs/ontobricks/pull/390) | Made a configuration language reject mistakes it used to accept silently. | [3 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Adatabricks+org%3Adatabrickslabs&type=pullrequests) |
| **Google**<br>[pprof](https://github.com/google/pprof/pull/1083) · [go-github](https://github.com/google/go-github/pull/4899) | Fixed a performance profiler dropping entries that matched the user’s filter. | [4 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Agoogle&type=pullrequests) |
| **NVIDIA**<br>[aistore](https://github.com/NVIDIA/aistore/pull/448) · [Automodel](https://github.com/NVIDIA-NeMo/Automodel/pull/5522) | Fixed a storage system losing part of a file that was uploaded again. | [11 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3ANVIDIA+org%3ANVIDIA-NeMo&type=pullrequests) |
| **Apple**<br>[swift-nio](https://github.com/apple/swift-nio/pull/3791) · [servicetalk](https://github.com/apple/servicetalk/pull/3766) | Fixed a randomly failing test and removed outdated code in two networking libraries. | [2 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Aapple&type=pullrequests) |
| **Meta**<br>[time](https://github.com/meta/time/commit/2065462fc5214432207a91c1f961f6f1f7f3a38f) · [ThreatExchange](https://github.com/meta/ThreatExchange/pull/2163) | Fixed a time-sync bug that could turn a date in 2036 into one in 1900. | [1 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Ameta&type=pullrequests) |
| **Microsoft**<br>[Edit](https://github.com/microsoft/edit/pull/1009) · [mimalloc](https://github.com/microsoft/mimalloc/commit/9743b25882d969954bfec606a50819b911ff848b) | Fixed a text editor crash that lost unsaved work. Also reported a memory allocator bug, which the maintainer fixed and credited. | [2 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Amicrosoft+org%3AAzure&type=pullrequests) |
| **Netflix**<br>[atlas](https://github.com/Netflix/atlas/pull/2092) · [sureal](https://github.com/Netflix/sureal/pull/70) | Fixed a data storage bug in a monitoring system. | [4 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3ANetflix&type=pullrequests) |
| **Uber**<br>[causalml](https://github.com/uber/causalml/pull/1260) · [h3-go](https://github.com/uber/h3-go/pull/183) | Fixed test data leaking into training in a benchmark. | [3 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Auber&type=pullrequests) |
| **Still open**<br>[All open pull requests](https://github.com/search?q=author%3Aiwang-1+-user%3Aiwang-1+is%3Apr+is%3Aopen&type=pullrequests) | Bug fixes sent to open source projects, including ones at Google, Meta, Datadog, Pinterest and others. | In&nbsp;review |
| **Research**<br>[Quantum language research](https://github.com/iwang-1/qnlp-optimizers) | A team project comparing ways to train quantum computing models to sort sentences into categories. I prepared the data, ran the experiments and wrote the documentation. | Research |

<details>
<summary><b>More companies and projects</b></summary>
<br>

| Where | Highlight | Merged |
|---|---|---|
| **Mistral AI**<br>[mistral-common](https://github.com/mistralai/mistral-common/pull/588) | Fixed some images showing the wrong background when prepared for a model. | [1 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Amistralai&type=pullrequests) |
| **Spotify**<br>[luigi](https://github.com/spotify/luigi/pull/3494) | Fixed some saved list settings failing to load. | [1 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Aspotify&type=pullrequests) |
| **Pinterest**<br>[thriftcheck](https://github.com/pinterest/thriftcheck/pull/142) | Fixed default settings being skipped when there is no settings file. | [1 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Apinterest&type=pullrequests) |
| **Fly.io**<br>[flyctl](https://github.com/superfly/flyctl/pull/6337) | Fixed secrets being cut off at the first # sign. | [3 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Asuperfly&type=pullrequests) |
| **Discord**<br>[discord-api-docs](https://github.com/discord/discord-api-docs/pull/8801) | Fixed invalid examples in the API documentation. | [1 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Adiscord&type=pullrequests) |
| **Notion**<br>[notion-sdk-js](https://github.com/makenotion/notion-sdk-js/pull/858) | Fixed query settings being silently dropped. | [1 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Amakenotion&type=pullrequests) |
| **DoorDash**<br>[oapi-codegen-dd](https://github.com/doordash-oss/oapi-codegen-dd/pull/213) | Fixed a code generator dropping a valid option. | [1 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Adoordash-oss&type=pullrequests) |
| **Confluent**<br>[confluent-kafka-go](https://github.com/confluentinc/confluent-kafka-go/pull/1658) | Fixed old cached data being kept after deletion. | [1 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Aconfluentinc&type=pullrequests) |
| **OpenSSF**<br>[cve-bin-tool](https://github.com/ossf/cve-bin-tool/pull/6251) | Fixed a security scanner skipping some packages. | [1 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Aossf&type=pullrequests) |
| **ludwig-ai**<br>[ludwig](https://github.com/ludwig-ai/ludwig/pull/4312) | Fixed logged run times showing the wrong fraction of a second. | [1 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Aludwig-ai&type=pullrequests) |
| **UMD Observatory**<br>[Data archive](https://github.com/warnerem/CCD-data-archive/pulls?q=is%3Apr+author%3Aiwang-1+is%3Amerged) | Fixes to a website that archives 50,000+ astronomy records. | [4 merged](https://github.com/search?q=author%3Aiwang-1+is%3Apr+is%3Amerged+org%3Awarnerem&type=pullrequests) |

</details>
