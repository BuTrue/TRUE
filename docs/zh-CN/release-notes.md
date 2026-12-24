# 发布说明

> English: [Release notes](../release-notes.md)

## TRUE 0.2.6 — 已发布（2026-12-25）

**状态：已于 2026 年 12 月 25 日发布。** TRUE 0.2.6 已上线 [GitHub 发布页](https://github.com/BuTrue/TRUE/releases/tag/v0.2.6) 和 [Gitee 发布页](https://gitee.com/MeRanSeTi/TRUE/releases/tag/v0.2.6)，两个通道的安装程序、minisign 签名、更新清单和校验和均已上传并验证。TRUE 0.2.6 新增 GitHub 与 Gitee 双更新通道及可配置通道；睡眠标注自动保存为 `.sl`，打开原始记录时自动发现同名 `.sl`；时段统计、连续段复制表支持自定义行为标签与微觉醒指标；修复 EMG 后段显示及不同采样率适配；内存不足时使用本地磁盘缓存，关闭文件后释放临时缓存；最近打开支持“显示更多”并记忆上次 EEG/EMG 通道选择；睡眠时序、配色和关闭确认交互持续优化。安装包与更新程序均禁止降级，更新包继续进行签名和版本校验。

**验证。** 已在两个官方通道发布（GitHub `BuTrue/TRUE` v0.2.6 与 Gitee `MeRanSeTi/TRUE` v0.2.6）。固定到版本标签的安装程序 URL 及其 `.sig` 本地哈希匹配，两个 `latest.json` 清单均报告 0.2.6，且签名一致并已校验（密钥 ID `0648F100CEF895D5`，签名版本 0.2.6）。隔离安装程序套件 15 通过 / 0 失败 / 1 受阻（受阻项为在私有窗口站上重启，随后已在 WinSta0 覆盖）：全新安装、0.2.5 → 0.2.6 升级、拒绝降级、卸载保留与真实用户不干扰。发布后真实 WinSta0 更新器端到端在所选两个通道均通过：0.2.5 测试驱动在 GitHub 通道与 Gitee 通道均发现 0.2.6，下载、校验签名、安装，以新的 QA 专属 PID 重启，安装负载 SHA-256 与签名版本一致，版本变为 0.2.6，所选通道被保留，更新后检查报告已是最新，`.sl` 哨兵未改变。

仍开放的验收关口：干净机器安装（包括干净机器 `.adicht` 导入）与 Authenticode 签名。错误签名拒绝与网络回退由单元测试覆盖，未做真实端到端运行。

### 更新通道

同一个已签名安装程序与签名会发布到两个官方通道。在 **设置 > 更新** 中选择通道——**auto**、**gitee** 或 **github**：

- **auto**（默认）优先 Gitee，传输失败时可回退到另一官方通道。
- **gitee** 和 **github** 优先所选镜像，同样具备到另一官方通道的传输层回退。

回退仅适用于同一版本内的传输失败；签名或版本失败绝不切换镜像。

| 通道 | 发布页 | 更新清单 |
|---|---|---|
| GitHub | `https://github.com/BuTrue/TRUE/releases/latest` | `https://github.com/BuTrue/TRUE/releases/latest/download/latest.json` |
| Gitee | `https://gitee.com/MeRanSeTi/TRUE/releases` | `https://gitee.com/MeRanSeTi/TRUE/raw/update/latest.json`（稳定） |

发布资产 URL 固定到版本标签。更新检查和下载不会发送记录、标注、项目、设置、日志或本地文件名。

## TRUE 0.2.5 — 已发布（2026-12-23）

Windows x64 功能与修复版本：睡眠分析新增「时段统计 / 连续段」一键复制与预览、自定义行为标签自动登记与全局实时更新；饮水分析补全多通道角色与导出、Y 轴缩放记忆、双瓶 2 s 滤波与峰标记同步，随包更新饮水 v10 分类模型。完整说明见 [v0.2.5 发布页](https://github.com/BuTrue/TRUE/releases/tag/v0.2.5)。

## TRUE 0.2.4 — 已发布（2026-12-22）

睡眠可视化升级为分析工作台，新增呼吸、饮水、心电/HRV 与分组统计可视化，补全饮水逐分钟数据与五表 Excel 导出，并修复饮水波形标注与交互问题。完整说明见 [v0.2.4 发布页](https://github.com/BuTrue/TRUE/releases/tag/v0.2.4)。

## TRUE 0.2.3 — 已发布（2026-12-17）

完善睡眠分析标注全流程、EEG 专用基线、富指标与高级可视化、波形渲染性能、弹窗与进度反馈、高分屏适配以及菜单/设置。完整说明见 [v0.2.3 发布页](https://github.com/BuTrue/TRUE/releases/tag/v0.2.3)。

## TRUE 0.2.2 — 已发布（2026-12-14）

重做全屏宽视口平移渲染，修复密集波形性能与富指标导出/复制问题。完整说明见 [v0.2.2 发布页](https://github.com/BuTrue/TRUE/releases/tag/v0.2.2)。

## TRUE 0.2.1 — 已发布（2026-12-12）

解决最大化/全屏窗口下宽跨度 EEG/EMG 波形拖动与滚轮平移卡顿问题。完整说明见 [v0.2.1 发布页](https://github.com/BuTrue/TRUE/releases/tag/v0.2.1)。

## TRUE 0.2.0 — 已发布

**状态：已于 2026 年 12 月 10 日发布。** TRUE 0.2.0 已上线 [GitHub Releases 页面](https://github.com/BuTrue/TRUE/releases/tag/v0.2.0)。安装程序、minisign 签名、更新清单和校验和均已上传并验证。

### 发布范围

- **平台：** 仅 Windows 10 / 11，64 位（x64）。
- **安装程序：** Windows NSIS `.exe`，在 `%LOCALAPPDATA%\Programs\TRUE` 下为当前用户安装；不应需要管理员权限。安装程序**不带 Authenticode 签名**，因此 Windows SmartScreen 可能显示未知发布者警告。更新包另有 minisign 签名，由应用内更新器校验。
- **自动更新：** 启动检查和手动检查读取本仓库的 `latest.json`。只有你选择继续后，更新器才会下载已签名安装程序、校验 `.exe.sig`、覆盖当前版本并重新启动 TRUE 一次。
- **模型：** TRUE 自研睡眠分期模型与叹息（sigh）集成模型随包提供，并附带 ONNX Runtime。HRV R-peak ONNX 模型仍不包含在内；内置 R 峰检测器可用。

### 新内容

- **睡眠分期快捷标注（W/N/R/C）**：有波形或睡眠分期图选区时，按钮只标注或清除该选区。没有选区时，W/N/R 会先确认再标注所有剩余未评分 epoch，C 会先确认再清除该文件的睡眠标注。每个操作只产生一步撤销。
- **关闭文件即取消分期**：关闭正在运行阈值或 ONNX 睡眠分期的文件/标签页时，立即取消该记录的推理；迟到的结果无法进入已关闭的工作区。
- **顶栏更新入口**：主题切换按钮旁新增更新按钮，可查看当前版本与发布说明、检查更新，并下载、覆盖安装当前版本。
- **波形**：缩放后密集 EEG/EMG 包络保持填充，不再变成空心轮廓；配置的波形线宽生效，宽通道平移更流畅。
- **分期序列条**：只显示标注色块；该条的汇总统计已移除，逐小时明细仍保留在指标页签。
- **睡眠项目恢复**：只载入项目保存的 EEG/EMG 角色，长多通道记录不再因载入全部通道而被截断。
- **睡眠评分导出**：可另存为新的 SleepSign DB3 文件，不覆盖记录旁的原始评分文件。
- **项目文件格式**：新的 `.sl` 项目和 `.hmu` 自动保存为明文 JSON（2026-12-08 起的格式）。旧版密封文件仍可读取，并会在首次明文覆盖前备份为 `<name>.sealed-bak-<UTC>`。如需静态加密，请使用 Windows 磁盘加密。

### 验证状态

- 已发布版本 0.1.0 的安装、更新、签名拒绝、覆盖安装、卸载保留和干净应用数据目录下的 `.adicht` 导入已于 2026-12-09 通过。
- 0.2.0 安装程序与更新清单已做离线签名和版本一致性校验。真正的 0.1.0 → 0.2.0 应用内升级，以及 0.2.0 覆盖安装/卸载保留运行仍待完成。
- 干净机器安装、WebView2 在线引导程序路径和干净机器 `.adicht` 导入仍待完成。

### 已发布的资产

| 资产 | 用途 |
|---|---|
| `TRUE_0.2.0_x64-setup.exe` | Windows NSIS 安装程序；也是应用内更新器下载并安装的包 |
| `TRUE_0.2.0_x64-setup.exe.sig` | 更新器包的 Minisign 签名 |
| `latest.json` | 自动更新清单，由发布工具生成 |
| `SHA256SUMS.txt` | 已发布资产的 SHA-256 完整性哈希 |

**没有**单独的 `.nsis.zip` 更新器产物。权威的版本专用说明位于 [v0.2.0 发布页面](https://github.com/BuTrue/TRUE/releases/tag/v0.2.0)。

## TRUE 0.1.0 — 已发布

**状态：已发布。** TRUE 0.1.0 已上线 [GitHub Releases 页面](https://github.com/BuTrue/TRUE/releases/tag/v0.1.0)。安装程序、minisign 签名、更新清单和校验和均已上传并验证。以下验收项目仍待完成。

### 发布范围

- **平台：** 仅 Windows 10 / 11，64 位（x64）。本版本不计划提供 macOS、Linux 或 ARM64 构建。
- **应用：** TRUE 桌面工作区，用于四个领域的生理信号分析——ECG / HRV、呼吸、睡眠和饮水（舔水）——包含波形审阅、标注和导出。所有分析都在本地运行。
- **安装程序：** Windows NSIS `.exe`，使用自定义安装脚本，计划仅为当前用户安装（预期位于 `Programs\TRUE`）；不应需要管理员权限。0.1.0 安装程序**没有 Authenticode 签名**，因此 Windows SmartScreen 可能显示未知发布者警告。如果缺少 Microsoft Edge WebView2 Runtime，安装程序将使用微软的在线引导程序（该机器需要联网）。自定义 NSIS 卸载程序设计为移除应用，且没有“删除应用数据”选项，因此卸载预期会保留你的数据；设置、项目和标注的保留已于 2026-12-09 逐字节验证。
- **自动更新：** 更新器界面已实现：TRUE 将在启动时检查本仓库的版本，也可以通过 **帮助 > 关于 TRUE** 和 **设置 > 更新**（Settings > Updates）手动检查。更新器设计为校验并安装的包就是已签名 NSIS 安装程序本身——Tauri 更新器用 minisign 对 `.exe` 签名，生成 `.exe` + `.exe.sig`（没有单独的 `.nsis.zip`）。已发布的 `latest.json` 清单由发布工具生成，而非 Tauri CLI。手动下载的安装程序不会经过应用内更新器校验；请使用官方 Releases 页面，比对已发布的 SHA-256 校验和，并单独对待 Windows SmartScreen。
- **性能：** 模型推理在本地执行；提供可配置的 CPU 线程数、LOD 缓存、有界内存、任务取消、流式读取、元数据缓存和并行 LOD。本文档不提供未经验证的加速倍率。
- **模型：** TRUE 自研的睡眠分期模型与叹息（sigh）集成模型已实现，并已按发布文档所述随包提供。SleepGPT 及其他可选模型仍在规划中，尚未集成。HRV R-peak ONNX 模型不包含在此版本中。

### 验证状态（截至 2026 年 12 月 10 日）

已发布版本 0.1.0 的路径已于 2026-12-09 通过：更新检查 → 下载 → 签名校验 → 覆盖安装 → 重启；拒绝未签名或被篡改的更新包；以及覆盖安装和正常卸载过程中设置、项目和标注的逐字节保留。干净应用数据目录下的 `.adicht` 导入和合成正/负更新器用例也已通过。

仍待完成的发布验收项目：

- 真正的 0.1.0 → 0.2.0 应用内升级，以及 0.2.0 覆盖安装/卸载保留运行；
- 干净机器安装：无需管理员权限的当前用户 NSIS 安装，以及 WebView2 在线引导程序路径；
- 通过随包 ADI SDK 在干净机器上导入 LabChart `.adicht`；
- 已发布二进制上的 SmartScreen 表现（因机器而异）。

在未来的本页修订记录这些内容已验证之前，请保留重要记录、项目和标注文件的备份。预期流程见[更新 TRUE](updates.md)，签名模型见[安全与信任](security.md)。

### 随包运行时组件

- ADInstruments Simple Data File SDK 运行时 DLL（`ADIDatIOWin64.dll`）随安装程序一起提供，并附厂商许可证文本。该确切 DLL 构建的再分发许可证已清理（已对照 ADInstruments 签名的 SDK 安装程序及其 `License.rtf` 验证）；因此 LabChart `.adicht` 支持预期可在干净机器上工作。**干净机器 `.adicht` 导入仍是验收关口——端到端验证待完成。**
- TRUE 自研的睡眠分期模型与叹息（sigh）集成模型，以及 ONNX Runtime，随包提供并附声明。SleepGPT 及其他可选模型仍处于规划阶段，尚未集成。ONNX Runtime DLL 的字节级来源与许可已核验：暂存的 `onnxruntime.dll`（SHA-256 `b7dfcb4dea88f8488812c99e2c9016b9a30a374c83b888d39664df3238bcb48b`）与官方 PyPI CPU wheel `onnxruntime-1.26.0-cp311-cp311-win_amd64.whl`（wheel SHA-256 `e6456718125fd777c673f3b78d4a9ab58d6adea641e9afae85ee6444f0e0e9a9`）中的 `onnxruntime/capi/onnxruntime.dll` 字节一致，MIT 许可与第三方声明保留。已发布版本上的运行时 CPU 推理与干净机器验收仍待验证。
- HRV R-peak ONNX 模型仍**不包含**在此版本中。

### 0.1.0 已知限制

- 已发布版本更新路径、错误签名拒绝和覆盖安装/卸载保留已于 2026-12-09 通过。真正的 0.1.0 → 0.2.0 升级，以及 0.2.0 覆盖安装/卸载运行仍待完成。
- 干净机器上的 LabChart `.adicht` 打开使用随包 SDK DLL，但端到端测试仍待完成（见上文）。
- 可选的 ONNX 分析依赖随包 ONNX Runtime 和模型文件；可用性因分析而异——请查看版本资产。

### 已发布的资产

| 资产 | 用途 |
|---|---|
| `.exe` | Windows 安装程序（NSIS，自定义脚本）。同时也是更新器包——应用内更新器设计为下载、校验并安装该文件 |
| `.exe.sig` | 安装程序/更新器包的 Minisign 签名（由 Tauri 的 `createUpdaterArtifacts` 生成） |
| `latest.json` | 自动更新清单，由发布工具生成（不是 Tauri CLI） |
| 校验和文件 | 下载资产的 SHA-256 完整性校验 |

**没有**单独的 `.nsis.zip` 更新器产物。

权威的版本专用说明位于 [GitHub Releases 页面](https://github.com/BuTrue/TRUE/releases/tag/v0.1.0)。

