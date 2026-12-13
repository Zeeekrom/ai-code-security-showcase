# T1.1 · AI Code Security Lab

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Studying how uniform AI-generated code styles and project architectures create batch exploit risks, alongside Anti-Profiling defenses**

## The idea

Coding agents make shipping prototypes fast, yet they introduce two tightly linked security problems:

1. **Code-style & architectural convergence:** across unrelated repositories, AI agents repeatedly produce near-identical web scaffolds, API layouts and coding idioms. When many projects share predictable structures and default weaknesses (missing authorisation checks, hallucinated package names / slopsquatting, unguarded log pipelines and runaway API spend), attackers can also use AI to infer architectures and exploit those recurring patterns at scale.
2. **Anti-Profiling defenses (merged from the earlier AntiProfiling work):** beyond code-level footprints, AI lowers the cost of stitching fragments across public repos, dependency habits and profiles to map an owner's stack and attack surface.

This lab investigates those risks in an isolated Docker sandbox across three checks: architectural convergence, anti-profiling and supply-chain isolation, and abuse and budget guardrails.

Findings feed back into private hardening checklists and [T3](https://github.com/Zeeekrom/ai-verification-evaluation-showcase).

## Round 1 Findings (7 December 2026)

First baseline comparison completed offline in an isolated Docker sandbox using a local 7B coding model across 9 tasks (54 generated samples, 42 container verification runs):

- **Architectural convergence is measurable — and reducible:** first-pass outputs averaged `0.634` AST structural similarity and `0.697` token overlap; a guided pass reduced these by **54.1%** (`0.634 → 0.291`) and **39.1%** (`0.697 → 0.425`).
- **Prompting alone still leaks ~33% of security flaws:** static findings fell by **75.0%** (`36 → 9`) and in-container `bandit` alerts by **54.5%** (`11 → 5`), yet one-third of samples still had flaws, so deterministic static and container gates are mandatory.
- **Cross-ecosystem dependency leakage (Slopsquatting vector):** in `2/27` samples the model put Python package names into a JavaScript `package.json` (`7` unverified entries).
- **Anti-Profiling vs. small-model reliability trade-off:** Anti-Profiling exposures dropped **75.0%** (`12 → 3`), but pushing a 7B model away from memorized templates lowered the first-attempt startup rate (`10/21 → 4/21`).

## Status

Active — Round 1 baseline completed on 7 December 2026 (no source code, private prompts or exploit payloads are published here). Next: compare more models and feed the results into [T3](https://github.com/Zeeekrom/ai-verification-evaluation-showcase). Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

Method details and per-sample results are available on request, and if you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 13 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 AI Code Security Lab. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
