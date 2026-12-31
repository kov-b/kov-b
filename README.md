<img src="images/banner.svg" width="100%" alt="kov, AI engineer. Agents on Claude, retrieval that keeps secrets, and evaluations that show where it fails.">

I build AI applications on Claude, from the database to the browser: agents with tools, search that respects who may read what, and evaluations that show where a system fails. Both projects below are live and open source. I set the goals and the rules, and work with AI coding agents.

<picture><source media="(max-width: 600px)" srcset="images/numbers-phone.svg"><img src="images/numbers.svg" width="100%" alt="2 live applications. 7,919 automatic tests. 5,065 saved replies by Claude. 0 leaks in 2,160 attempts."></picture>

## Projects

<a href="https://governed-news-rag-rhlixkdzga-uw.a.run.app"><img src="images/card-news.webp" align="left" width="410" alt="The live demo: the same question asked by two companies. Acme Corp gets 970 tonnes with its source, Beta Bank gets Not enough evidence."></a>

### [Governed News RAG](https://github.com/kov-b/governed-news-rag)

Answers with sources from world news and private files. The database decides who may read what.

**0 leaks in 2,160 attempts** to reach 60 restricted documents.

[Live demo](https://governed-news-rag-rhlixkdzga-uw.a.run.app) · [Code](https://github.com/kov-b/governed-news-rag) · [Results](https://github.com/kov-b/governed-news-rag#results)<br><sub>Python · Claude · MCP · LangGraph · PostgreSQL · Cloud Run</sub>

<br clear="left">

<a href="https://graha-gati.onrender.com"><img src="images/card-graha.webp" align="left" width="410" alt="The front page of Graha Gati: The numbers behind the reading, and a table with the nine planets at this moment."></a>

### [Graha Gati](https://github.com/kov-b/graha-gati)

Vedic astrology with an AI in it: an engine decides every fact, Claude writes, code checks.

**178 of 216 replies right** in the last three exams. 44 of those also said something false.

[Live site](https://graha-gati.onrender.com) · [Code](https://github.com/kov-b/graha-gati) · [Results](https://github.com/kov-b/graha-gati#results-and-what-they-dont-say)<br><sub>TypeScript · WebGL · Python · Claude · MCP · Docker</sub>

<br clear="left">

## Skills, and the code that shows them

| Area | Where to see it |
|---|---|
| **Agents** | [Agent loop with tools and self-correction](https://github.com/kov-b/graha-gati/blob/main/api/src/astroforge_api/ai/provider.py), [MCP server](https://github.com/kov-b/governed-news-rag/tree/main/src/gdelt_intel/mcp_server), [Agent Skill](https://github.com/kov-b/governed-news-rag/blob/main/skills/gdelt-event-research/SKILL.md), [Claude Agent SDK](https://github.com/kov-b/governed-news-rag/tree/main/examples/agent_sdk) |
| **Retrieval** | [Search by meaning, by words and by record number, with reranking](https://github.com/kov-b/governed-news-rag/tree/main/src/gdelt_intel/retrieval), on PostgreSQL with pgvector |
| **Evaluation** | [Confidence intervals and paired tests](https://github.com/kov-b/governed-news-rag/blob/main/evals/stats.py), [a release gate](https://github.com/kov-b/graha-gati/blob/main/evals/gate.py), [an agent that finds faults in evaluations](https://github.com/kov-b/graha-gati/tree/main/exam-auditor) |
| **Security** | [Row-level security](https://github.com/kov-b/governed-news-rag/blob/main/db/migrations/0001_init.sql), [19 rules, each with its test](https://github.com/kov-b/governed-news-rag/blob/main/SECURITY.md), [each lock broken on purpose](https://github.com/kov-b/governed-news-rag/blob/main/SECURITY.md#each-lock-broken-on-purpose) |
| **Backend** | Typed, asynchronous Python with FastAPI, Pydantic, PostgreSQL and Redis. [What happens when a part fails](https://github.com/kov-b/governed-news-rag/blob/main/docs/FIRST_VERSION.md#and-todays-version) |
| **Frontend** | [TypeScript and WebGL without a framework](https://github.com/kov-b/graha-gati/tree/main/web/src), [checked for accessibility in a real browser](https://github.com/kov-b/graha-gati/blob/main/web/scripts/screens.mjs) |
| **Delivery** | [GitHub Actions](https://github.com/kov-b/governed-news-rag/blob/main/.github/workflows/ci.yml), Docker, Google Cloud Run, [Terraform](https://github.com/kov-b/governed-news-rag/tree/main/infra), [a runbook](https://github.com/kov-b/governed-news-rag/blob/main/docs/RUNBOOK.md) |

## How I work

- **Read the wrong answers first.** The news app's first versions found more sources than the plainest one and gave fewer right answers. [What helped](https://github.com/kov-b/governed-news-rag/blob/main/docs/FIRST_VERSION.md)
- **Publish the number that got worse.** Graha Gati's page once said 63 of 72. It was really 40. [The history](https://github.com/kov-b/graha-gati/blob/main/docs/exams.md)
- **A fault gets a failing test before it gets a fix.** [What was found, and what was done](https://github.com/kov-b/governed-news-rag/blob/main/docs/AUDIT.md)

## Written as for a customer

- [Fixed steps, or Claude with tools?](https://github.com/kov-b/governed-news-rag/blob/main/docs/FIXED_STEPS_OR_TOOLS.md) A recommendation on one page, from measurements of both
- [The project without technical words](https://github.com/kov-b/governed-news-rag/blob/main/docs/FOR_DECISION_MAKERS.md), for the person who decides
- [What was learned, to copy](https://github.com/kov-b/graha-gati/blob/main/docs/lessons.md), for teams that build on a language model
