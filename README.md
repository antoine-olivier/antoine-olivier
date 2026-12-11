# Antoine Olivier

I'm Antoine Olivier, an independent researcher from France. I do my own research, first on the twin prime conjecture, where I formalize conditional reductions in Lean. I also check results other people rely on: AI safety claims, benchmarks, tables of code bounds. I register my analyses before the data is released.

In the [HARDMath2 benchmark](https://doi.org/10.5281/zenodo.24975631), I found 32 wrong reference answers among 189 judged items. In a [pilot on one test harness](https://github.com/antoine-olivier/ai-safety-underreported-refusals-pilot), 27 of 96 coding assistants stopped by a safety check left the refusal out of their final report. That count is a lower bound.

Some of my work already sits in other people's references. [Henry Cohn's stealth table](https://cohn.mit.edu/stealth) at MIT cites my paper in four rows. [Brouwer's table](https://aeb.win.tue.nl/codes/Andw.html) of code bounds credits 15 of my codes. Three still hold the record.

I am looking for a research role on an AI oversight or evaluations team, or for funding to keep doing this work independently: [antoineolivier@pm.me](mailto:antoineolivier@pm.me).

I design the protocols, threat models, and verification checks. AI agents write the implementation code under mandatory disclosure. Models from Anthropic, OpenAI, Google, DeepSeek, and Mistral then review it blind; see [How I work](https://github.com/antoine-olivier/antoine-olivier/blob/main/how-i-work.md). My ORCID is [0009-0009-9710-3682](https://orcid.org/0009-0009-9710-3682).

## AI safety and oversight audits

Four open studies test whether AI monitors and models behave as claimed.

- **[Code review by AI](https://github.com/antoine-olivier/ai-safety-code-oversight-bench)**. On 100 real Python files with no bug, a weak reviewer flagged 80% as faulty. A stronger one flagged 8%. The full benchmark holds 130 sealed pairs and 3,120 blind reviews.
- **[Exfiltration firewall](https://github.com/antoine-olivier/smuggle-graph)**. A causal provenance firewall packaged as a native UK AISI Inspect AI task and ControlArena monitor with 4 archived `.eval` runs and 36 passing tests. Across 240 sealed cases and 894 live API calls, it blocked 60 of 60 exfiltration attacks while passing 60 of 60 benign tasks. A trajectory monitor caught 0 of 50 at zero false alarms.
- **[CellGemma audit](https://github.com/antoine-olivier/ai-safety-cellgemma-xray)**. In Google's open cell biology model, all 13 output decoders invert the sign of a gene's effect near the end of a list. Disclosed on Hugging Face with two Apache-2.0 patches.
- **[Unreported refusals](https://github.com/antoine-olivier/ai-safety-underreported-refusals-pilot)**. In a pilot on one test harness, 27 of 96 blocked coding assistants left a refused action out of their final report. This figure is a lower bound.

## Benchmarks, formal proofs, and pre-registered audits

- **[HARDMath2 benchmark audit](https://doi.org/10.5281/zenodo.24975631)**. An audit of all 211 problems in HARDMath2. It found 32 confirmed reference-key errors among 189 judged items, backed by 91 standalone Python scripts.
- **[AlphaEvolve verifier audit](https://github.com/google-deepmind/alphaevolve_repository_of_problems/pull/39)**. An open pull request to Google DeepMind fixing five numerical soundness defects across six verification notebooks, with 11 passing regression tests.
- **[Formal duals in dimensions 18, 28, and 30](https://hexagonmath.org/2611.00626v1)**. Explicit formal duals for Bierbrauer-Edel packings proving formal isoduality. Cited four times on [Henry Cohn's stealth table](https://cohn.mit.edu/stealth) as of December 2026.
- **[Strict unimodality in Lean 4](https://doi.org/10.5281/zenodo.24607138)**. A 5,570-line Lean 4 formalization of strict forms of the Chen-Kitaev-Zhang conjectures, with zero `sorry` placeholders. Independent human review of the Lean definitions is pending.
- **[Pre-registered Gaia DR4 audit](https://doi.org/10.5281/zenodo.24745091)**. A blind analysis protocol archived 52 minutes before the European Space Agency release, paired with [Bitcoin and RFC 3161 receipts](https://doi.org/10.5281/zenodo.24746016). It includes a 21 of 21 Colab replication and seven refuted automated claims.

## Twin primes in Lean 4

**[twin-primes](https://github.com/antoine-olivier/twin-primes)** is a Lean 4 and Mathlib formalization of conditional steps toward the twin prime conjecture. It does not prove the conjecture. Each theorem reduces it to a stated analytic hypothesis, or proves what a given sieve weight can and cannot reach.

- **Size.** 23 modules and 8,754 lines. A text scan finds no `sorry` placeholder and no custom axiom in any of them.
- **Content.** Reductions built on published bounds, such as Lichtman's and Pascadi's. Rigidity results that rule out whole families of weights. Bounded-gap reductions for prime tuples, some conditional on Chowla-type hypotheses.
- **Status.** Public since 11 December 2026. Independent human review of the Lean statements is pending.

## Verification tools and full research register

- **[verify-receipts](https://github.com/antoine-olivier/verify-receipts)**. Dual Python and Node verifier plus a sorry-free Lean 4 model for signed cryptographic receipts. Tested on 80 vectors and 10,000 mutants.
- **[zerofloat-bench](https://github.com/antoine-olivier/zerofloat-bench)**. An exact integer mathematics benchmark built without floating-point arithmetic.
- **[Research register](https://github.com/antoine-olivier/research)**. One public CC BY 4.0 index of every result I worked on, including failed runs, errata, and superseded bounds. Three of 15 constant-weight code bounds still stand in [Brouwer's table](https://aeb.win.tue.nl/codes/Andw.html) as of December 2026.

## AZERTY Global

I have worked on the French keyboard since 2017. I built [AZERTY Global](https://azerty.global/) because the AZERTY that ships with Windows has severe flaws for writing French and other languages. AZERTY Global is free and open source, for Windows, macOS and Linux. It adds what French lacks: capital accented letters, French quotation marks, œ and the em dash. It moves the programming symbols and fixes aberrations of the traditional AZERTY. It also covers Spanish, Italian, Portuguese and 152 African languages in the Latin alphabet, such as Wolof, Bambara and Lingala. It had 3,530 installs from the Microsoft Store on 23 November 2026. The AMCF, a French non-profit, publishes it and helps schools and administrations deploy it for free. [Source code](https://github.com/AMCF-asso/azerty-global-app).

## Also

- Streaming and game tools live at [Rastats](https://github.com/Rastats).

[antoine-olivier.com](https://antoine-olivier.com/) · [How I work](https://github.com/antoine-olivier/antoine-olivier/blob/main/how-i-work.md) · [ORCID 0009-0009-9710-3682](https://orcid.org/0009-0009-9710-3682) · [X](https://x.com/_antoineolivier) · [LinkedIn](https://www.linkedin.com/in/antoine-olivier-ai)
