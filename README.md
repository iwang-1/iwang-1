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
<!-- already covered by another row: https://github.com/NVIDIA/cudaq-pulse/pull/928 -->

| Where | Fix | Status |
|---|---|---|
| **Apple**<br>[servicetalk](https://github.com/apple/servicetalk/pull/3766) | Removed outdated workaround code from a networking library. | Merged |
| **NVIDIA**<br>[cudaq-pulse](https://github.com/NVIDIA/cudaq-pulse/pull/923) | Made quantum register objects print in a readable form, and made wrong option types give a clear error. | Merged |
| **Meta**<br>[time](https://github.com/meta/time/commit/2065462fc5214432207a91c1f961f6f1f7f3a38f) | Fixed an NTP rollover bug that could turn a 2036 timestamp into a date in 1900. | Merged |
| **Uber**<br>[h3-go](https://github.com/uber/h3-go/pull/183) | Fixed a rounding error in area measurements near the North Pole. | Merged |
| **Microsoft**<br>[Edit](https://github.com/microsoft/edit/pull/1009) | Fixed a bug where certain input made the text editor crash and lose unsaved work. | Merged |
| **Confluent**<br>[confluent-kafka-go](https://github.com/confluentinc/confluent-kafka-go/pull/1658) | Fixed old cached data being kept after a schema was deleted. | Merged |
| **Notion**<br>[notion-sdk-js](https://github.com/makenotion/notion-sdk-js/pull/858) | Fixed query settings being silently dropped from requests. | Merged |
| **DoorDash**<br>[oapi-codegen-dd](https://github.com/doordash-oss/oapi-codegen-dd/pull/213) | Fixed a code generator dropping the word “null” when it was a valid option. | Merged |
| **Spotify**<br>[luigi](https://github.com/spotify/luigi/pull/3494) | Fixed saved list values with true, none or dictionary items failing to load. | Merged |
| **OpenSSF**<br>[cve-bin-tool](https://github.com/ossf/cve-bin-tool/pull/6251) | Fixed a security scanner skipping some Debian packages when reading a package list. | Merged |
| **Fly.io**<br>[flyctl](https://github.com/superfly/flyctl/pull/6337) | Fixed a command line tool cutting a secret's value off at the first # sign when importing secrets. | Merged |
| **Fly.io**<br>[flyctl](https://github.com/superfly/flyctl/pull/6441) | Fixed a crash when the tool read a version number with an empty part. | Merged |
| **Discord**<br>[discord-api-docs](https://github.com/discord/discord-api-docs/pull/8801) | Fixed invalid JSON in three examples in the API documentation. | Merged |
| **Mistral AI**<br>[mistral-common](https://github.com/mistralai/mistral-common/pull/588) | Fixed PNG images with a transparent color showing the wrong background when prepared for a model. | Merged |
| **Apple**<br>[swift-nio](https://github.com/apple/swift-nio/pull/3791) | Fixed a test in a networking library that failed at random. | Merged |
| **NVIDIA**<br>[cudaq-pulse](https://github.com/NVIDIA/cudaq-pulse/pull/1318) | Fixed a complex-number waveform silently losing its imaginary part. | Merged |
| **UMD Observatory**<br>[Data archive](https://github.com/warnerem/CCD-data-archive/pulls?q=is%3Apr+author%3Aiwang-1+is%3Amerged) | Fixes accepted into a website that archives 50,000+ astronomy records. | Merged |
| **Microsoft**<br>[mimalloc](https://github.com/microsoft/mimalloc/commit/9743b25882d969954bfec606a50819b911ff848b) | Reported undefined behavior in Microsoft’s memory allocator on ARM. The maintainer fixed it and credited [my PR](https://github.com/microsoft/mimalloc/pull/1491). | Fixed |
| **Google**<br>[keep-sorted](https://github.com/google/keep-sorted/pull/162) | Fixed a sorting tool changing its own default settings while reading one file. | Merged |
| **Fly.io**<br>[flyctl](https://github.com/superfly/flyctl/pull/6448) | Made Fly’s command line tool reject negative memory sizes. | Merged |
| **Google**<br>[pprof](https://github.com/google/pprof/pull/1083) | Fixed a performance profiler dropping entries that matched the user’s filter. | Merged |
| **ludwig-ai**<br>[ludwig](https://github.com/ludwig-ai/ludwig/pull/4312) | Fixed logged run times losing zeros, which showed the wrong fraction of a second. | Merged |
| **Google**<br>[go-cloud](https://github.com/google/go-cloud/pull/3928) | Let Google's in-memory test database save lists, nested data and times to a file. | Merged |
| **Google**<br>[go-github](https://github.com/google/go-github/pull/4899) | Fixed Google's GitHub library failing when a list of access tokens was requested without options. | Merged |
| **Azure**<br>[acr-cli](https://github.com/Azure/acr-cli/pull/775) | Made Azure's image cleanup tool reject an age limit it cannot read. | Merged |
| **Meta**<br>[ThreatExchange](https://github.com/meta/ThreatExchange/pull/2163) | Made Meta's abuse detection library remove image fingerprints that were withdrawn or deleted. | Merged |
| **NVIDIA**<br>[aistore](https://github.com/NVIDIA/aistore/pull/448) | Fixed NVIDIA's storage system losing a file part that was uploaded again. | Merged |
| **NVIDIA**<br>[aistore](https://github.com/NVIDIA/aistore/pull/446) | Fixed NVIDIA's storage system leaving an upload locked after a missing part. | Merged |
| **Netflix**<br>[spectator](https://github.com/Netflix/spectator/pull/1368) | Fixed Netflix's metrics library mishandling replies that have a length but no body. | Merged |
| **NVIDIA-NeMo**<br>[Automodel](https://github.com/NVIDIA-NeMo/Automodel/pull/5524) | Made NVIDIA's model training toolkit keep a model's reasoning when regenerating answers. | Merged |
| **NVIDIA-NeMo**<br>[Automodel](https://github.com/NVIDIA-NeMo/Automodel/pull/5522) | Fixed captions being paired with the wrong video or image when file names repeated. | Merged |
| **Uber**<br>[h3-js](https://github.com/uber/h3-js/pull/257) | Made Uber's map grid library report an error when it cannot draw a path. | Merged |
| **Uber**<br>[causalml](https://github.com/uber/causalml/pull/1260) | Fixed test data leaking into training in one of Uber's cause and effect benchmarks. | Merged |
| **databrickslabs**<br>[ontobricks](https://github.com/databrickslabs/ontobricks/pull/390) | Kept data types valid when Databricks data rules are saved and loaded. | Merged |
| **NVIDIA**<br>[NVSentinel](https://github.com/NVIDIA/NVSentinel/pull/2875) | Made a failed Google Cloud machine restart get reported as failed. | Merged |
| **NVIDIA**<br>[NVSentinel](https://github.com/NVIDIA/NVSentinel/pull/2874) | Made a health monitor retry a time period after a failed AWS check. | Merged |
| **NVIDIA**<br>[AutoFA](https://github.com/NVIDIA/AutoFA/pull/93) | Stopped half-converted training datasets from being published. | Merged |
| **NVIDIA**<br>[AutoFA](https://github.com/NVIDIA/AutoFA/pull/92) | Kept each record's input when training records have different shapes. | Merged |
| **pinterest**<br>[thriftcheck](https://github.com/pinterest/thriftcheck/pull/142) | Fixed Pinterest's code checking tool skipping its default settings when there is no settings file. | Merged |
| **Netflix**<br>[atlas](https://github.com/Netflix/atlas/pull/2091) | Fixed a trend line in Netflix's monitoring system staying wrong after one very large value. | Merged |
| **databricks**<br>[sjsonnet](https://github.com/databricks/sjsonnet/pull/1129) | Made Databricks' configuration language reject extra entries that were silently accepted. | Merged |
| **databricks**<br>[sjsonnet](https://github.com/databricks/sjsonnet/pull/1130) | Made Databricks' configuration language reject the same name being defined twice. | Merged |
| **Netflix**<br>[atlas](https://github.com/Netflix/atlas/pull/2092) | Fixed a data storage bug in Netflix's monitoring system for certain sizes. | Merged |
| **Netflix**<br>[sureal](https://github.com/Netflix/sureal/pull/70) | Fixed Netflix's video quality scoring tool matching settings to the wrong videos. | Merged |
| **Netflix, Snowflake, Datadog**<br>[Other projects](https://github.com/search?q=author%3Aiwang-1+-user%3Aiwang-1+is%3Apr+is%3Aopen&type=pullrequests) | Bug fixes sent to open source projects, including ones at Google, Meta, Datadog, Pinterest and others. | In&nbsp;review |
| **Research**<br>[Quantum language research](https://github.com/iwang-1/qnlp-optimizers) | A team project comparing ways to train quantum computing models to sort sentences into categories. I prepared the data, ran the experiments and wrote the documentation. | Research |
