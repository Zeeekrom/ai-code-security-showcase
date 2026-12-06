# T1.1 · AI 代码安全指纹与脆弱性 Lab

[![English](https://img.shields.io/badge/English-9e9e9e?style=flat-square)](README.md) [![中文](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-1B5E20?style=flat-square)](README.zh-CN.md)

**在隔离沙盒里量化 AI 生成代码的安全漏洞、幻觉依赖与滥用路径**

## 想法

AI 编程工具能很快做出能跑的原型，但也容易稳定复现同一类安全隐患：不安全默认配置、缺少越权校验、编造不存在的依赖包名（Slopsquatting），以及缺少限流与提示词注入隔离。

这个专项在隔离 Docker 沙盒里从三个方向做对照：

1. **直出 vs 安全纠偏对照**：对同一组任务对比“AI 第 1 轮直出”与“多轮安全提示纠偏后”的代码在常见漏洞类别上的差异。
2. **依赖与供应链核验**：在安装前核验依赖包是否真实存在，拦截幻觉包名风险。
3. **滥用与韧性边界**：检验日志/监控管线里的提示词注入隔离，以及防额度失控的限流与扩容上限。

验证出的检查项会回流到 P 系列项目的安全加固清单，并对接 [T3](https://github.com/Zeeekrom/ai-verification-evaluation-showcase/blob/main/README.zh-CN.md) 的自动化预检规则。

## 状态

已立项。2026 年 12 月 4–5 日在私有仓库完成研究规格与沙盒设计；首轮基准对照跑分尚未启动，这里不公开源码与靶场细节。属于 T 系列：[T0 · 技术实验室](https://github.com/Zeeekrom/t0-tech-lab/blob/main/README.zh-CN.md)。

你要是碰到过同样的问题，我很想听听你当时卡在哪：[领英私信我](https://www.linkedin.com/in/evan-h-165976301/)，或发邮件到 [yuxianghuang2026@gmail.com](mailto:yuxianghuang2026@gmail.com)。

最后更新于 2026 年 12 月 6 日。这是个人的独立研究，和文中提到的厂商没有关系，也没有得到它们的认可。

© 2026 AI Code Security Lab，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，本仓库的内容不得复制、转载或改编，不得抓取、批量下载，也不得用来训练或评测 AI 模型。欢迎分享链接。条款由 AI 协助起草，未经律师审阅。
