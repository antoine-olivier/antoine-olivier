# Antoine Olivier

I'm Antoine Olivier, an independent researcher in France. I check results other people rely on: AI safety claims, benchmarks, tables of code bounds. I also formalize proofs in Lean and register my analyses before the data is released.

In the [HARDMath2 benchmark](https://doi.org/10.5281/zenodo.24975631), I found 32 wrong reference answers among 189 judged items. In a [pilot on one test harness](https://github.com/antoine-olivier/ai-safety-underreported-refusals-pilot), 27 of 96 coding assistants stopped by a safety check left the refusal out of their final report. That count is a lower bound.

Some of my work already sits in other people's references. [Henry Cohn's stealth table](https://cohn.mit.edu/stealth) at MIT cites my paper in four rows. [Brouwer's table](https://aeb.win.tue.nl/codes/Andw.html) of code bounds credits 15 of my codes. Three still hold the record.

I have worked on the French keyboard since 2017. I built [AZERTY Global](https://azerty.global/) because the AZERTY that ships with Windows has severe flaws for writing French. It is free and open source, for Windows, macOS and Linux. It adds capital accented letters, French quotation marks, œ, the em dash and programming symbols to the layout, and changes little else. It had 3,530 installs from the Microsoft Store on 23 November 2026. The AMCF, a French non-profit, publishes it and helps schools and administrations deploy it for free. [Source code](https://github.com/AMCF-asso/azerty-global-app).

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

## Verification tools and full research register

- **[verify-receipts](https://github.com/antoine-olivier/verify-receipts)**. Dual Python and Node verifier plus a sorry-free Lean 4 model for signed cryptographic receipts. Tested on 80 vectors and 10,000 mutants.
- **[zerofloat-bench](https://github.com/antoine-olivier/zerofloat-bench)**. An exact integer mathematics benchmark built without floating-point arithmetic.
- **[Research register](https://github.com/antoine-olivier/research)**. One public CC BY 4.0 index of every result I worked on, including failed runs, errata, and superseded bounds. Three of 15 constant-weight code bounds still stand in [Brouwer's table](https://aeb.win.tue.nl/codes/Andw.html) as of December 2026.

## Open fixes in other people's projects

- [UKGovernmentBEIS/control-arena#1024](https://github.com/UKGovernmentBEIS/control-arena/pull/1024): adds 60-second timeouts to 12 BashArena checker calls and detaches listener streams. All 5 CI checks pass. Open.
- [google-deepmind/formal-conjectures#9986](https://github.com/google-deepmind/formal-conjectures/pull/9986): excludes 0 from `A` in `Erdos429.erdos_429` to close a positive-integer loophole. Builds cleanly with `lake --wfail`. Open.
- [google-deepmind/alphaevolve_repository_of_problems#39](https://github.com/google-deepmind/alphaevolve_repository_of_problems/pull/39): five numerical soundness fixes across six verification notebooks. Open.
- [ScrollPrize/villa#2828](https://github.com/ScrollPrize/villa/pull/2828): faster shard lookup in the Vesuvius Challenge object store. Open.
- [Paureel/beyond-n-log-n#4](https://github.com/Paureel/beyond-n-log-n/pull/4): keeps the site update notice accurate behind a cache. Open.

## Also

- Streaming and game tools live at [Rastats](https://github.com/Rastats).

[antoine-olivier.com](https://antoine-olivier.com/) · [How I work](https://github.com/antoine-olivier/antoine-olivier/blob/main/how-i-work.md) · [ORCID 0009-0009-9710-3682](https://orcid.org/0009-0009-9710-3682) · [X](https://x.com/_antoineolivier) · [LinkedIn](https://www.linkedin.com/in/antoine-olivier-ai)
