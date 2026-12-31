<img src="images/banner.svg" width="100%" alt="kov. Claude writes, code checks. Two live apps on Claude, and the tests that say where they are wrong.">

I build agents on Claude, with AI coding agents, and test where they fail. Both apps below are live. Between them they use the Claude API, MCP servers, Agent Skills, Python and TypeScript, with an example on the Claude Agent SDK.

<a href="https://governed-news-rag-rhlixkdzga-uw.a.run.app"><img src="images/card-news.png" align="left" width="410" alt="Same question, two companies, one secret. Acme Corp gets 970 tonnes, Beta Bank gets Not enough evidence."></a>

### [Governed News RAG](https://github.com/kov-b/governed-news-rag)

An agent that answers from world news and private company files, with sources. The database decides who may read what, before Claude is asked.

**0 leaks in 2,160 attempts** to reach 60 restricted documents. Behind it: 50,997 real news events, 1,424 tests in Python and 53 in a browser, and 855 questions written to find where it fails.

It keeps nothing you type. The companies are invented.

[Try it](https://governed-news-rag-rhlixkdzga-uw.a.run.app) · [Check it in three steps](https://governed-news-rag-rhlixkdzga-uw.a.run.app/#check) · [Code](https://github.com/kov-b/governed-news-rag)

<br clear="left">

<a href="https://graha-gati.onrender.com"><img src="images/card-graha.png" align="left" width="410" alt="Your birth chart, explained. Claude explains it in plain words, and code checks what it says about the planets."></a>

### [Graha Gati](https://github.com/kov-b/graha-gati)

An assistant for Indian astrology. An astronomy engine computes every position, Claude writes the words, and code checks them.

**178 of 216 replies were right** in its last three exams, but 44 of those also said something false. Fresh Claude sessions graded them.

[Try it](https://graha-gati.onrender.com) · [Check it in three steps](https://graha-gati.onrender.com/check/) · [Code](https://github.com/kov-b/graha-gati)

<br clear="left">

### Written as for a customer

- [Fixed steps, or Claude with tools?](https://github.com/kov-b/governed-news-rag/blob/main/docs/FIXED_STEPS_OR_TOOLS.md) Both were measured, and it says when to choose which.
- [The project without technical words](https://github.com/kov-b/governed-news-rag/blob/main/docs/FOR_DECISION_MAKERS.md), for the person who decides.

### How I work

- **A number that got worse is published too.** Graha Gati's page once said 63 of 72. It was really 40. [The history](https://github.com/kov-b/graha-gati/blob/main/docs/exams.md)
- **A fault gets a failing test before it gets a fix.** [What was found, and what was done](https://github.com/kov-b/governed-news-rag/blob/main/docs/AUDIT.md)
- **The final test was taken once.** That is Governed News RAG's, and nothing was chosen with it. [How it was tested](https://github.com/kov-b/governed-news-rag#results)

I set the goals and the rules, and built both with AI coding agents.
