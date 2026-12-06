# T1.1 · AI 代码安全指纹与脆弱性 Lab

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**防止 AI 编程智能体输出趋同的代码风格与架构导致批量漏洞利用，并整合反人物画像（Anti-Profiling）与沙盒安全核验**

## 想法

AI 编程智能体让做出可运行原型变得很快，但也带来两个关联的隐患：

1. **代码风格与架构趋同风险**：不同项目用 AI 生成的 Web 脚手架、后端架构和接口写法往往高度相似。一旦大量项目共享同一套可预测的结构与默认漏洞（如缺少越权边界、特定框架误用、幻觉依赖包名 Slopsquatting、缺少限流与日志注入隔离），攻击者也能借助 AI 大规模反推架构并批量利用。
2. **反人物画像（Anti-Profiling）防线**：整合原独立 `AntiProfiling` 研究要点——除了代码本身的结构指纹，还检查多处公开信息、仓库依赖习惯与文档线索是否会被 AI 拼接拼出完整画像与攻击面，辅以不可信外部输入隔离与溯源标记（陷阱条目 / canary token）。

这个专项在隔离 Docker 沙盒里围绕三个方向展开实验：

1. **趋同架构与直出对照**：对比“AI 第 1 轮直出”与“多轮防趋同/安全约束纠偏后”在代码结构相似度、可预测缺陷及常见漏洞上的差异。
2. **反人物画像与不可信输入隔离**：自查公开仓库暴露面与关联线索，验证外部仓库/日志进入智能体上下文时的提示词注入隔离与幻觉依赖包拦截。
3. **滥用与额度边界**：检验自动扩容计费失控（Denial of Wallet）的限流与超时护栏。

验证出的检查项会回流到 P 系列项目的安全与防画像自检清单，并对接 [T3](https://github.com/Zeeekrom/ai-verification-evaluation-showcase/blob/main/README.zh-CN.md) 的审核与检测规则。

## 状态

已立项。2026 年 12 月 4–5 日在私有仓库完成研究规格与沙盒设计；首轮基准对照跑分尚未启动，这里不公开源码与靶场细节。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

你要是碰到过同样的问题，我很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 6 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 AI Code Security Lab，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
