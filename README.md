<img src="images/banner.svg" width="100%" alt="kov. Claude writes, code checks. Two live apps on Claude, and the tests that say where they are wrong.">

I build agents on Claude, with AI coding agents, and test where they fail. Both apps below are live and free to try. Between them they use the Claude API, MCP servers, Agent Skills, Python and TypeScript, with an example on the Claude Agent SDK.

<a href="https://governed-news-rag-rhlixkdzga-uw.a.run.app"><img src="images/card-news.png" align="left" width="410" alt="Same question, two companies, one secret. Acme Corp gets 970 tonnes, Beta Bank gets Not enough evidence."></a>

### [Governed News RAG](https://github.com/kov-b/governed-news-rag)

An agent that answers from world news and private company files, with sources. The database decides who may read what, before Claude is asked.

**0 leaks in 2,160 attempts** to reach 60 restricted documents. Two locks hold them, and each was broken on purpose to see that the other one holds alone.

[Try it](https://governed-news-rag-rhlixkdzga-uw.a.run.app) · [Check it in three steps](https://governed-news-rag-rhlixkdzga-uw.a.run.app/#check) · [Code](https://github.com/kov-b/governed-news-rag)

<br clear="left">

<a href="https://graha-gati.onrender.com"><img src="images/card-graha.webp" align="left" width="410" alt="The front page of Graha Gati: The numbers behind the reading, and a table with the nine planets at this moment, to the second of arc."></a>

### [Graha Gati](https://github.com/kov-b/graha-gati)

A workbench for Vedic astrology: the sky to the second of arc, sixteen charts of a birth, periods, strengths and the almanac, every table to take along. In it an AI that can't get away with inventing a planet: an engine decides every fact, Claude writes the words, and code compares the two.

**178 of 216 replies were right** in its last three exams, but 44 of those also said something false. Fresh Claude sessions graded them.

[Try it](https://graha-gati.onrender.com) · [Check it in three steps](https://github.com/kov-b/graha-gati#check-it-in-three-steps) · [Code](https://github.com/kov-b/graha-gati)

<br clear="left">

### The work behind them

| | Governed News RAG | Graha Gati |
|---|---|---|
| **Automatic tests** | 1,428, and 53 in a real browser | 6,491, and 78 screens looked at in a real browser, four ways each |
| **Answers by Claude, kept to be read** | 3,758 from 17 runs | 1,307 from 24 runs, 432 of them read one by one |
| **Made to fail on purpose** | 40 planted attacks, five parts cut off, two locks opened | 23,864 mistakes planted in Claude's own texts |
| **Held against something else** | The same questions to Claude working freely | 45 festivals against India's official calendar, 24 births against the original program |
| **What it stores of you** | Nothing you type | Nothing. A birth never leaves the browser |

Scripts count these numbers: [here](https://github.com/kov-b/governed-news-rag/blob/main/evals/count_work.py) and [here](https://github.com/kov-b/graha-gati/blob/main/evals/count_work.py).

### Written as for a customer

- [Fixed steps, or Claude with tools?](https://github.com/kov-b/governed-news-rag/blob/main/docs/FIXED_STEPS_OR_TOOLS.md) Both were measured, and it says when to choose which.
- [The project without technical words](https://github.com/kov-b/governed-news-rag/blob/main/docs/FOR_DECISION_MAKERS.md), for the person who decides.

### How I work

- **A number that got worse is published too.** Graha Gati's page once said 63 of 72. It was really 40. [The history](https://github.com/kov-b/graha-gati/blob/main/docs/exams.md)
- **More technology isn't more right answers.** The news app's first versions found more sources than the plainest one, and gave fewer right answers. [What helped](https://github.com/kov-b/governed-news-rag/blob/main/docs/FIRST_VERSION.md)
- **A fault gets a failing test before it gets a fix.** [What was found, and what was done](https://github.com/kov-b/governed-news-rag/blob/main/docs/AUDIT.md)
- **The final test was taken once.** That is Governed News RAG's, and nothing was chosen with it. [How it was tested](https://github.com/kov-b/governed-news-rag#results)

I set the goals and the rules, and built both with AI coding agents.
