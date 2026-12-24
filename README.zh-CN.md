<p align="center">
  <img src="assets/true-icon.png" alt="TRUE 图标" width="88">
</p>

<h1 align="center">TRUE</h1>

<p align="center">
  <strong>心电 HRV · 呼吸 · 睡眠 · 饮水（舔水）</strong><br>
  本地优先的 Windows 生理信号波形查看与分析桌面软件
</p>

<p align="center">
  <a href="https://github.com/BuTrue/TRUE/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/BuTrue/TRUE?label=release&color=16A34A&style=flat-square"></a>
  <img alt="平台" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20x64-0078D6?style=flat-square">
  <img alt="本地处理" src="https://img.shields.io/badge/data-local--only-0E7490?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/BuTrue/TRUE/releases/latest"><strong>下载 Windows 安装包</strong></a>
  &nbsp;·&nbsp;
  <a href="https://gitee.com/MeRanSeTi/TRUE/releases">Gitee</a>
  &nbsp;·&nbsp;
  <a href="#核心功能">核心功能</a>
  &nbsp;·&nbsp;
  <a href="#支持格式">支持格式</a>
  &nbsp;·&nbsp;
  <a href="#快速上手">快速上手</a>
  &nbsp;·&nbsp;
  <a href="#使用文档">使用文档</a>
</p>

<p align="center">
  <strong>简体中文</strong> | <a href="README.md">English</a>
</p>

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshots/workspace-dark.png">
  <img src="assets/screenshots/workspace-light.png" alt="TRUE 多通道波形工作区" width="100%">
</picture>

TRUE 将多通道波形查看、检测与模型分析、手动标注和结果导出整合在一个桌面软件中。所有数据都在你的电脑上本地处理：无需注册账户、不上传原始信号、无遥测上报。

> 本仓库是 TRUE 的公开发布页，用于分发 Windows 安装包、更新元数据、界面截图与用户文档。软件源代码与模型训练数据不在此公开。

<a id="核心功能"></a>
## 核心功能

| 分析域 | 主要能力 |
| --- | --- |
| **心电 / HRV** | 多通道心电波形查看、R 峰检测与手动峰/噪声编辑、时域与频域 HRV、非线性指标、阶段与长程分析、报告与逐搏导出 |
| **呼吸** | 呼吸事件检测与逐呼吸指标、伴随工作簿行为标注、频谱与信号质量视图、叹气/暂停/嗅探复核、裁剪与导出 |
| **睡眠** | 手动分期与自定义行为标签/快捷键、阈值分期与 ONNX 模型分期、EEG/EMG 频谱视图、睡眠分期图、时段统计/连续段一键复制到 Excel、与 DB3 人工评分一致性统计 |
| **饮水（舔水）** | 舔水事件检测、爆发与微结构指标、单瓶/双瓶分析、多饮水通道角色、Laser 开/关对比、舔水栅格图与分组统计 |

四个分析域共享统一的交互流程：

- **一致的界面与工具** — 统一菜单、侧栏、波形缩放/平移、基线校正、标记与标注框、批量目录处理与导出队列。
- **`.sl` 项目文件** — 将原始记录、通道角色、视图状态、模型选择与标注打包管理，随时恢复完整分析现场。
- **本地模型推理** — 内置 ONNX Runtime 与领域模型离线运行；心电 R 峰分析也支持用户自行提供兼容的 ONNX 模型。

<a id="支持格式"></a>
## 支持格式

| 输入格式 | 说明 |
| --- | --- |
| LabChart `.adicht` | 支持多片段记录与各通道不同采样率，适用于心电、睡眠、呼吸与饮水实验 |
| `.edf`、`.bdf`（EDF+） | 睡眠多导睡眠图与其他多通道生理记录（16 位 EDF、24 位 BDF） |
| emka `.mkt` | 呼吸记录 |
| `.txt`、`.csv`、`.tsv`、`.dat` | 分隔文本波形（优先 UTF-8，兼容 GBK，支持时间列自动识别采样率） |
| `.npy` | 一维 NumPy 数组（默认按 1000 Hz 处理并提示；其他采样率建议使用带采样率信息的格式） |
| `.sl` | TRUE 项目文件（引用源记录路径） |
| 伴随 `.db3`、`.xlsx`、`.deepsleep` | SleepSign 评分、行为/睡眠工作簿、DeepSleep 标注文件 |

