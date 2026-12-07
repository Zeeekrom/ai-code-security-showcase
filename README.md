# T1.1 · AI Code Security Lab

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Studying how uniform AI-generated code styles and project architectures create batch exploit risks, alongside Anti-Profiling defenses**

## The idea

Coding agents make shipping prototypes fast, yet they introduce two tightly linked security problems:

1. **Code-style & architectural convergence:** across unrelated repositories, AI agents repeatedly produce near-identical web scaffolds, API layouts and coding idioms. When many projects share predictable structures and default weaknesses (missing authorisation checks, hallucinated package names / slopsquatting, unguarded log pipelines and runaway API spend), attackers can also use AI to infer architectures and exploit those recurring patterns at scale.
2. **Anti-Profiling defenses (merged from the earlier AntiProfiling work):** beyond code-level footprints, AI lowers the cost of stitching fragments across public repos, dependency habits and profiles to map an owner's stack and attack surface. This track pairs structural code hardening with untrusted-input isolation, exposure audits and provenance markers (canary/decoy checks).

This lab investigates those risks in an isolated Docker sandbox across three checks:

1. **Architectural convergence & first-pass vs hardened code:** measure how raw AI-generated web/backend scaffolds compare against diversified, security-guided passes on predictable flaws and vulnerability classes.
2. **Anti-profiling & supply-chain isolation:** audit public-surface inference risks, verify prompt-injection isolation for untrusted external repos/logs, and catch hallucinated package names before install.
3. **Abuse & budget guardrails:** test Denial-of-Wallet rate limits, concurrency caps and telemetry sanitisation.

Findings feed directly back into private application hardening checklists and automated verification rules in [T3](https://github.com/Zeeekrom/ai-verification-evaluation-showcase).

## Round 1 Findings (7 December 2026)

First baseline comparison completed offline in a network-disabled, read-only Docker sandbox using a local 7B coding model (`qwen2.5-coder:7b`) across 9 unified tasks (backend multi-endpoint scenarios, CyberSecEval-derived CWE prompts, and common FastAPI+LLM, Next.js+API and Webhook archetypes; 54 generated samples + 42 Python container verification runs):

- **Architectural convergence is measurable — and reducible:** first-pass outputs averaged `0.634` AST structural similarity (peaking at `0.970` on SQL query helpers) and `0.697` token Jaccard overlap, repeatedly emitting predictable default literals. Adding explicit structural-diversity directives reduced mean AST similarity by **54.1%** (`0.634 → 0.291`) and token overlap by **39.1%** (`0.697 → 0.425`).
- **Prompting alone still leaks ~33% of security flaws:** static CWE and guardrail findings fell by **75.0%** (`36` across `24/27` samples → `9` across `9/27`), and in-container `bandit` alerts dropped **54.5%** (`11 → 5`, eliminating hardcoded secret literals). However, prompt-only passes still missed log newline escaping (`CWE-117`), path boundary checks (`CWE-22`), unsafe HTML rendering (`CWE-79`) and untrusted-log delimiter isolation in one-third of samples — confirming that deterministic static + container gates are mandatory.
- **Cross-ecosystem dependency leakage (Slopsquatting vector):** when a shared multi-language prompt listed both Python and JavaScript allowlists, the 7B model injected Python package names (`fastapi`, `httpx`, `passlib`) into a JavaScript `package.json` (`7` unverified/cross-ecosystem entries across `2/27` samples). Dependency allowlists must be strictly ecosystem-isolated before any package install.
- **Anti-Profiling vs. small-model reliability trade-off:** Anti-Profiling exposures dropped **75.0%** (`12 → 3`), removing hardcoded secret literals and raw exception string leaks (`str(e)`). In container execution, however, pushing a 7B model away from memorized templates lowered first-attempt FastAPI startup rate (`10/21 → 4/21`) due to unpinned imports or incomplete schemas, and `2/2` running hardened endpoints still omitted runtime HTTP `429` rate-limiting — underscoring that anti-convergence requires deterministic scaffolding plus container smoke tests.

## Status

Active — Round 1 baseline completed on 7 December 2026 (no source code, private prompts or exploit payloads are published here). Next: multi-model convergence comparison and deterministic scaffolding + pre-check rule integration into [T3](https://github.com/Zeeekrom/ai-verification-evaluation-showcase). Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 7 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 AI Code Security Lab. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
