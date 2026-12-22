# CellLoom 芯织 · 实验室试用版

**[下载 Windows x64 免安装版（V3.6.0）](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-Win64.zip)**　·　[新手操作指南](USAGE_GUIDE.md)　·　[版本说明与校验文件](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest)

当前版本 **V3.6.0**。CellLoom 是电池与电化学实验室的本地可信分析与科研出图工作台。可以比较多颗电池的循环老化与极化表现、管理编号/别名/原件、回查异常数据、智能拟合阻抗谱与 DRT，并一键导出 Origin 工作簿与出版级多面板组图。第一次试用只需内置示例，无需仪器文件、API Key 或开发环境。

## 第一次打开

1. 用 Windows 64 位电脑点击上方下载链接，选择 **CellLoom-Win64.zip**（`138.28 MiB`）。GitHub 的绿色 Code 按钮和 Source code 压缩包只包含说明文档。
2. 需要校验完整性时，对比同一发布页的 `SHA256SUMS.txt`：
   ```powershell
   Get-FileHash .\CellLoom-Win64.zip -Algorithm SHA256
   ```
3. 右键选「全部解压」，放到可写的短路径，例如 `D:\CellLoom`。请勿在压缩包中直接启动。
4. 双击 **CellLoom.bat**，保持控制台窗口打开。若浏览器没有自动启动，请复制控制台显示的 `http://127.0.0.1:端口号/` 到浏览器。
5. 点击「载入完整电池示例」→「智能分析台」，可直接查看循环、5 温 EIS、Arrhenius 与对称电池 CCD 全套示例数据，再到「一键交付」下载 5 表 Origin 总表或导出 PNG/SVG/PDF/TIFF 科研组图。更多操作见[新手操作指南](USAGE_GUIDE.md)。
6. 结束时在控制台按 `Ctrl+C`，或双击同目录的 **CellLoom-Stop.bat** 输入 `Y` 安全退出（仅作用于当前目录启动的独立实例）。备份前请先停止服务，再复制同目录的 `data` 文件夹。

## V3.6.0 核心更新

- **原生电池看板**：支持网格 / 列表 / 按配方组、实时搜索、跨配方组原子交换编号、多文件独立显示名与备注、只读打开/下载原件（SHA-256 校验）、一键切换是否计入统计。
- **科研多面板组图**：支持四联总览、倍率区间标注、分样品曲线、对数热图、阶跃极化拟合、`dQ/dV` 叠图与 2D DRT 热图，导出 **PNG / SVG / PDF / TIFF**。
- **高阶电化学与统计严谨性**：EIS 智能推荐电路（AICc）与参数误差 `±%`、自适应量级上限守卫；DRT L-Curve 自动选 `λ` 与尾解耦；循环老化 `EE%`、`ΔV` 与 `dV/dQ`；质量离群自动标注与 **Welch t-test / Hedges' g**；固态动力学 6 标签页（新增 CV 动力学 b 值 & Dunn NNLS 非负约束，GITT 升级为 `log₁₀ D` vs `E_eq` 散点折线图）。
- **蓝电 LAND `.cex` 隔离读取**：本机如已安装 LANDdt（`LANDCex_x64.dll` 与 `LANHE.sys`），可自动调用并隔离读取 `.cex`；本包不附带任何厂商 DLL 或驱动，未安装时请从 LANDdt 导出 CSV/Excel。
- **安全退出工具**：新增 `CellLoom-Stop.bat`，方便安全停止当前目录下的独立实例。
- **修复 15 项关键 Bug**：涵盖 EIS `858 TΩ` 病态值守卫、嵌套并联 `r_total_ohm` 真实直流电阻、示例 EIS/CCD 默认可见性、首圈化成误报收敛、CCD 渐进式软短路检测等。

## 从旧版升级与试用范围

- **升级步骤**：先停服并完整备份旧版 `data` 文件夹，将 V3.6.0 解压到新目录。需要沿用数据时，在首次启动前把旧版 `data` 副本放在新版 `CellLoom.bat` 旁，保留原目录（自动兼容 V3.5.1 / V3.5.2 数据库）。
- 仅提供 Windows x64 绿色包。当前版本未做代码签名。如遇单位安全策略拦截，请联系管理员核验。
- 默认纯离线。首次体验建议使用模拟数据。联网 AI 会向选定服务发送问题和部分实验信息，未公开实验请保持离线。
- 不含 Ollama、模型权重或厂商 DLL/驱动。
- 反馈问题时请注明版本、操作步骤和错误提示。公开 Issues 中请勿上传真实实验文件、配方、账号凭据或带个人信息的截图。

本仓库只提供安装包、校验文件和使用说明。
