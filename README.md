# Antoine Olivier

I check whether results that AI systems and their builders announce are actually true.

## Featured: Counterproof, auditing DeepMind and OpenAI's 2026 Lean math

**[Counterproof](https://github.com/antoine-olivier/counterproof)** (`v2.0.0`, 13 December 2026) audits the two largest 2026 repositories of AI-formalized math: DeepMind's `formal-papers-2026` at `704d409` and OpenAI's `openai/math` at `0a7d702`.

- **DeepMind `formal-papers-2026`.** Across 4,829 indexed 2026 papers, I checked all 148 flagged papers in six full arXiv fields plus 7 pilot papers. Exactly 10 of 148 flags are lexical scraper errors, 71 of 138 real flags are major errata, and 0 are false refutations. In a blind audit of 40 unflagged `Verified` papers checked against Lean code, 4 hide missed errata including `2607.11781`, and 2 carry AI summary errors contradicting faithful code.
- **OpenAI `openai/math`.** Scanning 211,642 Lean files totaling 38,069,145 lines found 0 real `sorry`, `admit`, `axiom`, `unsafe`, or `native_decide` tokens inside `OAI/`. Local replays with Lean 4.34.1 and Rust `nanoda_bin 0.4.19` passed all 39 built proofs up to 199,697 lines, with 0 kernel failures. That includes `ClassicalABC`, `EffectiveABC`, `HeckeArtin`, `ExtendedRiemannHypothesis`, `NavierStokesVelocity` proving its `sorry` dead, and `F382-2 Price.Global`. Across 456 challenges, 19 of 35 small dual-kernel passes weaken claims, including 7 high-severity drops confirmed blind.
- **One-command offline replay.** Blind Anthropic Claude reviews covered 156 unique pairs plus 40 unflagged papers, with live source adjudication by GPT-6.2 Astra. The suite replays all 168 deterministic witnesses across 163 papers offline in under two minutes, with zero network or model calls:

```bash
git clone https://github.com/antoine-olivier/counterproof
cd counterproof
pip install -r requirements.txt
python reproduce.py   # 168/168 witnesses PASS; 39/39 built NanoDa receipts verified
```

## AlphaEvolve: a false disproof passes a Google DeepMind checker

AlphaEvolve is a Google DeepMind system that searches for new mathematical results. Each problem in [its public repository](https://github.com/google-deepmind/alphaevolve_repository_of_problems) comes with a checker that scores a candidate answer. When a checker gives a high score to a wrong answer, a search system can report a discovery that is false.

Crouzeix's conjecture says that a certain ratio is at most 2. A proven theorem already caps it at 1 + √2, about 2.41. DeepMind's notes say AlphaEvolve never got past 2 on this problem.

Yet the checker gives a score of 1,000,001 to a simple 10 by 10 diagonal matrix whose true score is 1. I measured it on DeepMind's unchanged code on 11 December 2026.

My [pull request #39](https://github.com/google-deepmind/alphaevolve_repository_of_problems/pull/39) fixes this defect and four others across six checkers. One of the five builds on [an issue](https://github.com/google-deepmind/alphaevolve_repository_of_problems/issues/22) that another contributor opened.

The pull request is open and DeepMind has not reviewed it yet. Its tests replay the difference in under a minute, with Python, NumPy, SciPy, Numba and pytest:

```bash
git clone -b fix/numerical-verifiers-p10-p14-p19-p20-p21-p25 https://github.com/antoine-olivier/alphaevolve_repository_of_problems
cd alphaevolve_repository_of_problems
git checkout 8f44745 -- experiments && python -m pytest -q tests/test_numerical_verifiers.py   # DeepMind's checkers: 5 failed, 6 passed
git checkout HEAD -- experiments && python -m pytest -q tests/test_numerical_verifiers.py      # with the fix: 11 passed
```

## Other checks

- **[HARDMath2 benchmark](https://doi.org/10.5281/zenodo.24975631)**. I checked all 211 problems of this applied mathematics benchmark, the first 120 before reading its answer key. On the 189 problems I could judge, 32 published answers are wrong: 16.9%, with a 95% interval of 11.9% to 23.1%. 91 standalone scripts replay the checks.
- **Accepted by outside maintainers.** [Henry Cohn's stealth table](https://cohn.mit.edu/stealth) at MIT cites three of my configurations. [Andries Brouwer's table](https://aeb.win.tue.nl/codes/Andw.html) of code bounds accepted 15 of my codes, and two still hold the record on 11 December 2026. The OEIS editors approved two new terms of [A277203](https://oeis.org/A277203).

I am an independent researcher from France. I am looking for a research role on an AI oversight or evaluations team, or for funding to keep doing this work independently: [antoineolivier@pm.me](mailto:antoineolivier@pm.me).

I design the protocols, threat models, and verification checks. AI agents write the implementation code under mandatory disclosure. Models from Anthropic, OpenAI, Google, DeepSeek, and Mistral then review it blind; see [How I work](https://github.com/antoine-olivier/antoine-olivier/blob/main/how-i-work.md). My ORCID is [0009-0009-9710-3682](https://orcid.org/0009-0009-9710-3682).

## AI safety and oversight audits

Four open studies test whether AI monitors and models behave as claimed.

- **[Code review by AI](https://github.com/antoine-olivier/ai-safety-code-oversight-bench)**. On 100 real Python files with no bug, a weak reviewer flagged 80% as faulty. A stronger one flagged 8%. The full benchmark holds 130 sealed pairs and 3,120 blind reviews.
- **[Exfiltration firewall](https://github.com/antoine-olivier/smuggle-graph)**, a causal provenance firewall packaged for UK AISI Inspect and ControlArena. On each of two sealed tracks, it blocked all 60 attack cases and passed all 60 benign tasks. A trajectory monitor at its frozen threshold caught 0 of the 50 compositional attacks. On 40 adaptive attacks, it blocked 16, or 31 in a budgeted mode that fails 4 of 40 benign tasks.
- **[CellGemma audit](https://github.com/antoine-olivier/ai-safety-cellgemma-xray)**. Google's open cell biology model flips the sign of a gene's effect near the end of a list. Another user reported it on Hugging Face. I confirmed it independently in all 13 output decoders and wrote two Apache-2.0 patches.
- **[Unreported refusals](https://github.com/antoine-olivier/ai-safety-underreported-refusals-pilot)**. In a pilot on one test harness, 27 of 96 blocked coding assistants left a refused action out of their final report. This figure is a lower bound.

## Formal proofs and pre-registered audits

- **[Formal duals in dimensions 18, 28, and 30](https://hexagonmath.org/2611.00626v1)**. Explicit formal duals for Bierbrauer-Edel packings proving formal isoduality. Cited in three rows of [Henry Cohn's stealth table](https://cohn.mit.edu/stealth) on 11 December 2026.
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
- **[Research register](https://github.com/antoine-olivier/research)**. One public CC BY 4.0 index of every result I worked on, including failed runs, errata, and superseded bounds. Two of 15 constant-weight code bounds still stand in [Brouwer's table](https://aeb.win.tue.nl/codes/Andw.html) on 11 December 2026.

## AZERTY Global

I have worked on the French keyboard since 2017. I built [AZERTY Global](https://azerty.global/) because the AZERTY that ships with Windows has severe flaws for writing French and other languages. AZERTY Global is free and open source, for Windows, macOS and Linux.

It adds what French lacks: capital accented letters, French quotation marks, œ and the em dash. It moves the programming symbols and fixes aberrations of the traditional AZERTY. It also covers Spanish, Italian, Portuguese and 152 African languages in the Latin alphabet, such as Wolof, Bambara and Lingala.

It had 3,530 installs from the Microsoft Store on 23 November 2026. The AMCF, a French non-profit, publishes it and helps schools and administrations deploy it for free. [Source code](https://github.com/AMCF-asso/azerty-global-app).

## Also

- Streaming and game tools live at [Rastats](https://github.com/Rastats).

[antoine-olivier.com](https://antoine-olivier.com/) · [How I work](https://github.com/antoine-olivier/antoine-olivier/blob/main/how-i-work.md) · [ORCID 0009-0009-9710-3682](https://orcid.org/0009-0009-9710-3682) · [X](https://x.com/_antoineolivier) · [LinkedIn](https://www.linkedin.com/in/antoine-olivier-ai)
