[English](README.md) | [简体中文](README.zh-CN.md)

<p align="center">
  <img src="assets/true-banner.svg" alt="TRUE：用于心电图与心率变异性、呼吸、睡眠以及饮水（舔水）分析的 Windows 本地优先工作区" width="1200">
</p>

# TRUE

**用于 ECG / HRV、呼吸、睡眠以及饮水（舔水）分析的 Windows 本地优先工作区。**

TRUE 将多通道波形查看、领域检测与分析、标注和导出整合到一个桌面应用中。分析在你的计算机上运行：无需账户、无需云端工作区，也没有用户行为分析或遥测客户端。

本仓库是 TRUE 的公开发布通道，包含用户文档、品牌资产，以及[发布页面](https://github.com/BuTrue/TRUE/releases)上已发布的 0.1.0 安装程序和更新元数据。应用源码、模型训练数据和内部构建配置不在本仓库发布。

<p align="center">
  <a href="https://github.com/BuTrue/TRUE"><img src="https://img.shields.io/badge/GitHub-BuTrue%2FTRUE-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub 仓库：BuTrue/TRUE"></a>
  <a href="#windows-requirements"><img src="https://img.shields.io/badge/target-Windows%2010%2F11%20x64-0078D6?style=flat-square&logo=windows&logoColor=white" alt="目标平台：Windows 10/11 x64"></a>
  <a href="#release-status"><img src="https://img.shields.io/badge/0.1.0-published-16a34a?style=flat-square" alt="TRUE 0.1.0 已发布"></a>
  <a href="#proprietary-license"><img src="https://img.shields.io/badge/license-proprietary-6b7280&style=flat-square" alt="专有许可"></a>
</p>

> **发布状态：TRUE 0.1.0 已发布。** Windows x64 安装程序、minisign 签名、更新清单和校验和已上线[发布页面](https://github.com/BuTrue/TRUE/releases)。四域工作区和更新界面已经实现。已发布版本上的更新端到端测试、对未签名或被篡改更新包的拒绝、覆盖安装/卸载后的数据保留，以及干净机器上的 `.adicht` 导入仍待完成。0.1.0 安装程序不带 Authenticode 签名。升级前请备份重要的记录、项目和标注文件。发布范围与待验证项目详见[发布说明](docs/zh-CN/release-notes.md)。

**快速链接：[为什么选择 TRUE](#why-true) · [分析领域](#analysis-domains) · [安装](#install) · [快速开始](#quick-start) · [文档](#documentation) · [支持](#support)**

<a id="why-true"></a>
## 为什么选择 TRUE

- **一个工作区，四个领域。** ECG / HRV、呼吸、睡眠和饮水（舔水）记录共享统一的波形、标注、项目和导出流程。
- **本地优先。** 检测、评分、指标、标注和导出都在你的计算机上运行。仅在检查/下载更新时，以及部分机器首次安装时，才需要互联网连接。
- **为信号复核而设计，而不只是给出数字。** 缩放、平移、选区、叠加、手动峰与噪声编辑、行为标注、睡眠分期、睡眠分期图和舔水栅格图都紧邻信号显示。
- **支持实验格式与伴随文件。** 可打开 LabChart、EDF/BDF、emka、文本和 NumPy 输入，并将行为、睡眠评分和标注文件保留在原始记录旁。
- **明确的导出。** 根据已保存的分析状态和明确设置，导出表格、报告、逐拍数据、波形和图形。

<a id="analysis-domains"></a>
## 四个分析领域

下表汇总了文档记载的 0.1.0 能力范围。工作流程、结果标签页和领域限制详见[用户指南](docs/zh-CN/user-guide.md)。

| 领域 | 典型记录 | 主要能力 |
|---|---|---|
| **ECG / HRV** | LabChart `.adicht`（计划随包提供 SDK 运行时）、EDF/BDF、NumPy `.npy`、文本波形 | 多通道查看；使用内置检测器或明确提供的兼容 ONNX 模型进行 R 峰检测；手动峰与噪声编辑；时域、频域和非线性 HRV 指标；阶段与长期分析；报告和逐拍导出 |
| **呼吸** | 文本/CSV/TSV/DAT、emka `.mkt`、LabChart `.adicht` | 呼吸检测；逐次呼吸和汇总指标；来自伴随工作簿的行为标注；频谱和信号质量视图；叹气、暂停和嗅探事件复核；裁剪与导出 |
| **睡眠** | EDF/BDF EEG/EMG；同名 `.db3` 评分；`.deepsleep` 标注 | 手动睡眠评分；基于阈值的分期；可选 ONNX 分期；睡眠分期图；与 DB3 评分的一致性统计 |
| **饮水（舔水）** | LabChart `.adicht` | 舔水检测；爆发和微结构指标；单瓶和双瓶分析；Laser 开/关对比；舔水栅格图和组间比较工具 |

<a id="shared-workflow"></a>
## 共享工作流

- 支持缩放、平移、选区、叠加，以及将选区复制为 SVG 或 TSV 的多通道波形查看。
- 分析设置、模型选择、批量目录处理、裁剪/导出、任务进度与取消，以及本地日志。
- 面向 ECG 峰与噪声、呼吸行为、睡眠阶段和峰复核流程的标注工具。
- 项目文件（`.sl`）可分组保存已打开的记录、视图状态、模型选择、设置覆盖项和未保存的标注编辑。自动保存草稿（`.hmu`）用于恢复未保存的项目状态。
- 按领域提供导出，包括 CSV、JSON、XLSX、PDF、逐拍 Parquet、波形 PNG 和逐次呼吸表格。

<a id="supported-formats"></a>
## 支持的格式与伴随文件

| 输入 | 典型用途 | 状态与说明 |
|---|---|---|
| LabChart `.adicht` | ECG、呼吸、饮水 | 计划通过随包提供的 ADInstruments SDK 运行时读取；干净机器验证待完成。多片段文件可能包含多条记录。 |
| EDF / EDF+ / BDF | 睡眠和其他多通道记录 | 支持。EDF 为 16 位；BDF 为 24 位。 |
| emka `.mkt` | 呼吸 | 支持；通常与 emka 文本导出配套使用。 |
| 文本 `.txt`、`.csv`、`.tsv`、`.dat` | 通用波形和呼吸 | 支持。优先使用 UTF-8；文本文件可能回退到 GBK。时间列可提供采样率。 |
| NumPy `.npy` | 一维数值数组 | 支持，但有限制：文件不携带采样率，因此 TRUE 默认使用 1000 Hz 并显示警告。如果实际采样率不是 1000 Hz，请转换为携带采样率的格式。 |
| TRUE 项目 `.sl` | 项目状态 | 引用原始记录，不嵌入波形样本。 |

伴随文件包括 `<stem>_behavior.xlsx`（呼吸行为）、`<stem>_sleep.xlsx`（睡眠评分）、`<stem>.db3` 或 `<stem> scores.db3`（SleepSign 评分）、`.deepsleep`（睡眠标注）、`*.hrv_anno.json`（HRV 峰与噪声伴随文件）和 `.hmu` 自动保存草稿。请将呼吸行为工作簿、HRV 伴随文件和自动保存草稿放在原始记录旁，并保留相同基本名，以便 TRUE 查找。睡眠评分文件可以放在你打开或保存它们的任意位置；记录旁的同名 `.db3` 或 `.deepsleep` 可能会被提示加载。

**LabChart `.adicht` 状态。** 读取 `.adicht` 文件依赖 ADInstruments 数据文件 SDK。0.1.0 安装包已包含获许可的 ADInstruments SDK 运行时及其通知，因此预期干净机器无需单独安装 LabChart 即可打开 `.adicht` 文件。**干净机器端到端验证仍待完成。** 请将随包 `.adicht` 支持视为已提供但尚待干净机器验收，不要使用非官方来源的 DLL 替换。

**可选的模型分析。** 核心检测和基于阈值的分析无需 ONNX。0.1.0 安装包已包含 ONNX Runtime 以及已批准的睡眠和叹气模型，使这些分析无需单独安装 ONNX。ONNX Runtime DLL 的字节级来源与许可已核验：暂存 DLL 与官方 PyPI CPU wheel `onnxruntime-1.26.0-cp311-cp311-win_amd64.whl` 中的 DLL 字节一致，MIT 许可与第三方声明保留。运行时 CPU 推理和干净机器验收仍待完成。HRV R 峰 ONNX 模型不包含在发布范围内；内置 R 峰检测器仍可用。其他可选模型可能需要额外文件。已发布资产清单详见[发布说明](docs/zh-CN/release-notes.md)。

<a id="windows-requirements"></a>
## Windows 要求

TRUE 0.1.0 的目标平台为：

- Windows 10 或 Windows 11，64 位（x64）。不提供 Windows ARM64 构建；macOS 和 Linux 构建不属于本次发布范围。
- Microsoft Edge WebView2 Runtime。Windows 11 通常已包含；Windows 10 可能没有。安装程序预期在缺少运行时下载它，因此没有 WebView2 的机器首次安装需要互联网。离线机器请先安装 Microsoft Evergreen WebView2 Runtime。
- 检查更新需要互联网；如果必须下载 WebView2，首次安装也需要互联网。
- 显示器至少为 1080 × 680；建议使用更大的显示器。
- 为安装程序、本地缓存、日志和导出的文件预留足够磁盘空间。内存需求由记录大小和通道数决定。

对于非常大的记录，交互查看时可能加载有界工作窗口。状态栏会报告实际加载的区间；在支持的情况下，长期记录分析选项可以从磁盘流式读取。无需单独安装 Python，也无需账户。

<a id="install"></a>
## 安装

TRUE 0.1.0 已面向 Windows 10/11 x64 发布。

[下载 TRUE 0.1.0 安装程序](https://github.com/BuTrue/TRUE/releases/download/v0.1.0/TRUE_0.1.0_x64-setup.exe)

1. 打开[发布页面](https://github.com/BuTrue/TRUE/releases)，选择 0.1.0 版本。
2. 下载 `TRUE_0.1.0_x64-setup.exe`。
3. 运行前验证下载文件：

   ```powershell
   Get-FileHash .\TRUE_0.1.0_x64-setup.exe -Algorithm SHA256
   ```

   将结果与发布资产中的 `SHA256SUMS.txt` 比对。匹配表明文件与已发布资产逐字节一致。它验证完整性，不验证发布者身份。
4. 运行安装程序并按照提示操作。自定义 NSIS 安装程序为当前用户安装到 `%LOCALAPPDATA%\Programs\TRUE`；不需要管理员权限。
5. 从开始菜单启动 TRUE。

手动安装只需要 `.exe`。`.exe.sig` 和 `latest.json` 资产供应用内更新器使用，不需要手动运行。没有单独的 `.nsis.zip` 更新包。

0.1.0 安装程序不带 Authenticode 签名，因此 Windows SmartScreen 可能显示未知发布者警告。请查看发布者信息，确认下载来自本仓库，并且仅在信任来源时继续。不要为安装 TRUE 而全局关闭 SmartScreen。签名模型详见[安全性与信任](docs/zh-CN/security.md)。

<a id="quick-start"></a>
## 五分钟快速开始

安装完成后，首次使用的预期流程是：

1. **启动 TRUE。** 首次界面语言为简体中文。如需切换到英文，请打开 **Tools > Settings… > General > Language** 并选择 **English**。外壳界面已翻译，但部分分析面板仍显示中文标签。
2. **打开记录。** 使用 **Open Recording**（`Ctrl+O`）、将文件拖入窗口，或使用 **Recent**。使用 **File > Open Project…**（`Ctrl+Shift+O`）打开现有项目（`.sl`）。
3. **确认领域和通道。** 文本和 emka 文件默认进入呼吸领域；EDF/BDF 文件默认进入睡眠领域。`.adicht` 会保留当前领域，因为 ECG 和饮水共用此文件类型。睡眠分析需要同时指定 EEG 和 EMG 通道。
4. **运行分析。** 使用对应领域的 **Run** 操作或 `F5`。进度显示在侧边栏和状态栏；长时间分析可以取消。
5. **复核并导出。** 查看波形、指标、图表和标注面板。根据需要保存项目或标注，并将结果导出到指定位置。

对于多通道记录，TRUE 可能在分析前询问要加载哪些通道。分析通道与显示通道相互独立；更改已加载通道可能重新加载记录，并将先前结果标记为过期。详情详见[入门指南](docs/zh-CN/getting-started.md)和[用户指南](docs/zh-CN/user-guide.md)。

<a id="release-status"></a>
## 发布状态

TRUE 0.1.0 已发布。下表区分 0.1.0 应用中已实现的内容和已通过发布验收的内容。

| 项目 | 状态 |
|---|---|
| 四域分析工作区、标注、项目和导出 | 已实现；本仓库记录了 0.1.0 的行为 |
| 每用户 NSIS 安装程序和 WebView2 引导程序 | 已构建并发布；干净机器安装验证待完成 |
| 安装程序、minisign 签名、更新清单和校验和 | 已发布并通过字节级校验 |
| 更新界面：启动检查、从 About TRUE 和更新设置手动检查、下载进度、签名检查、安装和重新启动 | 已实现 |
| 已发布签名版本上的更新端到端测试 | 待完成 |
| 对未签名或被篡改更新包的拒绝 | 待验证 |
| 覆盖安装和正常卸载时保留设置、项目和标注 | 预期行为；端到端保留测试待完成 |
| 随包提供 ADInstruments SDK 以及干净机器上的 `.adicht` 导入 | 已随包提供；干净机器端到端测试待完成 |
| 随包提供 ONNX Runtime 和已批准的睡眠/叹气模型 | 已随包提供；运行时字节级来源和资产存在性已核验，CPU 推理和干净机器验收待完成 |
| Authenticode 发布者签名 | 0.1.0 不提供；可能出现 SmartScreen 警告 |

这些待完成项目是发布验收门槛，而不是可选润色。在[发布说明](docs/zh-CN/release-notes.md)和[更新说明](docs/zh-CN/updates.md)将其记录为已验证之前，请把它们视为预期行为并保留备份。

<a id="updates-and-trust"></a>
## 更新与信任

已实现的更新界面设计为在启动时以及从 **About TRUE** 和 **Update Settings** 按需检查本仓库。当有新版本可用时，TRUE 会显示版本和发布说明；只有你选择继续后，才会下载已签名安装程序、显示进度、在安装前验证 `.exe.sig` 签名、覆盖当前版本，并重新启动 TRUE 一次。

已发布版本的端到端路径尚未验证。签名拒绝、下载中断、安装失败和重新启动行为仍需要在已发布签名版本上完成验收测试。应用设计为拒绝签名验证失败的更新；不要绕过签名错误。

| 检查 | 验证内容 | 执行时机 |
|---|---|---|
| Windows SmartScreen / Authenticode | 基于 Windows 代码签名证书的发布者身份与信誉 | 运行安装程序时 |
| TRUE 更新签名（minisign，`.exe.sig`） | 更新包由 TRUE 的更新密钥签名，且签名后未被修改 | TRUE 安装应用内更新之前 |
| SHA-256 校验和 | 下载文件与已发布文件逐字节一致 | 你选择验证手动下载时 |

- **0.1.0 安装程序不带 Authenticode 签名。** 因此 Windows 可能显示 **Unknown publisher** 或 **Windows protected your PC**。更新签名是独立机制：Windows 安装程序未签名并不会移除应用内更新签名检查。校验和能检测下载损坏，但不是发布者身份检查。手动下载的安装程序不会经过应用内更新器的签名检查，因此请仅从本仓库的发布页面下载，并在提供校验和时进行比对。

覆盖安装预期仅替换应用文件，不删除设置、项目或标注。自定义 NSIS 卸载程序没有“删除应用数据”选项；卸载预期移除应用，同时保留用户数据。这些保留行为属于验收要求，尚未完成端到端测试。开始更新前请保存工作；自动保存不能替代手动保存。不承诺自动回滚。预期流程和备份指导详见[更新说明](docs/zh-CN/updates.md)与[数据与隐私](docs/zh-CN/data-and-privacy.md)。

<a id="privacy-and-security"></a>
## 隐私与安全

TRUE 在本地处理记录。它不需要账户，不上传记录或分析结果，也不包含用户行为分析或遥测上报客户端。唯一预期的应用主动网络访问是更新检查，以及在你接受更新后从本仓库 GitHub Releases 下载更新。更新检查通过 HTTPS 请求公开的 `latest.json` 清单，不包含记录、标注、项目内容、设置、日志或本地文件名；GitHub 会收到 IP 地址、时间、请求 URL 和用户代理等普通请求元数据。如果缺少 WebView2 Runtime，安装程序可能从 Microsoft 下载它。

| 数据 | 保存位置 | 说明 |
|---|---|---|
| 设置、模型元数据、更新偏好和项目密钥环 | 每用户 Windows 应用数据文件夹（`%APPDATA%\com.truehrv.desktop`） | 仅保存在本地。密钥环保存加密项目所需的密钥材料，应视为敏感信息。 |
| 项目（`.sl`）和自动保存草稿（`.hmu`） | 你保存项目的位置；自动保存草稿位于原始记录旁或应用数据文件夹 | 引用原始记录，不存储波形样本。新保存使用 AES-256-GCM 加密；密钥环由 Windows DPAPI 为当前 Windows 用户保护。 |
| 标注和评分文件 | 原始记录旁以及项目内 | `*_behavior.xlsx`、`*_sleep.xlsx`、`*.hrv_anno.json`、`.db3` 和 `.deepsleep` 文件。TRUE 不对这些伴随文件加密。 |
| 缓存 | 默认在原始记录旁，或配置的缓存文件夹 | 派生分析输出。`.hrvcache` 文件夹可以删除并重新构建。 |
| 日志 | 每用户本地应用数据文件夹（`%LOCALAPPDATA%\TRUE\logs`） | 仅保存在本地。日志可能包含文件路径和记录名称；分享前请检查。 |
| 导出文件 | 你选择的位置 | CSV、JSON、XLSX、PDF、Parquet、PNG 等格式。 |

记录按原位置打开；TRUE 不会将其复制到安装文件夹。如果移动或重命名原始记录，请将伴随文件一起移动，并保留相同基本名，以便再次发现。不要将重要工作的唯一副本存放在安装文件夹中。

新项目保存和自动保存草稿会为创建它们的 Windows 用户配置文件封装加密；旧的明文项目仍可打开，并在下次保存时写回加密格式。加密项目复制到其他 Windows 账户或机器后可能无法打开，因为目标环境的密钥环可能无法解密。移动项目前，请阅读[数据与隐私](docs/zh-CN/data-and-privacy.md)，并独立备份原始记录和标注。升级和卸载时的数据保留是预期行为，但尚未验证；升级前请备份重要数据。

如发现安全漏洞，请使用仓库的 **Security** 标签页和私密漏洞报告，而不是公开 issue。不要公开漏洞详情、概念验证文件或受影响数据。详见[安全政策](SECURITY.md)。这些陈述描述已记载的行为和设计边界，不代表合规认证。

<a id="documentation"></a>
## 文档

| 文档 | 内容 |
|---|---|
| [入门指南](docs/zh-CN/getting-started.md) | 系统要求、安装、打开第一条记录和基础分析。 |
| [用户指南](docs/zh-CN/user-guide.md) | 分析领域、波形控制、设置、标注、项目和导出。 |
| [更新说明](docs/zh-CN/updates.md) | 更新检查、签名、覆盖安装和备份指导。 |
| [故障排除](docs/zh-CN/troubleshooting.md) | 常见错误、WebView2、ADInstruments SDK、ONNX Runtime、日志和导出问题。 |
| [数据与隐私](docs/zh-CN/data-and-privacy.md) | 数据位置、伴随文件、项目、加密、备份和卸载行为。 |
| [常见问题](docs/zh-CN/faq.md) | 常见问题和当前限制的简明回答。 |
| [发布说明](docs/zh-CN/release-notes.md) | 0.1.0 发布范围、已发布资产、待验证项目和已知限制。 |
| [安全性与信任](docs/zh-CN/security.md) | 本地处理、签名、校验和验证和漏洞报告。 |
| [中文文档索引](docs/zh-CN/README.md) | 全部中文文档、对应英文版本和公开支持渠道。 |
| [发布页面](https://github.com/BuTrue/TRUE/releases) | 已发布安装程序、签名、更新元数据、校验和与版本特定说明。 |

<a id="brand-assets"></a>
## 品牌资产

<p align="left">
  <img src="assets/true-icon.png" alt="TRUE 应用图标" width="96">
</p>

- 横幅：[true-banner.svg](assets/true-banner.svg)
- 图标：[true-icon.png](assets/true-icon.png)
- 社交预览图：[true-social-preview.png](assets/true-social-preview.png)

<a id="sponsors"></a>
## 赞助支持

TRUE 的开发得到以下科研支持计划的赞助：

| [Qoder 科研支持计划](https://qoder.com/zh) | [StepThesis 阶跃科研助力计划](https://platform.stepfun.com/stepthesis) |
|---|---|
| <a href="https://qoder.com/zh"><img src="assets/sponsors/qoder-research.png" alt="Qoder 科研支持计划" height="36"></a> | <a href="https://platform.stepfun.com/stepthesis"><img src="assets/sponsors/stepthesis.svg" alt="StepThesis 阶跃科研助力计划" height="36"></a> |
| 感谢其对 TRUE 持续开发的赞助支持。 | 感谢其对 TRUE 持续开发的赞助支持。 |

感谢两家赞助方对项目的支持。赞助不改变项目的所有权与决策，也不表示赞助方对 TRUE 的技术方案或输出作出背书。

<a id="known-limitations"></a>
## 已知限制

- **0.1.0 已发布。** 发布说明描述的是已发布版本的范围与仍待完成的验收项目。
- **更新与保留测试尚未完成。** 已发布版本上的更新端到端测试、对未签名/被篡改更新包的拒绝，以及覆盖安装/卸载时的数据保留尚未完成验收。
- **干净机器上的 `.adicht` 打开仍待完成。** 已发布安装包包含已获许可、哈希匹配的 ADInstruments SDK 运行时及其通知。
- **随包提供的 ONNX 资产已包含，但尚未在已发布安装程序中验证。** 已批准的睡眠和叹气模型以及 ONNX Runtime 均已随包提供。HRV R 峰 ONNX 模型不包含在发布范围内；内置检测器仍可用。
- **英文界面尚未完全翻译。** 外壳界面已翻译；部分分析面板仍显示中文标签。
- **0.1.0 安装程序不带 Authenticode 签名。** 可能触发 SmartScreen 警告。
- **不承诺自动回滚。** 如果需要返回较早版本，请保留备份和较早的安装程序。
- **大型记录可能显示为有界工作窗口。** 状态栏会报告实际加载区间；仅在领域支持时提供长期流式分析。
- **加密项目依赖 Windows 用户密钥环。** 丢失密钥环可能导致加密项目和自动保存无法读取。
- **TRUE 不是医疗器械。** 它为研究和实验数据提供计算测量，不提供自动诊断，也不替代临床判断。不作合规认证声明。

<a id="support"></a>
## 支持

请使用[问题跟踪器](https://github.com/BuTrue/TRUE/issues)报告发布、安装、应用问题或文档更正。请提供 TRUE 版本、Windows 版本、复现步骤和准确错误文本。不要发布机密记录、个人数据、凭据、许可文件、私有配置或其他敏感文件。请描述问题，或附加最小的合成示例。如发现安全漏洞，请使用 **Security** 标签页和私密漏洞报告，而不是公开 issue。

**这里支持的内容**

- Windows x64 构建的安装、更新和发布问题。
- 附带复现步骤、TRUE 版本、Windows 版本和准确错误文本的可复现应用错误。
- 公开文档的更正和澄清。

**这里不支持的内容**

- 从源码构建 TRUE 或获取私有源码。
- 模型训练、自定义模型开发或自定义集成。
- macOS、Linux 或 Windows ARM64 构建。
- 临床解读、诊断或治疗建议。

<a id="license"></a>
<a id="proprietary-license"></a>
## 专有许可

TRUE 是专有软件，保留所有权利。本仓库仅分发文档，并在发布后分发安装程序和更新元数据。本仓库不授予任何源码许可。没有 `LICENSE` 文件并不意味着授予复制、修改或再分发应用源码的权限。

<a id="third-party-components"></a>
## 第三方组件

TRUE 的 Windows 版本依赖 ADInstruments SDK 运行时、ONNX Runtime 和 Microsoft Edge WebView2 Runtime 等第三方组件。ADInstruments SDK 和 ONNX Runtime 随包提供；如果缺少 WebView2，安装程序可能下载它。这些组件遵循各自许可。已发布安装包包含所需的第三方通知；最终安装程序内容和资产存在性已核验。当前状态详见[发布说明](docs/zh-CN/release-notes.md)和[安全性与信任](docs/zh-CN/security.md)。
