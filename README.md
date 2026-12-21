# T1.1 · AI Code Security Lab

[![English](https://img.shields.io/badge/English-1B5E20?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-9e9e9e?style=flat-square)](README.zh-CN.md)

**Studying how uniform AI-generated code styles and project architectures create batch exploit risks, alongside Anti-Profiling defenses**. **Research**: round 1 done in an offline sandbox with one small local model; not a product.

| | |
|---|---|
| **Problem** | Ask AI for the same kind of program and it tends to write the same structure with the same default weaknesses. If thousands of projects share them, an attacker can also use AI to hunt the same hole in bulk. |
| **What I built** | An offline test bench: AI writes the same 9 small jobs many times (54 samples, a local 7B coding model, two ways of prompting), and every sample is checked for how alike the code is, which security flaws it has and which unverified packages it names. It builds on two open-source security benchmarks (BaxBench and Meta's PurpleLlama, both MIT); I added the sameness measure, a re-check inside a container, and my own rules. |
| **Key choice** | Everything runs in a container with no network, on a local model and made-up samples, never against a live service. Flaws are caught by automatic static and container checks, not by asking the model to be careful, because prompting alone still left flaws. |
| **Results** | Round 1, 54 samples: asking for a different structure plus security rules cut the similarity between samples of one task from 0.634 to 0.291 and my rules' alerts from 36 to 9, yet at least 15 of 27 samples still had a flaw (corrected on 20 December; it said 9). A side study on Kaggle (which model wrote this text?) scored 0.343 on the public leaderboard, against 0.322 for the official starter notebook. |
| **My part, AI's part** | AI coding agents wrote the code (Antigravity for round 1, Claude Code for the Kaggle side study). I set the spec and the rules, decided how each result is checked, and accepted or rejected every change. Here, the checks are fixed rules and a re-run in a container, not the model's own opinion. |
| **What went wrong, and limits** | In the Kaggle side study my local score of about 0.41 was too high, because the real test has only a few answers per question. Simulating that gave about 0.345, and I wrote down 0.34–0.37 before submitting. In round 1 my own rules only looked for keywords, so they passed 6 samples that do have a flaw; a second read of the code found them. Limits: round 1 tested one small local model on 9 tasks; a second model has not been run. |
| **Tools** | Python · Docker · Ollama (qwen2.5-coder:7b) · bandit · Kaggle |

> [!IMPORTANT]
> **Want the full project materials?** Design notes, diagrams, data and selected code. If you have my résumé, click “Project notes” in it to read them; or leave your email and I'll open them for you.
>
> [![Ask for the materials](https://img.shields.io/badge/Ask%20for%20the%20materials-f0b44c?style=for-the-badge)](https://invite.evanh.dev/request/) [![Already have access? Sign in →](https://img.shields.io/badge/Already%20have%20access%3F%20Sign%20in%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/t1-1/)

## The idea

Coding agents make shipping prototypes fast, yet they introduce two tightly linked security problems:

1. **Code-style & architectural convergence:** across unrelated repositories, AI agents repeatedly produce near-identical web scaffolds, API layouts and coding idioms. When many projects share predictable structures and default weaknesses (missing authorisation checks, hallucinated package names / slopsquatting, unguarded log pipelines and runaway API spend), attackers can also use AI to infer architectures and exploit those recurring patterns at scale.
2. **Anti-Profiling defenses (merged from the earlier AntiProfiling work):** beyond code-level footprints, AI lowers the cost of stitching fragments across public repos, dependency habits and profiles to map an owner's stack and attack surface.

This lab investigates those risks in an isolated Docker sandbox across three checks: architectural convergence, anti-profiling and supply-chain isolation, and abuse and budget guardrails.

Findings feed back into private hardening checklists and [T3](https://github.com/Zeeekrom/ai-verification-evaluation-showcase).

## Round 1 Findings (7 December 2026)

First baseline comparison completed offline in an isolated Docker sandbox using a local 7B coding model across 9 tasks (54 generated samples, 42 container verification runs):

- **Architectural convergence is measurable — and reducible:** first-pass outputs averaged `0.634` AST structural similarity and `0.697` token overlap; a guided pass reduced these by **54.1%** (`0.634 → 0.291`) and **39.1%** (`0.697 → 0.425`).
- **Prompting alone still left a flaw in at least 55.6% of samples (`15/27`):** my rules' alerts fell by **75.0%** (`36 → 9`) and in-container `bandit` alerts by **54.5%** (`11 → 5`), but fewer alerts did not mean that many fewer flaws. So automatic checks are needed before a merge, and keyword rules alone are not enough.
  - **Corrected on 20 December 2026.** This page used to say about 33% (`9/27`). My rules only checked whether words such as `403` or `signature` appeared in the code, not whether the check worked. A second read of the code, done with AI, found 6 more flawed samples: 3 admin endpoints that never properly check that the caller is an admin, 1 webhook signature anyone could forge, and 2 SQL queries built by joining strings. Not every sample the rules passed has been read again, so the real number may be higher.
- **Cross-ecosystem dependency leakage (Slopsquatting vector):** in `2/27` samples the model put Python package names into a JavaScript `package.json`. Of the `7` unverified entries, `5` were Python package names and `2` were a real npm package that was not on the allow-list.
- **Anti-Profiling vs. small-model reliability trade-off:** Anti-Profiling exposures dropped **75.0%** (`12 → 3`), but pushing a 7B model away from memorized templates lowered the first-attempt startup rate (`10/21 → 4/21`).

## Side study: which model wrote this? (Kaggle competition, December 2026)

A time-boxed side study in [Name That LLM](https://www.kaggle.com/competitions/name-that-llm), an open machine-learning competition on [Kaggle](https://www.kaggle.com), the data-science competition platform; I took part to learn, not to chase a top place. Given a short answer of about 100 words, name which of 18 chat models wrote it; scored by balanced accuracy. It is the text-side version of this lab's question: when different AI models converge on the same style, can you still tell them apart?

- **Vendor fingerprints are uneven:** with a plain text classifier, Google's models were placed at the right vendor 94% of the time, but 44% of GLM answers were taken for Claude, and 45% of Qwen and 37% of Kimi answers for GPT. Several vendors write alike, the same convergence this lab measures in code.
- **Style features help, and so does subtracting the question:** about 180 writing-style features lifted cross-validated balanced accuracy from `0.315` to `0.359`; grouping answers by topic (no labels needed) and subtracting what the question itself contributes reached about `0.41` on held-out questions.
- **The honest number is lower:** in the hidden test set each question has only a few answers, and the question-subtraction step stops helping. Simulating about 2 answers per question gives about `0.345`, so the first leaderboard submission is expected at `0.34–0.37`. This prediction was written down before submitting. The first submission scored `0.343` on the public leaderboard (14 December 2026), inside the predicted range and `0.021` above the official starter notebook (`0.322`). That margin is small: the same code resubmitted can move by about `0.01`.
- **Where the top entries differ:** the [public leaderboard](https://www.kaggle.com/competitions/name-that-llm/leaderboard) top is `0.842` and the best public notebooks score about `0.73`. Reading one in full, its strongest signal is letting an open-weight model score the text itself (likelihood), plus fine-tuned large-model classifiers and a few hard typographic rules. Closed models can only be recognised by their style; open-weight models can also be recognised by their own probabilities. Code fingerprints split the same way.

No code or notebook is published here: while the competition runs, its rules only allow sharing code on Kaggle. A fuller write-up and the notebook will follow after the competition closes on 14 January 2027.

## Status

Active — Round 1 baseline completed on 7 December 2026 (no source code, private prompts or exploit payloads are published here). Next: compare more models and feed the results into [T3](https://github.com/Zeeekrom/ai-verification-evaluation-showcase). Part of the T series: [T0 · Technology Lab](https://github.com/Zeeekrom/t0-tech-lab).

Method details and per-sample results are available on request, and if you have run into the same problem, I would like to hear where you got stuck: [message me on LinkedIn](https://www.linkedin.com/in/evan-h-165976301/) or email [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com).

Last updated 20 December 2026. An independent personal study, not affiliated with or endorsed by any vendor named here.

© 2026 AI Code Security Lab. All rights reserved; see [LICENSE](LICENSE). Without written permission, nothing in this repository may be copied, republished or adapted. It may not be scraped, bulk-downloaded or used to train or evaluate AI models. Sharing links is welcome. The terms were drafted with AI assistance and have not been reviewed by a lawyer.
