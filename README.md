<img src="images/banner.svg" width="100%" alt="kov. Claude writes, code checks. Two live apps on Claude, and the tests that say where they are wrong.">

<table>
<tr>
<td width="50%" valign="top">
<a href="https://governed-news-rag-rhlixkdzga-uw.a.run.app"><img src="images/card-news.png" alt="Same question, two companies, one secret. Acme Corp gets 970 tonnes, Beta Bank gets Not enough evidence."></a>

### [Governed News RAG](https://github.com/kov-b/governed-news-rag)

It answers from world news and private company files, with sources. The database decides who may read what, before Claude is asked.

**0 leaks in 2,160 attempts** to reach 60 restricted documents. The companies are invented.

[Try it](https://governed-news-rag-rhlixkdzga-uw.a.run.app) · [Code](https://github.com/kov-b/governed-news-rag)
</td>
<td width="50%" valign="top">
<a href="https://graha-gati.onrender.com"><img src="images/card-graha.png" alt="Your birth chart, explained. Claude explains it in plain words, and code checks what it says about the planets."></a>

### [Graha Gati](https://github.com/kov-b/graha-gati)

It explains a birth chart in the Indian tradition. An astronomy engine computes every position, Claude writes the words, and code checks them.

**178 of 216 replies were right** in its last three exams, and in 64 something was false. Fresh Claude sessions graded them.

[Try it](https://graha-gati.onrender.com) · [Code](https://github.com/kov-b/graha-gati)
</td>
</tr>
</table>

### How I work

- **A number that got worse is published too.** Graha Gati's page once said 63 of 72. It was really 40. [The history](https://github.com/kov-b/graha-gati/blob/main/docs/exams.md)
- **A fault gets a failing test before it gets a fix.** [What was found, and what was done](https://github.com/kov-b/governed-news-rag/blob/main/docs/AUDIT.md)
- **The final test was taken once.** That is Governed News RAG's, and nothing was chosen with it. [How it was tested](https://github.com/kov-b/governed-news-rag#results)

I set the goals and the rules, and built both with AI coding agents.
