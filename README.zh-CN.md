# T1.1 · AI 代码安全指纹与脆弱性 Lab

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**防止 AI 编程智能体输出趋同的代码风格与架构导致批量漏洞利用，并整合反人物画像（Anti-Profiling）与沙盒安全核验**

> [!IMPORTANT]
> **受邀资料室：这个项目的完整介绍。** 有本页没放的设计说明、结构图、数据和关键代码。第一次来请先申请，获批的邮箱才收得到登录验证码。
>
> [![申请查看](https://img.shields.io/badge/%E7%94%B3%E8%AF%B7%E6%9F%A5%E7%9C%8B-f0b44c?style=for-the-badge)](https://invite.evanh.dev/zh/request/) [![已获批准？登录 →](https://img.shields.io/badge/%E5%B7%B2%E8%8E%B7%E6%89%B9%E5%87%86%EF%BC%9F%E7%99%BB%E5%BD%95%20%E2%86%92-2d5aa0?style=for-the-badge)](https://invite.evanh.dev/zh/t1-1/)

## 想法

AI 编程智能体让做出可运行原型变得很快，但也带来两个关联的隐患：

1. **代码风格与架构趋同风险**：不同项目用 AI 生成的 Web 脚手架、后端架构和接口写法往往高度相似。一旦大量项目共享同一套可预测的结构与默认漏洞（如缺少越权边界、特定框架误用、幻觉依赖包名 Slopsquatting、缺少限流与日志注入隔离），攻击者也能借助 AI 大规模反推架构并批量利用。
2. **反人物画像（Anti-Profiling）防线**：整合原独立 `AntiProfiling` 研究要点——除了代码本身的结构指纹，还检查多处公开信息、仓库依赖习惯与文档线索是否会被 AI 拼接拼出完整画像与攻击面。

这个专项在隔离 Docker 沙盒里围绕三个方向展开实验：趋同架构、反人物画像与供应链隔离、滥用与额度边界。

验证出的检查项会回流到私有的安全自检清单和 [T3](https://github.com/Zeeekrom/ai-verification-evaluation-showcase/blob/main/README.zh-CN.md)。

## 首轮实验进展（2026 年 12 月 7 日）

已完成首轮本地隔离对照实验：在隔离的 Docker 沙盒中，用本地 7B 编码模型跑了 9 类任务，完成 **54 份代码采样** 与 **42 份容器内实跑验证**，核心观察如下：

- **代码与架构趋同可量化且可压低**：AI 第 1 轮直出产物的平均 AST 结构相似度达 `0.634`、Token 重合度达 `0.697`；纠偏后分别下降 **54.1%**（`0.634 → 0.291`）和 **39.1%**（`0.697 → 0.425`）。
- **仅靠提示词仍有约 33% 漏洞穿透**：静态告警下降 **75.0%**（`36 → 9`），容器内 `bandit` 告警下降 **54.5%**（`11 → 5`），但仍有约三分之一样本漏网，说明**必须由确定性的静态门禁与容器检查兜底**。
- **跨生态依赖幻觉（Slopsquatting 新风险点）**：模型在 `2/27` 份样本中把 Python 包名混写进 JavaScript `package.json`。`7` 处未核验包里，`5` 处是 Python 包名，另 `2` 处是真实存在、但不在白名单里的 npm 包。
- **反画像暴露与小模型可用性权衡**：反人物画像暴露面下降 **75.0%**（`12 → 3`），但迫使 7B 模型跳出固定模板后，首次容器启动率由 `10/21` 降至 `4/21`。

## 支线：这段话是哪个模型写的？（Kaggle 比赛，2026 年 12 月）

这是一次限时的学习支线：参加了数据科学竞赛平台 [Kaggle](https://www.kaggle.com) 上的公开机器学习比赛 [Name That LLM](https://www.kaggle.com/competitions/name-that-llm)，为了学习，不冲名次。题目是：给一段一百词左右的回答，判断它出自 18 个聊天模型里的哪一个，按 balanced accuracy 计分。这是本 Lab 问题的文字版：不同 AI 的输出趋同时，还分不分得出来？

- **各家指纹深浅不一**：用普通的文本分类器按厂家看，Google 的模型 94% 能认对；但 GLM 有 44% 被认成 Claude，Qwen 有 45%、Kimi 有 37% 被认成 GPT。好几家写得很像，和本 Lab 在代码里量到的趋同是同一回事。
- **文风特征有用，减去题目本身也有用**：加入约 180 个文风特征，交叉验证从 `0.315` 升到 `0.359`；再按话题把回答分组（不用标签），减去题目本身带来的部分，在留出的题目上到约 `0.41`。
- **诚实的数字更低**：隐藏测试集里每道题只有少数几段回答，“减去题目”这一步就不起作用了。按每题约 2 段模拟，约 `0.345`，所以第一次提交预计在 `0.34–0.37`。这个预测是提交之前写下的。第一次提交在公开榜上得 `0.343`（2026 年 12 月 14 日），落在预测范围内，比官方入门 notebook（`0.322`）高 `0.021`。这个差距不大：同一份代码重复提交，分数也会差 0.01 左右。
- **榜首差在哪**：[公开榜](https://www.kaggle.com/competitions/name-that-llm/leaderboard)第一是 `0.842`，最好的公开 notebook 约 `0.73`。完整拆读了其中一份：最强的信号是让开放权重的模型自己给文字打分（似然），再加上微调过的大模型分类器和几条排版硬规则。闭源模型只能靠写法认，开放权重的模型还能用它自己的概率认，代码指纹也是这样分的。

本仓库不放代码和 notebook：比赛规则规定，比赛期间代码只能在 Kaggle 上公开。更完整的总结和 notebook 等比赛 2027 年 1 月 14 日结束后再放。

## 状态

进行中——已完成 2026 年 12 月 7 日首轮基准对照与 Docker 沙盒验证（本仓库不公开源码、提示词配方与具体利用载荷）。下一步：对比更多模型，并把结果并入 [T3](https://github.com/Zeeekrom/ai-verification-evaluation-showcase/blob/main/README.zh-CN.md)。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

方法细节和逐样本结果可约看；你要是碰到过同样的问题，也很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 15 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 AI Code Security Lab，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
