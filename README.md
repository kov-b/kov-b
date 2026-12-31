<picture><source media="(max-width: 600px)" srcset="images/hello-phone.svg"><img src="images/hello.svg" width="100%" alt="kov, AI engineer. I build AI that has to earn trust. Then I try to prove it wrong. How I work: understand the need first, build with Claude, break it on purpose, prove it with numbers, and again until it holds."></picture>

I turn "could AI do this for us?" into something people can open, try and check. I care less about the demo that works once than about the day it doesn't: who notices, why it happened, and whether it can happen again.

## What I bring

<picture><source media="(max-width: 600px)" srcset="images/strengths-phone.svg"><img src="images/strengths.svg" width="100%" alt="Build: agents, tools, Skills and MCP servers on Claude, from the database to the browser. Live, not on slides. Doubt: when a score looks too good, I read the answers myself. Explain: the same result twice, once for the engineer, once for the person who decides. Own: from the first idea to the live site. When something breaks, it gets a test, a fix and an honest note."></picture>

## Five moments that say more than a list of skills

**I corrected my own page in public.** It said that a person had checked the AI's answers. It had been other AIs. I said so, it was corrected the same day, and then I did the checking myself.

**I disagreed with the judge.** An AI judge had scored which replies were helpful. I read 48 of them without knowing which system had written them. It had praised 9 that didn't help me, so its scores now carry a warning.

**I advise against my own design.** I had built the careful, cheap version. Then the numbers showed that people were helped more by the other one. The recommendation on the page says so.

**I asked for the cause, not for the next repair.** Test after test of the astrology app found new mistakes, and each got its own repair. I said: find the root. Every computed fact had been right. Our own rules had forced the AI to quote and to hurry. Without them, 4 of 24 answers had something false instead of 12, [read blind](https://github.com/kov-b/graha-gati/blob/main/docs/exams.md#why-every-second-answer-had-something-false-in-it).

**I asked once more.** Everything was reported as finished. I asked whether every page and every concept had been checked. The answer was no, and three calculations had to be corrected.

## How I work with AI

AI coding agents write most of my code. My part is the goal, the rules, the choice between two good options, and the word "no". I don't accept "done" without evidence: a test that failed before, a number with its file, or an answer that I have read.

## My tools

- **Claude:** API and SDKs, tool use, structured outputs, prompt caching, MCP servers, Agent Skills, Claude Code plugins
- **Evaluation:** test sets, blind reading, AI judges and their limits, planted faults, attacks, confidence intervals, release gates
- **Code:** Python, TypeScript, JavaScript, SQL
- **Around it:** FastAPI, PostgreSQL and vector search, Docker, Terraform, GitHub Actions, Google Cloud

## What I'm looking for

Work where AI meets the people who depend on it: finding out what a team really needs, building the first version with them, and measuring honestly whether it helps.

## See for yourself

| Counted by scripts, 31 December 2026 | [Governed News RAG](https://github.com/kov-b/governed-news-rag/blob/main/docs/HOW_IT_WORKS.md#the-work-behind-it) | [Graha Gati](https://github.com/kov-b/graha-gati/blob/main/docs/how-it-is-checked.md#the-work-behind-it) |
|---|---:|---:|
| Automatic tests | 1,632 | 6,684 |
| Answers by Claude, kept as evidence | 4,784 | 1,899 |
| Repairs, each in a commit of its own | 71 | 48 |
| Tried, and what became of it | [7 trials](https://github.com/kov-b/governed-news-rag/blob/main/docs/HOW_IT_WORKS.md#what-was-tried-and-what-became-of-it) | [9 trials](https://github.com/kov-b/graha-gati/blob/main/docs/how-it-is-checked.md#what-was-tried-and-what-became-of-it) |

[**Governed News RAG**](https://github.com/kov-b/governed-news-rag), an assistant that can keep a secret, and [**Graha Gati**](https://github.com/kov-b/graha-gati), where an engine knows, Claude explains and code checks. Both are live, open source, and say openly what they can't do.
