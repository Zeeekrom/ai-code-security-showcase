# T1.1 · AI 代码安全指纹与脆弱性 Lab

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**防止 AI 编程智能体输出趋同的代码风格与架构导致批量漏洞利用，并整合反人物画像（Anti-Profiling）与沙盒安全核验**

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
- **跨生态依赖幻觉（Slopsquatting 新风险点）**：模型在 `2/27` 份样本中把 Python 包名混写进 JavaScript `package.json`（共 `7` 处未核验包）。
- **反画像暴露与小模型可用性权衡**：反人物画像暴露面下降 **75.0%**（`12 → 3`），但迫使 7B 模型跳出固定模板后，首次容器启动率由 `10/21` 降至 `4/21`。

## 状态

进行中——已完成 2026 年 12 月 7 日首轮基准对照与 Docker 沙盒验证（本仓库不公开源码、提示词配方与具体利用载荷）。下一步：对比更多模型，并把结果并入 [T3](https://github.com/Zeeekrom/ai-verification-evaluation-showcase/blob/main/README.zh-CN.md)。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

方法细节和逐样本结果可约看；你要是碰到过同样的问题，也很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 13 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 AI Code Security Lab，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
