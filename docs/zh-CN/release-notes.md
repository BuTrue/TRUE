# 发布说明

> English: [Release notes](../release-notes.md)

## TRUE 0.1.0 — 已发布

**状态：已发布。** TRUE 0.1.0 已上线 [GitHub Releases 页面](https://github.com/BuTrue/TRUE/releases/tag/v0.1.0)。安装程序、minisign 签名、更新清单和校验和均已上传并验证。以下验收项目仍待完成。

### 发布范围

- **平台：** 仅 Windows 10 / 11，64 位（x64）。本版本不计划提供 macOS、Linux 或 ARM64 构建。
- **应用：** TRUE 桌面工作区，用于四个领域的生理信号分析——ECG / HRV、呼吸、睡眠和饮水（舔水）——包含波形审阅、标注和导出。所有分析都在本地运行。
- **安装程序：** Windows NSIS `.exe`，使用自定义安装脚本，计划仅为当前用户安装（预期位于 `Programs\TRUE`）；不应需要管理员权限。计划中的 0.1.0 安装程序**没有 Authenticode 签名**，因此 Windows SmartScreen 可能显示未知发布者警告。如果缺少 Microsoft Edge WebView2 Runtime，安装程序将使用微软的在线引导程序（该机器需要联网）。自定义 NSIS 卸载程序设计为移除应用，且没有“删除应用数据”选项，因此卸载预期会保留你的数据；设置、项目和标注的保留**尚未完成端到端验证**。
- **自动更新：** 更新器界面已实现：TRUE 将在启动时检查本仓库的版本，也可以通过 **帮助 > 关于 TRUE** 和 **设置 > 更新**（Settings > Updates）手动检查。更新器设计为校验并安装的包就是已签名 NSIS 安装程序本身——Tauri 更新器用 minisign 对 `.exe` 签名，生成 `.exe` + `.exe.sig`（没有单独的 `.nsis.zip`）。已发布的 `latest.json` 清单由发布工具生成，而非 Tauri CLI。手动下载的安装程序不会经过应用内更新器校验；请使用官方 Releases 页面，在版本发布校验和时比对 SHA-256，并单独对待 Windows SmartScreen。
- **性能：** 模型推理在本地执行；提供可配置的 CPU 线程数、LOD 缓存、有界内存、任务取消、流式读取、元数据缓存和并行 LOD。本文档不提供未经验证的加速倍率。
- **模型：** TRUE 自研的睡眠分期模型与叹息（sigh）集成模型已实现，并会按发布文档所述随包提供。SleepGPT 及其他可选模型仍在规划中，尚未集成。HRV R-peak ONNX 模型不包含在此版本中。

### 待完成的验证

0.1.0 的安装程序 / 更新器 / 保留性端到端验证**尚未完成**。特别是，以下发布验收要求尚未在已发布、已签名版本上确认：

- 更新检查 → 下载 → 对已签名 `.exe` 更新包进行签名校验 → 覆盖安装 → 重启；
- 拒绝未签名或被篡改的更新包；
- 覆盖安装和正常卸载（包括自定义卸载程序的移除行为）过程中设置、项目和标注的保留；
- 干净机器安装：无需管理员权限的当前用户 NSIS 安装，以及 WebView2 在线引导程序路径；
- 通过随包 ADI SDK 在干净机器上导入 LabChart `.adicht`；
- 最终资产存在性（安装程序、`.exe.sig`、`latest.json`、校验和）已核验；已发布二进制上的 SmartScreen 表现仍因机器而异。

在未来的本页修订声明这些内容已验证之前，请把未验证流程视为已实现或预期行为，而非已通过发布验收，并保留重要记录、项目和标注文件的备份。预期流程见[更新 TRUE](updates.md)，签名模型见[安全与信任](security.md)。

### 随包运行时组件（计划）

- ADInstruments Simple Data File SDK 运行时 DLL（`ADIDatIOWin64.dll`）计划随安装程序一起提供，并附厂商许可证文本。该确切 DLL 构建的再分发许可证已清理（已对照 ADInstruments 签名的 SDK 安装程序及其 `License.rtf` 验证）；因此 LabChart `.adicht` 支持预期可在干净机器上工作。**干净机器 `.adicht` 导入仍是验收关口——端到端验证待完成。**
- TRUE 自研的睡眠分期模型与叹息（sigh）集成模型，以及 ONNX Runtime，计划随包提供并附声明。SleepGPT 及其他可选模型仍处于规划阶段，尚未集成。ONNX Runtime DLL 的字节级来源与许可已核验：暂存的 `onnxruntime.dll`（SHA-256 `b7dfcb4dea88f8488812c99e2c9016b9a30a374c83b888d39664df3238bcb48b`）与官方 PyPI CPU wheel `onnxruntime-1.26.0-cp311-cp311-win_amd64.whl`（wheel SHA-256 `e6456718125fd777c673f3b78d4a9ab58d6adea641e9afae85ee6444f0e0e9a9`）中的 `onnxruntime/capi/onnxruntime.dll` 字节一致，MIT 许可与第三方声明保留。已发布版本上的运行时 CPU 推理与干净机器验收仍待验证。
- HRV R-peak ONNX 模型仍**不包含**在此版本中。

### 0.1.0 计划的已知限制

- 更新器界面已实现，但已发布版本更新端到端测试、错误签名拒绝和覆盖安装/卸载保留尚未通过验收测试。
- 干净机器上的 LabChart `.adicht` 打开计划通过随包 SDK DLL 实现，但端到端测试仍待完成（见上文）。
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

## 赞助支持

TRUE 的开发得到以下科研支持计划的赞助：

| [Qoder 科研支持计划](https://qoder.com/zh) | [StepThesis 阶跃科研助力计划](https://platform.stepfun.com/stepthesis) |
|---|---|
| <img src="../../assets/sponsors/qoder-research.png" alt="Qoder 科研支持计划" height="36"> | <img src="../../assets/sponsors/stepthesis.svg" alt="StepThesis 阶跃科研助力计划" height="36"> |
| 感谢其对 TRUE 持续开发的赞助支持。 | 感谢其对 TRUE 持续开发的赞助支持。 |

感谢两家赞助方对项目的支持。赞助不改变项目的所有权与决策，也不表示赞助方对软件或其输出作出背书。
