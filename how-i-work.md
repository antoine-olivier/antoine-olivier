# How I work

I design the questions, the protocols, the benchmarks and the checks. Artificial intelligence agents write all of the code and run the experiments under my direction. I am responsible for every published claim. No AI system is an author.

## Verification layers

Not every project uses every check. Each study repository says exactly which checks ran and what remains unverified. So does the [research](https://github.com/antoine-olivier/research) list.

- **Protocols fixed in advance, sealed test sets.** Benchmark files and analysis rules are frozen and hashed before any model runs. Any later redo is declared explicitly.
- **Exact or interval arithmetic.** Mathematical bounds are verified in exact integer, exact rational or interval arithmetic. Floating-point rounding is never the proof.
- **Independent checkers and replay scripts.** A separate program or a public replay script computes the counts and bounds again from raw data. Another model family often writes that program.
- **Hostile review across makers.** A fresh reviewer from another model family tries to break the claims, the scopes and the numbers before publication. The review is critical and blind.

## Where results go

- **AI safety and control.** Public repositories hold the protocols, the sealed test sets, the raw score logs and the replay scripts. Test sets are anonymized or synthetic. See `ai-safety-code-oversight-bench`, `ai-safety-underreported-refusals-pilot`, `ai-safety-sleight-bench-rerun` and `ai-safety-cellgemma-xray`.
- **Mathematics and reference tables.** Results go directly to the people who keep the reference tables, and are archived on Zenodo. These include Andries Brouwer's table, Henry Cohn's spherical-codes and stealth tables, the OEIS and catalog maintainers.
- **One list for everything.** Every entry is tracked in [research](https://github.com/antoine-olivier/research), including superseded bounds and negative findings.

## Tools

- **Coding agents.** Claude Code, Google Antigravity and Codex, under deterministic guards that run as hooks.
- **Local inference.** Ollama, PyTorch and Transformers on a consumer graphics card, an RTX 3070 with 8 GB of memory. Colab machines run the evaluations of open-weights monitors.
- **Verification across makers.** Models from Anthropic, OpenAI, Google, DeepSeek and Mistral serve as blind coders, second checkers and hostile reviewers. Each repository states which families ran on that study.

[Back to the profile](https://github.com/antoine-olivier)
