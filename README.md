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

Findings feed directly back into P-series hardening checklists and automated verification rules in [T3](https://github.com/Zeeekrom/ai-verification-evaluation-showcase).

## Status

Planned. Private research specification and sandbox design completed on 4–5 December 2026; benchmark runs and public findings summary have not started yet, and no code is published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 6 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 AI Code Security Lab. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
