# CellLoom 芯织 · 实验室试用版

当前版本 **V3.6.0**（支持 **Windows x64**、**macOS Apple Silicon** 与 **macOS Intel** 免安装运行）。

| 平台 | 直链下载 | 校验与说明 |
| --- | --- | --- |
| Windows x64 | **[下载 CellLoom-Win64.zip](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-Win64.zip)** (`138.28 MiB`) | [版本说明与 SHA256SUMS.txt](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest) |
| macOS Apple Silicon（M 系列） | **[下载 CellLoom-macOS-arm64.tar.gz](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-macOS-arm64.tar.gz)** (`135.01 MiB`) | [新手操作指南](USAGE_GUIDE.md) |
| macOS Intel（x86_64） | **[下载 CellLoom-macOS-x86_64.tar.gz](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-macOS-x86_64.tar.gz)** (`144.51 MiB`) | [新手操作指南](USAGE_GUIDE.md) |

CellLoom 是电池与电化学实验室的本地可信分析与科研出图工作台。可以比较多颗电池的循环老化与极化表现、管理编号/别名/原件、回查异常数据、智能拟合阻抗谱与 DRT，并一键导出 Origin 工作簿与出版级多面板组图。第一次试用只需内置示例，无需仪器文件、API Key 或开发环境。

## 第一次打开

### Windows x64
1. 下载 **CellLoom-Win64.zip**（勿下载 GitHub 绿色 Code 按钮或 Source code 压缩包）。
2. 可选核对 SHA-256：`Get-FileHash .\CellLoom-Win64.zip -Algorithm SHA256`（对照 `SHA256SUMS.txt`）。
3. 右键「全部解压」到可写短路径（如 `D:\CellLoom`），双击 **`CellLoom.bat`** 启动，保持控制台窗口打开。
4. 退出时在控制台按 `Ctrl+C`，或双击 **`CellLoom-Stop.bat`** 输入 `Y` 安全退出。

### macOS（Apple Silicon / Intel）
1. 下载对应架构的 `.tar.gz`（M1/M2/M3/M4 选 `arm64`，Intel 选 `x86_64`）。
2. 在「终端」校验并解压（因未做 Apple 开发者公证签名，首次运行前需清除一次隔离属性）：
   ```bash
   shasum -a 256 CellLoom-macOS-*.tar.gz
   tar -xzf CellLoom-macOS-arm64.tar.gz   # Intel 改为 x86_64
   xattr -dr com.apple.quarantine CellLoom-V3.6.0
   ```
3. 双击 `CellLoom-V3.6.0` 内的 **`CellLoom.command`** 启动；退出按 `Ctrl+C` 或双击 **`CellLoom-Stop.command`** 输入 `Y`。

启动后点击「载入完整电池示例」→「智能分析台」，即可体验循环、5 温 EIS、Arrhenius 与对称电池 CCD 全套示例数据，再到「一键交付」下载 5 表 Origin 总表或导出 PNG/SVG/PDF/TIFF 科研组图。更多操作见[新手操作指南](USAGE_GUIDE.md)。

## V3.6.0 核心更新

- **三端免安装支持**：同时提供 Windows x64、macOS Apple Silicon 与 macOS Intel 独立运行包；原件「只读打开」已适配 Windows、macOS（`open`）与 Linux（`xdg-open`）。
- **原生电池看板**：支持网格 / 列表 / 按配方组、实时搜索、跨配方组原子交换编号、多文件独立显示名与备注、只读打开/下载原件（SHA-256 校验）、一键切换是否计入统计。
- **科研多面板组图**：支持四联总览、倍率区间标注、分样品曲线、对数热图、阶跃极化拟合、`dQ/dV` 叠图与 2D DRT 热图，导出 **PNG / SVG / PDF / TIFF**。
- **高阶电化学与统计严谨性**：EIS 智能推荐电路（AICc）与参数误差 `±%`、自适应量级上限守卫；DRT L-Curve 自动选 `λ` 与尾解耦；循环老化 `EE%`、`ΔV` 与 `dV/dQ`；质量离群自动标注与 **Welch t-test / Hedges' g**；固态动力学 6 标签页（新增 CV 动力学 b 值 & Dunn NNLS 非负约束，GITT 升级为 `log₁₀ D` vs `E_eq` 散点折线图）。
- **蓝电 LAND `.cex` 说明**：仅 Windows 本机已安装 LANDdt（`LANDCex_x64.dll` 与 `LANHE.sys`）时可自动隔离读取；本包不附带任何厂商 DLL 或驱动，macOS 或无 DLL 环境请先从 LANDdt 导出 CSV/Excel。
- **修复 15 项关键 Bug**：涵盖 EIS `858 TΩ` 病态值守卫、嵌套并联 `r_total_ohm` 真实直流电阻、示例 EIS/CCD 默认可见性、首圈化成误报收敛、CCD 渐进式软短路检测等。

## 从旧版升级与试用范围

- **升级步骤**：先停服并完整备份旧版 `data` 文件夹，将 V3.6.0 解压到新目录。需要沿用数据时，在首次启动前把旧版 `data` 副本放在新版启动脚本旁，保留原目录（自动兼容 V3.5.1 / V3.5.2 数据库）。
- 当前版本未做代码签名 / Apple 公证。如遇系统或单位安全策略拦截，请先核验 SHA-256 并联系管理员。
- 默认纯离线，无需 API Key。联网 AI 会向选定服务发送问题和部分实验信息，未公开实验请保持离线。
- 不含 Ollama、模型权重或厂商 DLL/驱动。
- 反馈问题时请注明系统、架构、版本、操作步骤和已脱敏错误提示；公开 Issues 中请勿上传真实实验文件、配方、凭据或带个人信息的截图。

本仓库只提供安装包、校验文件和使用说明。
