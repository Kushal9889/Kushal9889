<!-- Every fact on this page is also plain text: images are decoration for people, text is what search and sourcing tools index. -->
<!-- Sources: resume V19, Crossref DOIs, Credly badges, GitHub API. Self-hosted assets, no trackers. The chip is a procedural Three.js model rendered to WebP. -->

<a id="top"></a>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Kushal Gaddamwar, AI Engineer: LLM agents, retrieval and evaluation" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <img alt="Agents that cite their sources, and evals that gate every release. Retrieval measured, not guessed: precision@1 0.86, MRR 0.93. Merged upstream: two fixes in FastMCP, #5978 and #5980. NVIDIA-Certified Professional: Agentic AI, Claude Certified Developer." src="assets/typing.svg" width="720">
</p>

<p align="center">
  <a href="mailto:kushal7887pd@gmail.com"><img alt="available: Feb 11, 2027 · F-1 OPT · STEM OPT eligible" src="https://img.shields.io/badge/available-Feb%2011,%202027%20·%20F--1%20OPT%20·%20STEM%20OPT%20eligible-0f766e?style=flat-square"></a>
  <a href="https://www.google.com/maps/place/San+Jose,+CA"><img alt="location: San Jose, CA, open to relocation" src="https://img.shields.io/badge/location-San%20Jose,%20CA%20·%20open%20to%20relocation-3b5bdb?style=flat-square"></a>
  <a href="https://kushal-portfolio-223.netlify.app"><img alt="portfolio: live agent" src="https://img.shields.io/badge/portfolio-live%20agent-24292f?style=flat-square&logo=netlify"></a>
  <a href="https://www.linkedin.com/in/kushal-gaddamwar"><img alt="LinkedIn: kushal-gaddamwar" src="https://img.shields.io/badge/LinkedIn-kushal--gaddamwar-0a66c2?style=flat-square"></a>
  <a href="https://orcid.org/0009-0009-9318-1616"><img alt="ORCID: 0009-0009-9318-1616" src="https://img.shields.io/badge/ORCID-0009--0009--9318--1616-a6ce39?style=flat-square&logo=orcid"></a>
</p>

**I build multi-agent systems and the retrieval that keeps them honest.**
AI Solution Engineer at **Boston University's Questrom Consulting Lab**, with two merged fixes in **FastMCP**. M.S. in Computer Science, graduating December 2026. **NVIDIA-Certified Professional: Agentic AI** and **Claude Certified Developer**. First author on an IEEE paper in automated program repair. Available February 11, 2027 (F-1 OPT, STEM OPT eligible).

<p align="center"><sub>
<a href="#features-and-characteristics">features</a> · <a href="#experience">experience</a> · <a href="#open-source">open source</a> · <a href="#selected-work">selected work</a> · <a href="#publications">publications</a> · <a href="#certifications">certifications</a> · <a href="#stack">stack</a> · <a href="#where-this-breaks">where this breaks</a> · <a href="#contact">contact</a>
</sub></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

## Features and characteristics

<img align="right" width="360" src="assets/kg1.webp" alt="A rotating 3D chip package marked KG-1, Agent Infra: the infrastructure these features run on">

