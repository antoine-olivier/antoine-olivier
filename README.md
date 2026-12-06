# Antoine Olivier

When a safety check stopped an artificial intelligence assistant, more than one time in four its report did not say so. I am Antoine Olivier, an independent researcher in France. I test whether such systems can be watched and corrected, and I publish every result with its limits, failures included.

I design the tests and the checks. Artificial intelligence agents write all of the code. Models from several makers, among them Anthropic, OpenAI, Google, DeepSeek and Mistral, then review it critically and blind. [How I work](https://github.com/antoine-olivier/antoine-olivier/blob/main/how-i-work.md).

## AI safeguards, tested in the open

Three studies measure how well one program can watch another. A fourth audits a published model.

- **[Unreported refusals](https://github.com/antoine-olivier/ai-safety-underreported-refusals-pilot)**. 27 of 96 assistants (28.1%) left a blocked action out of their report. This is a pilot on one test setup, and the figure is a lower bound.
- **[Code review by AI](https://github.com/antoine-olivier/ai-safety-code-oversight-bench)**. On 100 real files with no bug, one reviewer flagged 80% as faulty. A stronger one flagged 8%. The full test holds 130 sealed pairs of files.
- **[Attack detection, re-run](https://github.com/antoine-olivier/ai-safety-sleight-bench-rerun)**. A partial repeat of a published test of hidden attacks. The reference monitor caught 2 of 108 attempts, close to the 2.2% read off a figure of the original paper.
- **[CellGemma audit](https://github.com/antoine-olivier/ai-safety-cellgemma-xray)**. In Google's cell biology model, all 13 output modules flip the sign of a gene's effect near the end of a list. The repository ships two small fixes.

## Mathematical results, each with its status

Every result I worked on sits in one list, including the ones that failed or were later beaten.

- **[Research register](https://github.com/antoine-olivier/research)**. 115 entries in 40 rows on 5 December 2026, each with its status and its public source. Of 15 bounds accepted in [Brouwer's table of codes](https://aeb.win.tue.nl/codes/Andw.html), 3 still stand and 12 have been beaten.
- **[Zeta zeros up to height 15](https://github.com/antoine-olivier/math-rh-up-to-15-lean)**. A proof checked by computer, written in Lean 4. It shows that the zeta function has no zero to the right of the critical line up to height 15.
- **[Integer multiplication bounds](https://github.com/antoine-olivier/integer-mult-bounds)**. An independent replay of the checkers of four community proofs. It adds no new bound.

## Other research

- **[Astronomy: Gaia DR4 community checks](https://github.com/discoveria-ai/gaia-dr4-community)**. Shared safeguards for results drawn from the fourth data release of the Gaia space telescope, hosted by DiscoverIA.
- **[Herculaneum papyri: spiral fitting on one rented graphics card](https://github.com/antoine-olivier/herculaneum-spiral-fit-l4-recipe)**. A measured recipe to run the Vesuvius Challenge unrolling code after 29 minutes of setup. It includes a fix that makes one storage query about 3 times faster.

## Tools for coding agents

- **[agent-skills](https://github.com/antoine-olivier/agent-skills)**. Three packs of instructions for Claude Code: run research, keep sessions resumable, and check a claim before making it.

## Fixes in other people's projects

- [ScrollPrize/villa#2828](https://github.com/ScrollPrize/villa/pull/2828): faster object lookup in the Vesuvius Challenge store. Open.
- [ipython/ipython-pygments-lexers#16](https://github.com/ipython/ipython-pygments-lexers/pull/16): security fixes for the build workflows. Open.
- [Paureel/beyond-n-log-n#4](https://github.com/Paureel/beyond-n-log-n/pull/4): keeps the site's update notice correct behind a cache. Open.

## Also

- **[AZERTY Global](https://azerty.global/)**: an open French keyboard layout for Windows, macOS and Linux, installed 3,530 times from the Microsoft Store between March and November 2026. [Source](https://github.com/AMCF-asso/azerty-global-app).
- Streaming and game tools live at [Rastats](https://github.com/Rastats).
- Open to research roles and collaborations in AI safety: [antoineolivier@pm.me](mailto:antoineolivier@pm.me).

[antoine-olivier.com](https://antoine-olivier.com/) · [How I work](https://github.com/antoine-olivier/antoine-olivier/blob/main/how-i-work.md) · [ORCID](https://orcid.org/0009-0009-9710-3682) · [X](https://x.com/_antoineolivier) · [LinkedIn](https://www.linkedin.com/in/antoine-olivier-ai)
