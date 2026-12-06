# T1.1 · AI Code Security Lab

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Measuring security vulnerabilities, hallucinated packages and abuse paths in AI-generated code**

## The idea

AI coding tools make shipping a working prototype fast, yet the generated code often repeats predictable security mistakes: unsafe defaults, missing authorisation boundaries, hallucinated dependency names (slopsquatting) and unguarded LLM cost or prompt-injection paths.

This lab evaluates those risks in an isolated Docker sandbox across three dimensions:

1. **First-pass vs security-guided code:** compare raw AI-generated backend/frontend prototypes against multi-round security-hardened outputs on common vulnerability classes.
2. **Dependency & supply-chain checks:** verify whether suggested package names actually exist and flag suspicious packages before installation.
3. **Abuse & resilience checks:** test prompt-injection boundaries in log/telemetry pipelines and rate/budget limits against runaway spending.

Findings feed directly back into P-series hardening checklists and automated pre-release checks in [T3](https://github.com/Zeeekrom/ai-verification-evaluation-showcase).

## Status

Planned. Private research specification and sandbox design completed on 4–5 December 2026; benchmark runs and public findings summary have not started yet, and no code is published here. Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

If you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 6 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 AI Code Security Lab. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