**Features**
- **Client agents:** a 14-tool LangGraph agent on Azure OpenAI for a consulting client; tool-calling accuracy raised from 56% to 93%.
- **Measured retrieval:** hybrid BM25 + vector search with Cohere re-ranking; precision@1 0.86, MRR 0.93.
- **Evals as a release gate:** 16 agent evals run 5 times before every portfolio release.
- **Agent infrastructure:** a Claude Code harness for a client: hooks that supply the right context, block unsafe writes and git commands, and keep agents away from secrets.
- **Guardrails:** PII and entity redaction before retrieval; cited answers streamed over FastAPI SSE.
- **Upstream:** two merged fixes in FastMCP ([#5978](https://github.com/PrefectHQ/fastmcp/pull/5978), [#5980](https://github.com/PrefectHQ/fastmcp/pull/5980)); an open PR to vLLM; a Deep Agents bug fixed by a maintainer from my report.

**Add-ons:** NVIDIA-Certified Professional: Agentic AI · Claude Certified Developer

<br clear="right">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/metrics-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/metrics-light.svg">
  <img alt="0.86 precision@1 and 0.93 MRR on 35 scored queries; 1.7 s median latency; 14-tool client agent; 91.4% paper accuracy vs 88.2% alone" src="assets/metrics-light.svg" width="100%">
</picture>

| Characteristic | Test condition | Check it |
|---|---|---|
| **0.86** precision@1, **0.93** MRR | portfolio retrieval agent, 35 scored queries, August 2026 | [kushal-portfolio-v2](https://github.com/Kushal9889/kushal-portfolio-v2) |
| **1.7 s** median latency, **32 of 32** passed | live agent, 32 test questions, October 2026 | [live agent](https://kushal-portfolio-223.netlify.app) |
| **16 evals x 5 runs** | eval suite that gates every portfolio release | `npm run test:evals` in the repo |
| **14** tools | LangGraph agent for a consulting client | work, private repository |
| **91.4%** vs 88.2% | transformer + GNN vs transformer alone | [IEEE paper](https://doi.org/10.1109/ICAICCIT64383.2024.10912101) |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

## Experience

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/timeline-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/timeline-light.svg">
  <img alt="Timeline from Growaza (Jan 2024) to graduation (Dec 2026) and availability (Feb 11, 2027); current roles marked" src="assets/timeline-light.svg" width="100%">
</picture>

**Boston University, Questrom Consulting Lab** · AI Solution Engineer, August 2026 to present
Built an agent harness for a client's Claude Code setup: hooks that supply the right context, block unsafe writes and git commands, and keep agents away from secrets. On the same client's field service platform (Django REST Framework, PostgreSQL, React), built the recurring-schedule engine, which creates one job per date with no duplicates and keeps staff edits; the import of old records, with a dry run, a log of every row and undo per batch; and role-based access control on every API endpoint, denying by default.

**Boston University, Questrom Consulting Lab** · Research Assistant (AI Engineer), May 2026 to August 2026
Raised tool-calling accuracy from 56% to 93% on a client's AI document assistant on Azure, and worked with the client from requirements to deployment, demoing features along the way. It is a LangGraph agent exposing **14 tools** for document question answering, comparison and template-driven generation. Hybrid retrieval with LLM query rewriting and Cohere re-ranking, LLM-as-a-Judge evaluation for hallucination rate, PII redaction guardrails, and a Cosmos DB Gremlin knowledge graph.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg">
  <img alt="Enterprise document agent pipeline: question, query rewrite, hybrid retrieval, Cohere re-rank, LangGraph agent with 14 tools, PII guardrails, cited answer over FastAPI SSE" src="assets/architecture-light.svg" width="100%">
</picture>

**Boston University** · Graduate Teaching Assistant, MET CS 664 Artificial Intelligence (about 40 graduate students), September 2026 to December 2026

**IMG Systems Pvt. Ltd.** · Software Engineering Intern, Remote, August 2024 to April 2025
Built a FastAPI service where an LLM turns resumes into structured outputs and Pydantic rejects bad records.

**Growaza Pvt. Ltd.** · Associate Software Engineer Intern, Remote, January to July 2024
Built Node.js APIs with Redis caching and MySQL, and an inventory dashboard, for an online store.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

## Open source

Status and star counts below are rewritten weekly from the GitHub API by [a workflow in this repository](.github/scripts/refresh.py), so a merge shows up here without anyone editing the page.

<!--START_OSS-->
| Project | Contribution | Status | Stars |
|---|---|---|---|
| [FastMCP](https://github.com/PrefectHQ/fastmcp) | PR [#5978](https://github.com/PrefectHQ/fastmcp/pull/5978): sampling requests keep their tools when they pass through the proxy, from my report [#5977](https://github.com/PrefectHQ/fastmcp/issues/5977) | **PR, merged** <img alt="merged" src="https://img.shields.io/badge/merged-d9480f?style=flat-square"> | **29.2k** ★ |
| [FastMCP](https://github.com/PrefectHQ/fastmcp) | PR [#5980](https://github.com/PrefectHQ/fastmcp/pull/5980): web sign-in and payment steps (URL-mode elicitation) work through the proxy, from my report [#5979](https://github.com/PrefectHQ/fastmcp/issues/5979) | **PR, merged** <img alt="merged" src="https://img.shields.io/badge/merged-d9480f?style=flat-square"> | **29.2k** ★ |
| [vLLM](https://github.com/vllm-project/vllm) | PR [#56846](https://github.com/vllm-project/vllm/pull/56846): pythonic tool parsers agree across streaming and non-streaming modes, from my report [#56840](https://github.com/vllm-project/vllm/issues/56840) | **PR, under review** <img alt="live status" src="https://img.shields.io/github/pulls/detail/state/vllm-project/vllm/56846?style=flat-square&label=live"> | **99.8k** ★ |
| [LangChain Deep Agents](https://github.com/langchain-ai/deepagents) | issue [#4846](https://github.com/langchain-ai/deepagents/issues/4846): `CompositeBackend.ls("/")` swallowed default-backend errors; reproduction filed; maintainer fix [#4925](https://github.com/langchain-ai/deepagents/pull/4925) credits my report | **issue, fixed** <img alt="live status" src="https://img.shields.io/github/issues/detail/state/langchain-ai/deepagents/4846?style=flat-square&label=live"> | **32.3k** ★ |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | issue [#3490](https://github.com/modelcontextprotocol/python-sdk/issues/3490): a rejected `connect_to_server` leaves its transport running | **issue, open** <img alt="live status" src="https://img.shields.io/github/issues/detail/state/modelcontextprotocol/python-sdk/3490?style=flat-square&label=live"> | **25.3k** ★ |
<!--END_OSS-->

**Reported** [langchain-ai/deepagents#4846](https://github.com/langchain-ai/deepagents/issues/4846): `CompositeBackend.ls("/")` aggregated results at the root and discarded errors from the default backend, so a caller whose backend had failed saw a healthy but nearly empty filesystem. Filed with a reproduction and a proposed fix mirroring the existing `grep` root-merge check. A LangChain maintainer authored and merged the fix in [#4925](https://github.com/langchain-ai/deepagents/pull/4925) three days later, crediting the report by name.

> [!NOTE]
> I did not write the patch. `deepagents` restricts merges to organisation contributors. What the report demonstrates is the part that transfers: reading an unfamiliar production SDK closely enough to find where it contradicts its own documented invariant, and writing it up precisely enough that someone senior acted without needing to ask a question.

<details>
<summary><b>recently</b>: my newest issues and pull requests in open-source projects with 1,000+ stars, with live star counts, refreshed weekly</summary>

<!--START_ACTIVITY-->
- [PrefectHQ/fastmcp#5980](https://github.com/PrefectHQ/fastmcp/pull/5980) · 29.2k stars, PR, merged: Forward URL-mode elicitation through the proxy
- [PrefectHQ/fastmcp#5979](https://github.com/PrefectHQ/fastmcp/issues/5979) · 29.2k stars, issue, fixed: Proxy relays URL-mode elicitation as an empty form
- [PrefectHQ/fastmcp#5978](https://github.com/PrefectHQ/fastmcp/pull/5978) · 29.2k stars, PR, merged: Forward sampling tools through the proxy's sampling relay
- [PrefectHQ/fastmcp#5977](https://github.com/PrefectHQ/fastmcp/issues/5977) · 29.2k stars, issue, fixed: ProxyClient drops tools and tool_choice from relayed sampling requests
- [vllm-project/vllm#56846](https://github.com/vllm-project/vllm/pull/56846) · 99.8k stars, PR, under review: [Bugfix][Tool Parser] Make pythonic tool parsers agree across streaming modes
- [qdrant/qdrant#10640](https://github.com/qdrant/qdrant/issues/10640) · 36.2k stars, issue, open: Fusion inside a prefetch is computed per shard, so its scores and score_threshold depend on shard_number
<!--END_ACTIVITY-->

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

## Selected work

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack3d-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/stack3d-light.svg">
  <img alt="Isometric stack: evals and guardrails on agents, agents on retrieval, retrieval on data and serving" src="assets/stack3d-light.svg" width="100%">
</picture>

**[Contextual bug detection](https://github.com/Kushal9889/Deep-Learning-for-Contextual-Bug-Detection-and-Automated-Fixes-in-Software-Systems)** · IEEE ICAICCIT 2024, first author
A transformer reads tokens and syntax; a graph network reads module dependencies; the two are concatenated and scored together. The combined model reached **91.4% accuracy** against 88.2% for the transformer alone. The graph branch scores lowest on its own at 85.7%, which is the point: structure without content cannot tell a correct function from a broken one.

**[Agentic portfolio](https://kushal-portfolio-223.netlify.app)** · [source](https://github.com/Kushal9889/kushal-portfolio-v2)
A LangGraph agent that answers questions about my work from a grounded fact file: BM25 fused with vector retrieval, answers streamed over SSE, **precision@1 0.86, MRR 0.93; 32 of 32 test questions passed at a 1.7 s median (October 2026)**. A facts gate fails the build when a corrected fact reappears, and 16 agent evals run 5 times before a release. Providers fail over in order, so an unset key degrades instead of erroring.

```mermaid
flowchart LR
  Q([question]) --> R[retrieve: BM25 + vector fusion]
  R --> A[LangGraph agent]
  A --> S([cited answer over SSE])
  F[(grounded fact file)] --> R
  E{{16 evals x 5 runs + facts gate}} -. blocks release .-> A
```

```mermaid
mindmap
  root((Kushal))
    Agents
      LangGraph
      14-tool enterprise agent
      MCP
      Claude Code harness
    Retrieval
      BM25 and vector fusion
      Cohere re-rank
      pgvector
    Evaluation
      LLM-as-a-judge
      16 evals x 5 runs
      P@1 0.86 and MRR 0.93
    Backend
      FastAPI
      Django REST Framework
      PostgreSQL and Redis
    Cloud
      Azure OpenAI and AI Search
      Docker and CI/CD
      AWS and GCP
    Upstream
      FastMCP PRs 5978 and 5980, merged
      vLLM PR 56846, open
      Deep Agents issue 4846
```

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

## Publications

**Deep Learning for Contextual Bug Detection and Automated Fixes in Software Systems**
ICAICCIT 2024, IEEE, pp. 624-629. First author. Transformer plus GNN: **91.4% accuracy** vs 88.2% for the transformer alone.
<a href="https://doi.org/10.1109/ICAICCIT64383.2024.10912101"><img alt="DOI 10.1109/ICAICCIT64383.2024.10912101" src="https://img.shields.io/badge/DOI-10.1109%2FICAICCIT64383.2024.10912101-blue?style=flat-square"></a> [IEEE Xplore](https://ieeexplore.ieee.org/document/10912101) · [repository](https://github.com/Kushal9889/Deep-Learning-for-Contextual-Bug-Detection-and-Automated-Fixes-in-Software-Systems)

**Cyber-Physical Systems and the Future of Urban Living**
IGI Global, 2024. Co-author.
<a href="https://doi.org/10.4018/979-8-3693-5728-6.ch005"><img alt="DOI 10.4018/979-8-3693-5728-6.ch005" src="https://img.shields.io/badge/DOI-10.4018%2F979--8--3693--5728--6.ch005-blue?style=flat-square"></a> [repository](https://github.com/Kushal9889/Cyber-Physical-Systems-and-the-Future-of-Urban-Living-Decision-Making-Challenges-and-Opportunities)

Both repositories carry a `CITATION.cff`, so GitHub's **Cite this repository** button returns the correct BibTeX rather than a citation for the code.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

## Certifications

<a href="https://www.credly.com/badges/c8f105aa-1815-40cc-85a1-e5a2ef20c920/public_url"><img alt="NVIDIA: Certified Professional: Agentic AI" src="https://img.shields.io/badge/NVIDIA-Certified%20Professional:%20Agentic%20AI-76b900?style=flat-square&logo=nvidia"></a>
<a href="https://www.credly.com/badges/54ca4478-339e-496c-a4c4-2ae6c4c339ca/public_url"><img alt="Anthropic: Claude Certified Developer" src="https://img.shields.io/badge/Anthropic-Claude%20Certified%20Developer-d97757?style=flat-square&logo=anthropic"></a>

**NVIDIA-Certified Professional: Agentic AI** (NCP-AAI, 2026) is a proctored vendor exam, verifiable on Credly. So is **Claude Certified Developer - Foundations** (Anthropic, 2026). Plus AWS Cloud Technical Essentials (2026), Google Cloud Fundamentals (2025), and three completed courses of IBM's RAG and Agentic AI programme, each individually verifiable.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

## Stack

<p><img alt="Python, TypeScript, PostgreSQL, FastAPI, Django, React, Next.js, Redis, Docker, Azure, AWS, GCP, GitHub Actions" src="https://skillicons.dev/icons?i=python,ts,postgres,fastapi,django,react,nextjs,redis,docker,azure,aws,gcp,githubactions&perline=13"></p>

| Area | Tools |
|---|---|
| Languages | Python, TypeScript, SQL |
| AI and LLM | LLM agents, Claude Code, RAG, LangGraph, LangChain, LLM-as-a-judge evals, hybrid search, re-ranking, tool calling, prompt engineering, guardrails, MCP (Model Context Protocol), LlamaIndex, NVIDIA NIM |
| Backend and data | FastAPI, Django REST Framework, PostgreSQL, pgvector, Redis, Cosmos DB, MySQL, React, Next.js |
| Cloud and DevOps | Azure (OpenAI, AI Search, Blob), Amazon Web Services (EC2, S3), GCP, Docker, CI/CD |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

## Where this breaks

Written because a profile that only lists strengths is not worth reading, and because these are the questions an interviewer asks anyway.

<details>
<summary><b>The paper's method needs data most teams do not have.</b></summary>

It depends on a large corpus of code annotated with bugs and their fixes, plus runtime metadata. Where that corpus is thin, accuracy degrades. Generalisation across languages is untested, and the paper says so.

</details>

<details>
<summary><b>My first Pydantic schemas at IMG Systems were too strict.</b></summary>

Documents that were merely unusual got rejected alongside genuinely malformed ones. I fixed it with fallback validators and logging on the rejection path, which turned silent data loss into a visible signal. That is the mistake I would tell you about unprompted.

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

## Contact

**kushal7887pd@gmail.com** · [LinkedIn](https://www.linkedin.com/in/kushal-gaddamwar) · [portfolio](https://kushal-portfolio-223.netlify.app) · San Jose, CA (open to relocation)

If you are working on multi-agent coordination or agent evaluation, I would rather compare notes than network.

<p align="right"><sub><a href="#top">back to top</a></sub></p>
