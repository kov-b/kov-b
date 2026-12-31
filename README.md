<picture><source media="(max-width: 600px)" srcset="images/hello-phone.svg"><img src="images/hello.svg" width="100%" alt="kov, AI engineer. I build AI that has to earn trust. Then I try to prove it wrong. How I work: understand the need first, build with Claude, break it on purpose, prove it with numbers, and again until it holds."></picture>

I turn "could AI do this for us?" into something people can open, try and check. I care less about the demo that works once than about the day it doesn't: who notices, why it happened, and whether it can happen again.

**Open them now**

- [**Governed News RAG**](https://governed-news-rag-rhlixkdzga-uw.a.run.app): an assistant that can keep a secret. 0 of 2,160 attempts reached a restricted file. It helped with 43 of 48 questions in people's own words; Claude played the people, and an AI judge scored the replies. [Check it yourself](https://governed-news-rag-rhlixkdzga-uw.a.run.app/#check) · [Code](https://github.com/kov-b/governed-news-rag)
- [**Graha Gati**](https://graha-gati.onrender.com/?example=1): an engine computes every fact of a birth chart, Claude explains it, and code compares the two. 61 of 72 replies were right, and 12 had something false in them, as read by fresh Claude sessions. [Code](https://github.com/kov-b/graha-gati)

## What I bring

<picture><source media="(max-width: 600px)" srcset="images/strengths-phone.svg"><img src="images/strengths.svg" width="100%" alt="Build: agents, tools, Skills and MCP servers on Claude, from the database to the browser. Live, not on slides. Doubt: when a score looks too good, I read the answers myself. Explain: the same result twice, once for the engineer, once for the person who decides. Own: from the first idea to the live site. When something breaks, it gets a test, a fix and an honest note."></picture>

## Five moments that say more than a list of skills

**I corrected my own page in public.** It said that a person had checked the AI's answers. It had been other AIs. I said so, and it was corrected the same day. Then I checked 30 of the test questions myself and [read 16 replies beside their sources](https://github.com/kov-b/governed-news-rag/blob/main/docs/EVALUATION.md#then-a-person-looked).

**I disagreed with the judge.** An AI judge had scored which replies were helpful. I [read 48 of them](https://github.com/kov-b/governed-news-rag/blob/main/docs/EVALUATION.md#and-what-does-a-person-say) without knowing which system had written them. It had praised 8 that didn't help me, so its scores now carry a warning.

**I advised against my own design.** I had built the careful, cheap version of Governed News RAG. Then it met visitors that Claude invented and played, and Claude with tools helped them more. I [changed my advice](https://github.com/kov-b/governed-news-rag/blob/main/docs/FIXED_STEPS_OR_TOOLS.md#can-you-have-both), and the app now has both ways: 43 helpful replies of 48 instead of 21.

**I asked for the cause, not for the next repair.** Test after test of Graha Gati found new mistakes, and each got its own repair. I said: find the root. None of that day's 119 mistakes was in a computed fact. Our own rules had forced Claude to quote and to hurry. Without them, [4 of 24 answers had something false instead of 12](https://github.com/kov-b/graha-gati/blob/main/docs/exams.md#why-every-second-answer-had-something-false-in-it). Fresh Claude sessions read them, without knowing that there were two versions.

**I asked once more.** Everything was reported as finished. I asked whether every page and every concept had been checked. The answer was no, and [three calculations](https://github.com/kov-b/graha-gati/blob/main/docs/decisions.md) had to be corrected (decisions 0194 and 0195).

## How I work with AI

AI coding agents write most of my code. My part is the goal, the rules, the choice between two good options, and the word "no". I don't accept "done" without evidence: a test that failed before, a number with its file, or an answer that I have read.

## Written for a customer

- [Fixed steps, or Claude with tools?](https://github.com/kov-b/governed-news-rag/blob/main/docs/FIXED_STEPS_OR_TOOLS.md) One page of advice, with the prices and what you give up.
- [For the person who decides](https://github.com/kov-b/governed-news-rag/blob/main/docs/FOR_DECISION_MAKERS.md), without technical words.
- [Questions for a first conversation](https://github.com/kov-b/governed-news-rag/blob/main/docs/PATTERNS.md#a-first-conversation-with-a-customer) about files that not everybody may read.
- [When Claude explains numbers from your own system](https://github.com/kov-b/graha-gati/blob/main/docs/for-your-own-data.md): when it fits, what it costs, how to begin and what it misses.

## What I'm looking for

Work where AI meets the people who depend on it: finding out what a team really needs, building the first version with them, and measuring honestly whether it helps.

## My tools

- **Claude:** API, Agent SDK, tool use, structured outputs, prompt caching, MCP servers, Agent Skills, Claude Code plugins
- **Evaluation:** test sets, blind reading, AI judges and their limits, planted faults, attacks, confidence intervals, release gates
- **Code:** Python, TypeScript, JavaScript, SQL
- **Around it:** FastAPI, PostgreSQL and vector search, Docker, Terraform, GitHub Actions, Google Cloud

## The work behind both

| Counted by scripts, 31 December 2026 | [Governed News RAG](https://github.com/kov-b/governed-news-rag/blob/main/docs/HOW_IT_WORKS.md#the-work-behind-it) | [Graha Gati](https://github.com/kov-b/graha-gati/blob/main/docs/how-it-is-checked.md#the-work-behind-it) |
|---|---:|---:|
| Automatic tests | 1,636 | 6,693 |
| Answers by Claude, kept as evidence | 4,868 | 1,923 |
| Repairs, each in a commit of its own | 71 | 48 |
| Tried, and what became of it | [8 trials](https://github.com/kov-b/governed-news-rag/blob/main/docs/HOW_IT_WORKS.md#what-was-tried-and-what-became-of-it) | [9 trials](https://github.com/kov-b/graha-gati/blob/main/docs/how-it-is-checked.md#what-was-tried-and-what-became-of-it) |

Both are open source, and both say what they can't do: [the news assistant](https://github.com/kov-b/governed-news-rag/blob/main/docs/EVALUATION.md#what-is-still-weak), [the chart](https://github.com/kov-b/graha-gati#results-and-what-they-dont-say).
