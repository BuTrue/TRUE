[English](README.md) | [简体中文](README.zh-CN.md)

<p align="center">
  <a href="https://github.com/BuTrue/TRUE/releases">
    <img src="assets/true-banner.svg" alt="TRUE：用于心电图与心率变异性、呼吸、睡眠以及饮水（舔水）分析的 Windows 本地优先工作区" width="1200">
  </a>
</p>

<h1 align="center">TRUE</h1>

<p align="center">
  <strong>心电 / HRV · 呼吸 · 睡眠 · 饮水（舔水）</strong><br>
  <strong>用于生理信号复核与分析的 Windows 本地优先桌面工作区。</strong>
</p>

<p align="center">
  <a href="#发布状态"><img src="https://img.shields.io/badge/release-0.2.0-16A34A?style=flat-square" alt="发布版本 0.2.0"></a>
  <a href="#windows-要求"><img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 10/11 x64"></a>
  <a href="#隐私与安全"><img src="https://img.shields.io/badge/local--first-no%20telemetry-0E7490?style=flat-square" alt="本地优先，无遥测"></a>
  <a href="#专有许可"><img src="https://img.shields.io/badge/license-proprietary-6B7280?style=flat-square" alt="专有许可"></a>
</p>

<p align="center">
  <a href="#安装"><b>下载 Windows 版</b></a> &nbsp;·&nbsp;
  <a href="#界面预览">界面预览</a> &nbsp;·&nbsp;
  <a href="#快速开始">快速开始</a> &nbsp;·&nbsp;
  <a href="#四个分析领域">分析领域</a> &nbsp;·&nbsp;
  <a href="#文档">文档</a> &nbsp;·&nbsp;
  <a href="https://github.com/BuTrue/TRUE/releases">发布页面</a>
</p>

