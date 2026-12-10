# TRUE 中文文档

本目录是 TRUE 公开文档的简体中文版本。TRUE 是一款本地优先的 Windows 桌面工作区，用于 ECG / HRV、呼吸、睡眠和饮水（舔水）分析。英文原文位于上层 `docs/` 目录；每篇中文文档也在标题旁给出对应的英文版本链接。

> **发布状态：TRUE 0.2.0 已发布。** 安装程序、minisign 签名、更新清单和校验和已上线[发布页面](https://github.com/BuTrue/TRUE/releases)。应用和更新界面已实现，但发布验收尚未完成：在已发布、已签名版本上的更新端到端测试、未签名或被篡改更新包的拒绝、覆盖安装/卸载时的数据保留，以及干净机器上的 LabChart `.adicht` 导入，均仍待完成。升级前请备份重要记录、项目和标注文件。详见[发布说明](release-notes.md)。

## 文档索引

| 中文文档 | 内容 | English |
|---|---|---|
| [快速入门](getting-started.md) | 安装 TRUE、打开第一个记录并运行基本分析。 | [Getting started](../getting-started.md) |
| [用户指南](user-guide.md) | 分析域、波形控制、设置、标注、项目和导出。 | [User guide](../user-guide.md) |
| [更新](updates.md) | 更新检查、签名、覆盖安装和备份指南。 | [Updates](../updates.md) |
| [故障排除](troubleshooting.md) | 常见错误、WebView2、ADInstruments SDK、ONNX Runtime、日志和导出问题。 | [Troubleshooting](../troubleshooting.md) |
| [数据与隐私](data-and-privacy.md) | 数据位置、伴生文件、项目、文件格式、备份和卸载行为。 | [Data and privacy](../data-and-privacy.md) |
| [常见问题](faq.md) | 常见问题和当前限制的简短回答。 | [FAQ](../faq.md) |
| [发布说明](release-notes.md) | 0.2.0 发布范围、待验证项和已知限制。 | [Release notes](../release-notes.md) |
| [安全与信任](security.md) | 本地处理、签名、校验和验证和漏洞报告。 | [Security and trust](../security.md) |

## 源代码状态

应用源码保持私有，不在本仓库发布，也不提供源码申请或分阶段开放计划。本仓库仅分发文档、安装器和更新元数据；0.2.0 安装器和更新元数据已在 Releases 页面发布。

## 模型

TRUE 自研的睡眠分期模型与叹息（sigh）集成模型已实现，并已按发布文档所述随包提供。SleepGPT 及其他可选模型仍在规划中，尚未集成。HRV R-peak ONNX 模型不包含在当前发布范围内；内置的 Hamilton–Tompkins R 峰检测器仍可使用。模型效果取决于数据和任务，本文档不对第三方模型作优劣断言。

## 性能

TRUE 的分析和模型推理在本机执行。应用提供可配置的 CPU 线程数、LOD 缓存、有界内存、任务取消、流式读取、元数据缓存和并行 LOD，用于在长时间记录和多通道数据下保持可用性。性能取决于记录规模、通道数和硬件；本文档不提供未经验证的加速倍率。

## 参与协作

维护者欢迎实验室和开发者反馈问题、讨论模型训练/适配或集成已有模型。请通过以下公开渠道联系 @BuTrue：

- GitHub：[https://github.com/BuTrue](https://github.com/BuTrue)
- Feature request 表单：[https://github.com/BuTrue/TRUE/issues/new/choose](https://github.com/BuTrue/TRUE/issues/new/choose)
- 公开邮箱：[BoolTrue@foxmail.com](mailto:BoolTrue@foxmail.com)

请以上述公开渠道为准。报告应用问题时请勿附上机密记录、个人数据、凭据、许可证文件或私有配置。

## 赞助支持

TRUE 的开发得到以下科研支持计划的赞助：

| [Qoder 科研支持计划](https://qoder.com/zh) | [StepThesis 阶跃科研助力计划](https://platform.stepfun.com/stepthesis) |
|---|---|
| <img src="../../assets/sponsors/qoder-research.png" alt="Qoder 科研支持计划" height="36"> | <img src="../../assets/sponsors/stepthesis.svg" alt="StepThesis 阶跃科研助力计划" height="36"> |
| 感谢其对 TRUE 持续开发的赞助支持。 | 感谢其对 TRUE 持续开发的赞助支持。 |

感谢两家赞助方对项目的支持。赞助不改变项目的所有权与决策，也不表示赞助方对 TRUE 的技术方案或输出作出背书。

## 相关链接

- [中文 README](../../README.zh-CN.md)
- [English README](../../README.md)
- [安全策略（英文）](../../SECURITY.md)
- [GitHub Releases](https://github.com/BuTrue/TRUE/releases)
- [问题跟踪](https://github.com/BuTrue/TRUE/issues)

TRUE 是面向研究和实验室数据的信号分析工作区。它报告计算结果，不提供自动诊断，也不替代临床判断。