## 系统要求

- **操作系统：** Windows 10 或 Windows 11（64 位 x64）
- **运行环境：** Microsoft Edge WebView2 Runtime（Windows 11 默认自带；缺失时安装程序会自动下载）
- **内存与硬盘：** 请为记录文件与本地缓存预留充足空间；超长多通道记录采用有界驻留窗口加载，界面会明确显示当前已加载的时间范围

## 安装

1. 打开 [**GitHub 发布页**](https://github.com/BuTrue/TRUE/releases/latest) 或 [**Gitee 发布页**](https://gitee.com/MeRanSeTi/TRUE/releases)，下载 `TRUE_<版本>_x64-setup.exe`。两个都是官方通道，提供相同的已签名安装程序与签名；可从任一发布页手动下载。
2. *（可选）* 使用发布资产中的 `SHA256SUMS.txt` 校验安装包完整性：
   ```powershell
   Get-FileHash .\TRUE_<版本>_x64-setup.exe -Algorithm SHA256
   ```
3. 运行安装程序。默认安装到当前用户目录 `%LOCALAPPDATA%\Programs\TRUE`，无需管理员权限。
4. 从开始菜单启动 **TRUE**。

如果 Windows SmartScreen 提示“未知发布者”，请先确认安装包来自本仓库并核对 SHA-256 校验值后再继续，切勿全局关闭 SmartScreen。

<a id="快速上手"></a>
## 快速上手

1. **打开记录**：点击 **文件 → 打开记录…**（`Ctrl+O`）、将文件拖入窗口，或从「最近打开」选择。
2. **选择分析域与通道**：睡眠、心电等工作流会提示指定 EEG / EMG 或心电通道；最近打开的睡眠记录会自动沿用上次的通道选择。
3. **运行分析**：点击侧栏「运行分析」或按 `F5`；也可以直接在波形与睡眠分期图上手动标注。
4. **保存与导出**：使用 `.sl` 项目文件保存完整会话，将指标、时段表和图表导出为 Excel 或图片。

软件界面默认为**简体中文**。如需部分英文界面，可在 **设置 → 常规 → 语言** 中切换（部分分析面板仍为中文）。

## 隐私说明

- 所有信号处理、睡眠分期和模型推理均在**本机离线**完成。
- 不上传原始记录、标注或分析结果，不包含任何用户行为分析或遥测模块。
- 联网仅用于从官方 GitHub 或 Gitee 更新通道检查/下载版本更新（在 **设置 → 更新** 中配置；默认 **auto** 优先 Gitee，下载失败时可切换另一官方通道），以及在缺失时从微软下载 WebView2 运行时。更新检查不会发送记录、标注、项目、设置、日志或本地文件名。
- 缓存位置与项目文件细节见[数据与隐私说明](docs/zh-CN/data-and-privacy.md)。

<a id="使用文档"></a>
## 使用文档

| 文档 | 内容 |
| --- | --- |
| [快速入门](docs/zh-CN/getting-started.md) | 安装、打开第一条记录、完成首次分析 |
| [用户指南](docs/zh-CN/user-guide.md) | 四个分析域完整操作说明、设置与快捷键 |
| [常见问题](docs/zh-CN/faq.md) | 常见疑问解答 |
| [故障排除](docs/zh-CN/troubleshooting.md) | 启动、SDK、显示与运行问题排查 |
| [更新日志](docs/zh-CN/release-notes.md) | 各发布版本更新摘要 |
| [安全说明](docs/zh-CN/security.md) | 更新签名校验与漏洞报告方式 |
| [数据与隐私](docs/zh-CN/data-and-privacy.md) | 本地数据存放位置与隐私说明 |
| [English README](README.md) | English overview |

## 问题反馈

如遇 Bug 或有功能建议，请在 [Issues](https://github.com/BuTrue/TRUE/issues) 中提交，并注明 TRUE 版本号、Windows 版本、文件格式与复现步骤。安全漏洞请按 [SECURITY.md](SECURITY.md) 指引私下报告，不要公开敏感数据。

## 许可声明

TRUE 为专有软件，保留所有权利。本仓库中的安装包与文档仅供使用 TRUE 软件之用，不授予任何源代码许可。