> **发布状态 — TRUE 0.2.0 已发布。** Windows x64 安装程序、minisign 签名、更新清单和校验和已上线[发布页面](https://github.com/BuTrue/TRUE/releases)。0.2.0 安装程序不带 Authenticode 签名，因此 Windows SmartScreen 可能显示警告。部分发布验收项目仍待完成；升级前请阅读[发布状态](#发布状态)与[发布说明](docs/zh-CN/release-notes.md)，并备份重要的记录、项目和标注文件。

TRUE 将多通道波形查看、领域检测与分析、标注和导出整合到一个桌面应用中。分析在你的计算机上运行：无需账户、无需云端工作区，也没有用户行为分析或遥测客户端。

本仓库是 TRUE 的公开发布通道，包含用户文档、品牌资产，以及[发布页面](https://github.com/BuTrue/TRUE/releases)上已发布的 0.2.0 安装程序和更新元数据。应用源码、模型训练数据和内部构建配置不在本仓库发布。

<a id="界面预览"></a>
## 界面预览

<p align="center">
  <img src="assets/screenshots/workspace-dark.png" alt="TRUE 工作区：菜单栏、分析域切换、数据与分析侧栏、多通道 ECG 波形和结果页签" width="100%">
</p>
<p align="center"><sub>波形工作区，深色主题。演示记录；界面默认简体中文，并提供部分英文外壳翻译。</sub></p>

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/workspace-light.png" alt="TRUE 波形工作区，浅色主题" width="100%"></td>
    <td width="50%"><img src="assets/screenshots/settings-dark.png" alt="TRUE 设置：主题、强调色、波形线宽与通道配色" width="100%"></td>
  </tr>
  <tr>
    <td align="center"><sub>浅色主题</sub></td>
    <td align="center"><sub>设置 — 主题、强调色、线宽、通道配色</sub></td>
  </tr>
</table>

<a id="为什么选择-true"></a>
## 为什么选择 TRUE

| 设计原则 | 实际含义 |
|---|---|
| **一个工作区，四个领域** | 心电 / HRV、呼吸、睡眠和饮水（舔水）记录共享统一的波形、标注、项目和导出流程。 |
| **本地优先** | 检测、评分、指标、标注和导出都在你的计算机上运行。仅在检查/下载更新时，以及部分机器首次安装时，才需要互联网连接。 |
| **为信号复核而设计，而不只是给出数字** | 缩放、平移、选区、叠加、手动峰与噪声编辑、行为标注、睡眠分期、睡眠分期图和舔水栅格图都紧邻信号显示。 |
| **支持实验格式与伴随文件** | 可打开 LabChart、EDF/BDF、emka、文本和 NumPy 输入，并将行为、睡眠评分和标注文件保留在原始记录旁。 |
| **明确的导出** | 根据已保存的分析状态和明确设置，导出表格、报告、逐拍数据、波形和图形。 |

<a id="四个分析领域"></a>
## 四个分析领域

| **心电 / HRV**<br><sub>LabChart · EDF/BDF · NumPy · 文本</sub> | **呼吸**<br><sub>LabChart · emka · 文本</sub> | **睡眠**<br><sub>EDF/BDF EEG + EMG</sub> | **饮水（舔水）**<br><sub>LabChart</sub> |
|:---|:---|:---|:---|
| 多通道心电查看<br>使用内置检测器或明确提供的兼容 ONNX 模型进行 R 峰检测<br>手动峰与噪声编辑<br>时域、频域和非线性 HRV 指标<br>阶段与长期分析<br>报告和逐拍导出 | 呼吸检测<br>逐次呼吸和汇总指标<br>来自伴随工作簿的行为标注<br>频谱和信号质量视图<br>叹气、暂停和嗅探事件复核<br>裁剪与导出 | 手动睡眠评分<br>基于阈值的分期<br>可选 ONNX 分期<br>睡眠分期图<br>与 DB3 评分的一致性统计 | 舔水检测<br>爆发和微结构指标<br>单瓶和双瓶分析<br>Laser 开/关对比<br>舔水栅格图和组间比较工具 |

共享工作流还包括分析设置、模型选择、批量目录处理、裁剪与导出、任务进度与取消、本地日志，以及用于分组保存已打开记录、视图状态、模型选择、设置覆盖项和未保存标注编辑的项目文件（`.sl`）。自动保存草稿（`.hmu`）用于恢复未保存的项目状态。工作流程、结果标签页和领域限制详见[用户指南](docs/zh-CN/user-guide.md)。

<a id="支持格式与伴随文件"></a>
## 支持格式与伴随文件

| 输入 | 典型用途 | 状态与说明 |
|---|---|---|
| LabChart `.adicht` | 心电、呼吸、饮水 | 通过随包提供的 ADInstruments SDK 运行时读取；干净机器验证待完成。多片段文件可能包含多条记录。 |
| EDF / EDF+ / BDF | 睡眠和其他多通道记录 | 支持。EDF 为 16 位；BDF 为 24 位。 |
| emka `.mkt` | 呼吸 | 支持；通常与 emka 文本导出配套使用。 |
| 文本 `.txt`、`.csv`、`.tsv`、`.dat` | 通用波形和呼吸 | 支持。优先使用 UTF-8；文本文件可能回退到 GBK。时间列可提供采样率。 |
| NumPy `.npy` | 一维数值数组 | 支持，但有限制：文件不携带采样率，因此 TRUE 默认使用 1000 Hz 并显示警告。如果实际采样率不是 1000 Hz，请转换为携带采样率的格式。 |
| TRUE 项目 `.sl` | 项目状态 | 引用原始记录，不嵌入波形样本。 |

伴随文件包括 `<stem>_behavior.xlsx`（呼吸行为）、`<stem>_sleep.xlsx`（睡眠评分）、`<stem>.db3` 或 `<stem> scores.db3`（SleepSign 评分）、`.deepsleep`（睡眠标注）、`*.hrv_anno.json`（HRV 峰与噪声伴随文件）和 `.hmu` 自动保存草稿。请将呼吸行为工作簿、HRV 伴随文件和自动保存草稿放在原始记录旁，并保留相同基本名，以便 TRUE 查找。睡眠评分文件可以放在你打开或保存它们的任意位置；记录旁的同名 `.db3` 或 `.deepsleep` 可能会被提示加载。

**LabChart `.adicht` 状态。** 读取 `.adicht` 文件依赖 ADInstruments 数据文件 SDK。0.2.0 安装包已包含获许可的 ADInstruments SDK 运行时及其通知，因此预期干净机器无需单独安装 LabChart 即可打开 `.adicht` 文件。**干净机器端到端验证仍待完成。** 请将随包 `.adicht` 支持视为已提供但尚待干净机器验收，不要使用非官方来源的 DLL 替换。

**可选的模型分析。** 核心检测和基于阈值的分析无需 ONNX。0.2.0 安装包已包含 ONNX Runtime 以及已批准的睡眠和叹气模型，使这些分析无需单独安装 ONNX。ONNX Runtime DLL 的字节级来源与许可已核验：暂存 DLL 与官方 PyPI CPU wheel `onnxruntime-1.26.0-cp311-cp311-win_amd64.whl` 中的 DLL 字节一致，MIT 许可与第三方声明保留。运行时 CPU 推理和干净机器验收仍待完成。HRV R 峰 ONNX 模型不包含在发布范围内；内置 R 峰检测器仍可用。其他可选模型可能需要额外文件。已发布资产清单详见[发布说明](docs/zh-CN/release-notes.md)。

<a id="windows-要求"></a>
## Windows 要求

TRUE 0.2.0 的目标平台为：

- Windows 10 或 Windows 11，64 位（x64）。不提供 Windows ARM64 构建；macOS 和 Linux 构建不属于本次发布范围。
- Microsoft Edge WebView2 Runtime。Windows 11 通常已包含；Windows 10 可能没有。安装程序预期在缺少运行时下载它，因此没有 WebView2 的机器首次安装需要互联网。离线机器请先安装 Microsoft Evergreen WebView2 Runtime。
- 检查更新需要互联网；如果必须下载 WebView2，首次安装也需要互联网。
- 显示器至少为 1080 × 680；建议使用更大的显示器。
- 为安装程序、本地缓存、日志和导出的文件预留足够磁盘空间。内存需求由记录大小和通道数决定。

对于非常大的记录，交互查看时可能加载有界工作窗口。状态栏会报告实际加载的区间；在支持的情况下，长期记录分析选项可以从磁盘流式读取。无需单独安装 Python，也无需账户。

<a id="安装"></a>
## 安装

<p align="center">
  <a href="https://github.com/BuTrue/TRUE/releases/download/v0.2.0/TRUE_0.2.0_x64-setup.exe">
    <img src="https://img.shields.io/badge/Download-TRUE%200.2.0%20for%20Windows%20x64-0891B2?style=for-the-badge&logo=windows&logoColor=white" alt="下载 TRUE 0.2.0 Windows x64 安装程序">
  </a>
</p>

TRUE 0.2.0 已面向 Windows 10/11 x64 发布。

1. 打开[发布页面](https://github.com/BuTrue/TRUE/releases)，选择 0.2.0 版本。
2. 下载 `TRUE_0.2.0_x64-setup.exe`。
3. 运行前验证下载文件：

   ```powershell
   Get-FileHash .\TRUE_0.2.0_x64-setup.exe -Algorithm SHA256
   ```

   将结果与发布资产中的 `SHA256SUMS.txt` 比对。匹配表明文件与已发布资产逐字节一致。它验证完整性，不验证发布者身份。
4. 运行安装程序并按照提示操作。自定义 NSIS 安装程序为当前用户安装到 `%LOCALAPPDATA%\Programs\TRUE`；不需要管理员权限。
5. 从开始菜单启动 TRUE。

手动安装只需要 `.exe`。`.exe.sig` 和 `latest.json` 资产供应用内更新器使用，不需要手动运行。没有单独的 `.nsis.zip` 更新包。

0.2.0 安装程序不带 Authenticode 签名，因此 Windows SmartScreen 可能显示未知发布者警告。请查看发布者信息，确认下载来自本仓库，并且仅在信任来源时继续。不要为安装 TRUE 而全局关闭 SmartScreen。签名模型详见[安全性与信任](docs/zh-CN/security.md)。

<a id="快速开始"></a>
## 快速开始

安装完成后，首次使用的预期流程是：

1. **启动 TRUE。** 首次界面语言为简体中文。如需切换到英文，请打开 **Tools > Settings… > General > Language** 并选择 **English**。外壳界面已翻译，但部分分析面板仍显示中文标签。
2. **打开记录。** 使用 **Open Recording**（`Ctrl+O`）、将文件拖入窗口，或使用 **Recent**。使用 **File > Open Project…**（`Ctrl+Shift+O`）打开现有项目（`.sl`）。
3. **确认领域和通道。** 文本和 emka 文件默认进入呼吸领域；EDF/BDF 文件默认进入睡眠领域。`.adicht` 会保留当前领域，因为 ECG 和饮水共用此文件类型。睡眠分析需要同时指定 EEG 和 EMG 通道。
4. **运行分析。** 使用对应领域的 **Run** 操作或 `F5`。进度显示在侧边栏和状态栏；长时间分析可以取消。
5. **复核并导出。** 查看波形、指标、图表和标注面板。根据需要保存项目或标注，并将结果导出到指定位置。

对于多通道记录，TRUE 可能在分析前询问要加载哪些通道。分析通道与显示通道相互独立；更改已加载通道可能重新加载记录，并将先前结果标记为过期。详情详见[入门指南](docs/zh-CN/getting-started.md)和[用户指南](docs/zh-CN/user-guide.md)。

<a id="010-新特性"></a>
## 0.2.0 新特性

- 睡眠分期快捷标注 **W / N / R / C**：有波形或睡眠分期图选区时，只标注或清除该选区；没有选区时，W/N/R 会先确认再标注所有剩余未评分 epoch，C 会先确认再清除该文件的睡眠标注。每个操作只产生一步撤销。
- 关闭文件或标签页时立即取消其中正在运行的阈值或 ONNX 睡眠分期；迟到的结果无法进入已关闭的工作区。
- 顶栏主题切换旁新增更新按钮，显示当前版本和发布说明，可检查更新，并下载、覆盖安装当前版本。
- 缩放后密集 EEG/EMG 包络保持填充，不再变成空心轮廓；配置的波形线宽生效，宽通道平移更流畅。
- 波形下方的睡眠分期条只显示标注色块；该条的汇总统计已移除，小时级细节仍保留在指标标签页。
- 睡眠项目只恢复已保存的 EEG/EMG 角色，长多通道记录不再因加载全部通道而被截断。
- 睡眠评分可导出为新的 SleepSign DB3 文件，不覆盖记录旁的原始评分文件。
- 新的 `.sl` 项目和 `.hmu` 自动保存使用明文 JSON（2026-12-08 起的格式）；旧版密封文件仍可读取，并会在首次明文覆盖前自动备份。如需静态加密，请使用 Windows 磁盘加密。
- 统一的心电 / HRV、呼吸、睡眠和饮水（舔水）工作流，涵盖波形复核、标注、项目和导出。
- 提升 EEG 平移与缩放性能：复用更高分辨率的包络，减少冗余 IPC 与侧栏指标计算。
- 可配置的标注 epoch 锚点（默认 30%；50%/38% 预设）、选区安全的标注行为，以及 5 秒默认睡眠 epoch。
- 改进启动恢复、对话框、菜单、设置、焦点处理、悬浮窗几何与中文界面覆盖。
- 有界导出队列；加固标注、分析、取消和记录切换的异步生命周期。

<a id="发布状态"></a>
## 发布状态

TRUE 0.2.0 已发布。下表区分 0.2.0 应用中已实现的内容和已通过发布验收的内容。

| 项目 | 状态 |
|---|---|
| 四域分析工作区、标注、项目和导出 | 已实现；本仓库记录了 0.2.0 的行为 |
| 每用户 NSIS 安装程序和 WebView2 引导程序 | 已构建并发布；已在测试机上验证每用户安装；干净机器验证待完成 |
| 安装程序、minisign 签名、更新清单和校验和 | 已发布并通过字节级校验 |
| 更新界面：启动检查、从 About TRUE 和更新设置手动检查、下载进度、签名检查、安装和重新启动 | 已实现，并在 0.1.0 端到端运行中实际执行 |
| 已发布签名版本上的更新端到端测试 | 已在 0.1.0（2026-12-09）验证：下载、签名检查、覆盖安装和重新启动；真正的 0.1.0 → 0.2.0 升级尚待执行 |
| 对未签名或被篡改更新包的拒绝 | 已在 0.1.0（2026-12-09）验证：签名版本不匹配和一字节篡改均被拒绝，未启动安装程序 |
| 覆盖安装和正常卸载时保留设置、项目和标注 | 已在 0.1.0（2026-12-09）验证：两个测试安装位置均严格逐字节保留；0.2.0 安装程序保持相同的数据布局 |
| 随包提供 ADInstruments SDK 以及干净机器上的 `.adicht` 导入 | 已随包提供；干净机器端到端测试待完成 |
| 随包提供 ONNX Runtime 和已批准的睡眠/叹气模型 | 已随包提供；运行时字节级来源和 CPU 一致性已核验；干净机器验收待完成 |
| Authenticode 发布者签名 | 0.2.0 不提供；可能出现 SmartScreen 警告 |

这些待完成项目是发布验收门槛，而不是可选润色。在[发布说明](docs/zh-CN/release-notes.md)和[更新说明](docs/zh-CN/updates.md)将其记录为已验证之前，请把它们视为预期行为并保留备份。

<a id="更新与信任"></a>
## 更新与信任

已实现的更新界面设计为在启动时以及从 **About TRUE** 和 **Update Settings** 按需检查本仓库。当有新版本可用时，TRUE 会显示版本和发布说明；只有你选择继续后，才会下载已签名安装程序、显示进度、在安装前验证 `.exe.sig` 签名、覆盖当前版本，并重新启动 TRUE 一次。

已发布版本的 0.1.0 路径已于 2026-12-09 完成端到端验证：下载、签名检查、覆盖安装和重新启动；签名版本不匹配和一字节篡改均被拒绝，未启动安装程序。真正的 0.1.0 → 0.2.0 应用内升级尚未在已安装应用上执行。每个新版本仍需验收签名拒绝、下载中断、安装失败和重新启动行为。应用设计为拒绝签名验证失败的更新；不要绕过签名错误。

| 检查 | 验证内容 | 执行时机 |
|---|---|---|
| Windows SmartScreen / Authenticode | 基于 Windows 代码签名证书的发布者身份与信誉 | 运行安装程序时 |
| TRUE 更新签名（minisign，`.exe.sig`） | 更新包由 TRUE 的更新密钥签名，且签名后未被修改 | TRUE 安装应用内更新之前 |
| SHA-256 校验和 | 下载文件与已发布文件逐字节一致 | 你选择验证手动下载时 |

- **0.2.0 安装程序不带 Authenticode 签名。** 因此 Windows 可能显示 **Unknown publisher** 或 **Windows protected your PC**。更新签名是独立机制：Windows 安装程序未签名并不会移除应用内更新签名检查。校验和能检测下载损坏，但不是发布者身份检查。手动下载的安装程序不会经过应用内更新器的签名检查，因此请仅从本仓库的发布页面下载，并与已发布的校验和进行比对。

覆盖安装预期仅替换应用文件，不删除设置、项目或标注。自定义 NSIS 卸载程序没有“删除应用数据”选项；卸载预期移除应用，同时保留用户数据。这些保留行为已于 2026-12-09 在 0.1.0 上逐字节验证；0.2.0 安装程序保持相同的安装和数据布局，但 0.2.0 覆盖安装/卸载运行仍是发布验收项目。开始更新前请保存工作；自动保存不能替代手动保存。不承诺自动回滚。预期流程和备份指导详见[更新说明](docs/zh-CN/updates.md)与[数据与隐私](docs/zh-CN/data-and-privacy.md)。

<a id="隐私与安全"></a>
## 隐私与安全

TRUE 在本地处理记录。它不需要账户，不上传记录或分析结果，也不包含用户行为分析或遥测上报客户端。唯一预期的应用主动网络访问是更新检查，以及在你接受更新后从本仓库 GitHub Releases 下载更新。更新检查通过 HTTPS 请求公开的 `latest.json` 清单，不包含记录、标注、项目内容、设置、日志或本地文件名；GitHub 会收到 IP 地址、时间、请求 URL 和用户代理等普通请求元数据。如果缺少 WebView2 Runtime，安装程序可能从 Microsoft 下载它。

| 数据 | 保存位置 | 说明 |
|---|---|---|
| 设置、模型元数据、更新偏好和项目密钥环 | 每用户 Windows 应用数据文件夹（`%APPDATA%\com.truehrv.desktop`） | 仅保存在本地。密钥环保存旧版密封项目所需的密钥材料；新保存不使用它，但仍应视为敏感信息。 |
| 项目（`.sl`）和自动保存草稿（`.hmu`） | 你保存项目的位置；自动保存草稿位于原始记录旁或应用数据文件夹 | 引用原始记录，不存储波形样本。新保存为明文 JSON（2026-12-08 起的当前格式）；旧版密封文件在 Windows 用户密钥环可用时仍可读取。明文保存不由 TRUE 加密；如需静态加密，请使用 Windows 磁盘加密。 |
| 标注和评分文件 | 原始记录旁以及项目内 | `*_behavior.xlsx`、`*_sleep.xlsx`、`*.hrv_anno.json`、`.db3` 和 `.deepsleep` 文件。TRUE 不对这些伴随文件加密。 |
| 缓存 | 默认在原始记录旁，或配置的缓存文件夹 | 派生分析输出。`.hrvcache` 文件夹可以删除并重新构建。 |
| 日志 | 每用户本地应用数据文件夹（`%LOCALAPPDATA%\TRUE\logs`） | 仅保存在本地。日志可能包含文件路径和记录名称；分享前请检查。 |
| 导出文件 | 你选择的位置 | CSV、JSON、XLSX、PDF、Parquet、PNG 等格式。 |

记录按原位置打开；TRUE 不会将其复制到安装文件夹。如果移动或重命名原始记录，请将伴随文件一起移动，并保留相同基本名，以便再次发现。不要将重要工作的唯一副本存放在安装文件夹中。

新项目保存和自动保存草稿为明文 JSON（2026-12-08 起的当前格式）；旧版密封项目在 Windows 用户密钥环可用时仍可打开。旧版密封项目复制到其他 Windows 账户或机器后可能无法打开，因为目标环境的密钥环可能无法解密。明文保存不由 TRUE 加密；如需静态加密，请使用 Windows 磁盘加密。移动项目前，请阅读[数据与隐私](docs/zh-CN/data-and-privacy.md)，并独立备份原始记录和标注。0.2.0 的升级和卸载数据保留仍是验收项目；升级前请备份重要数据。

如发现安全漏洞，请使用仓库的 **Security** 标签页和私密漏洞报告，而不是公开 issue。不要公开漏洞详情、概念验证文件或受影响数据。详见[安全政策](SECURITY.md)。这些陈述描述已记载的行为和设计边界，不代表合规认证。

<a id="文档"></a>
## 文档

| 文档 | 内容 |
|---|---|
| [入门指南](docs/zh-CN/getting-started.md) | 系统要求、安装、打开第一条记录和基础分析。 |
| [用户指南](docs/zh-CN/user-guide.md) | 分析领域、波形控制、设置、标注、项目和导出。 |
| [更新说明](docs/zh-CN/updates.md) | 更新检查、签名、覆盖安装和备份指导。 |
| [故障排除](docs/zh-CN/troubleshooting.md) | 常见错误、WebView2、ADInstruments SDK、ONNX Runtime、日志和导出问题。 |
| [数据与隐私](docs/zh-CN/data-and-privacy.md) | 数据位置、伴随文件、项目、文件格式、备份和卸载行为。 |
| [常见问题](docs/zh-CN/faq.md) | 常见问题和当前限制的简明回答。 |
| [发布说明](docs/zh-CN/release-notes.md) | 0.2.0 发布范围、已发布资产、待验证项目和已知限制。 |
| [安全性与信任](docs/zh-CN/security.md) | 本地处理、签名、校验和验证和漏洞报告。 |
| [中文文档索引](docs/zh-CN/README.md) | 全部中文文档、对应英文版本和公开支持渠道。 |
| [发布页面](https://github.com/BuTrue/TRUE/releases) | 已发布安装程序、签名、更新元数据、校验和与版本特定说明。 |

<a id="已知限制"></a>
## 已知限制

- **0.2.0 已发布。** 发布说明描述的是已发布版本的范围与仍待完成的验收项目。
- **0.1.0 更新与保留检查已通过；真正的 0.2.0 升级仍待执行。** 0.1.0 已发布版本的更新路径、签名拒绝以及覆盖安装/卸载保留已于 2026-12-09 验证。真正的 0.1.0 → 0.2.0 应用内升级，以及 0.2.0 覆盖安装/卸载运行，仍是验收项目。
- **干净机器上的 `.adicht` 打开仍待完成。** 已发布安装包包含已获许可、哈希匹配的 ADInstruments SDK 运行时及其通知。
- **随包提供的 ONNX 资产已包含。** 已批准的睡眠和叹气模型以及 ONNX Runtime 均已随包提供；运行时字节级来源和 CPU 一致性已核验；干净机器验收仍待完成。HRV R 峰 ONNX 模型不包含在发布范围内；内置检测器仍可用。
- **英文界面尚未完全翻译。** 外壳界面已翻译；部分分析面板仍显示中文标签。
- **0.2.0 安装程序不带 Authenticode 签名。** 可能触发 SmartScreen 警告。
- **不承诺自动回滚。** 如果需要返回较早版本，请保留备份和较早的安装程序。
- **大型记录可能显示为有界工作窗口。** 状态栏会报告实际加载区间；仅在领域支持时提供长期流式分析。
- **新项目保存为明文 JSON；旧版密封项目依赖 Windows 用户密钥环。** 丢失密钥环可能导致旧版密封项目和自动保存无法读取。新的明文保存不由 TRUE 加密；如需静态加密，请使用 Windows 磁盘加密。
- **TRUE 不是医疗器械。** 它为研究和实验数据提供计算测量，不提供自动诊断，也不替代临床判断。不作合规认证声明。

<a id="支持"></a>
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

<a id="赞助支持"></a>
## 赞助支持

TRUE 的开发得到以下科研支持计划的赞助：

| [Qoder 科研支持计划](https://qoder.com/zh) | [StepThesis 阶跃科研助力计划](https://platform.stepfun.com/stepthesis) |
|---|---|
| <a href="https://qoder.com/zh"><img src="assets/sponsors/qoder-research.png" alt="Qoder 科研支持计划" height="36"></a> | <a href="https://platform.stepfun.com/stepthesis"><img src="assets/sponsors/stepthesis.svg" alt="StepThesis 阶跃科研助力计划" height="36"></a> |
| 感谢其对 TRUE 持续开发的赞助支持。 | 感谢其对 TRUE 持续开发的赞助支持。 |

感谢两家赞助方对项目的支持。赞助不改变项目的所有权与决策，也不表示赞助方对 TRUE 的技术方案或输出作出背书。

<a id="品牌资产"></a>
## 品牌资产

<p align="left">
  <img src="assets/true-icon.png" alt="TRUE 应用图标" width="96">
</p>

- 横幅：[true-banner.svg](assets/true-banner.svg)
- 图标：[true-icon.png](assets/true-icon.png)
- 社交预览图：[true-social-preview.png](assets/true-social-preview.png)
- 界面截图：[assets/screenshots](assets/screenshots)

<a id="专有许可"></a>
## 专有许可

TRUE 是专有软件，保留所有权利。本仓库仅分发文档、安装程序和更新元数据。本仓库不授予任何源码许可。没有 `LICENSE` 文件并不意味着授予复制、修改或再分发应用源码的权限。

<a id="第三方组件"></a>
## 第三方组件

TRUE 的 Windows 版本依赖 ADInstruments SDK 运行时、ONNX Runtime 和 Microsoft Edge WebView2 Runtime 等第三方组件。ADInstruments SDK 和 ONNX Runtime 随包提供；如果缺少 WebView2，安装程序可能下载它。这些组件遵循各自许可。已发布安装包包含所需的第三方通知；安装程序内容和资产存在性已核验。当前状态详见[发布说明](docs/zh-CN/release-notes.md)和[安全性与信任](docs/zh-CN/security.md)。
