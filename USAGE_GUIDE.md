# CellLoom V3.7.1 新手操作指南

> 完整图文对照版见同目录 **[《零基础新手教程：对比传统软件，10 分钟轻松上手》](BEGINNER_TUTORIAL.md)**。

第一次试用的目标是用示例课题完成循环/阻抗/对称电池查看、找到一个异常数据点并回查原始记录，再导出一份 Origin 多表工作簿与一张科研组图。

## 1. 下载、核对、启动与退出

- **Windows x64**：[CellLoom-Win64.zip](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-Win64.zip)（`138.31 MiB`）
- **macOS Apple Silicon（M1/M2/M3/M4）**：[CellLoom-macOS-arm64.tar.gz](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-macOS-arm64.tar.gz)（`135.04 MiB`）
- **macOS Intel（x86_64）**：[CellLoom-macOS-x86_64.tar.gz](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-macOS-x86_64.tar.gz)（`144.52 MiB`）

也可前往[发布页](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest)展开 Assets 下载对应压缩包与 `SHA256SUMS.txt`。核对哈希不一致时请勿运行。

**Windows 启动与退出**：
```powershell
Get-FileHash .\CellLoom-Win64.zip -Algorithm SHA256
```
右键「全部解压」到可写短路径（例如 `D:\CellLoom`），双击 **`CellLoom.bat`** 启动并保持控制台窗口打开。退出时按 `Ctrl+C` 或双击 **`CellLoom-Stop.bat`** 输入 `Y` 安全退出。

**macOS 启动与退出**：
```bash
shasum -a 256 CellLoom-macOS-*.tar.gz
tar -xzf CellLoom-macOS-arm64.tar.gz   # Intel 改为 x86_64
xattr -dr com.apple.quarantine CellLoom-V3.7.1
```
进入 `CellLoom-V3.7.1` 双击 **`CellLoom.command`** 启动（因未做 Apple 公证签名，上面 `xattr` 命令仅需首次执行一次）。退出时按 `Ctrl+C` 或双击 **`CellLoom-Stop.command`** 输入 `Y` 安全退出。

程序在本机启动服务并用浏览器打开工作台，无需另装 Python、Node.js 或数据库。默认端口 `8765` 若已占用，会自动选择空闲端口（也可通过 `CELLLOOM_PORT` 指定），请以控制台显示的网址为准。macOS 支持除蓝电原生 `.cex` 直读（依赖 Windows 闭源组件）外的全部功能。

## 2. 用内置示例完成第一次分析

| 步骤 | 操作 | 应看到的结果 |
| --- | --- | --- |
| 载入课题 | 点「载入完整电池示例」 | NCM811 电解质界面改性对照课题，默认包含循环、5 温 EIS、Arrhenius 与对称电池 CCD 全套示例数据。 |
| 体验电池看板 | 在「数据与配方」切换「网格 / 列表 / 按配方组」 | 跨配方组按编号排序、搜索、编辑别名与备注、一键切换「计入统计（是/否）」。 |
| 核对异常 | 进入「智能分析台」的循环分析，找到 Base-02 第 18 圈附近的标记 | 首圈化成不再误报，第 18 圈异常跌落完整显示（CE 低于 80% 自动下延右轴），点开可溯源原表行号。 |
| 比较曲线与统计 | 选第 1、10、50 圈，查看充放电、`dQ/dV` / `dV/dQ` 与老化指标 | 查看能量效率 `EE%`、电压滞后 `ΔV` 以及组间 Welch t-test / Hedges' g。 |
| 智能 EIS 与 DRT | 切换到 EIS 标签页，体验回路推荐与拟合，再运行 DRT | 查看参数误差 `±%`、自适应量级上限守卫与 L-Curve 自动选 `λ`。 |
| 导出总表与组图 | 点「一键交付」→「一键全套多 Sheet 总表」或顶刊组图 | 下载含 `Cycling`、`Charge-Discharge`、`dQ-dV`、`EIS`、`Arrhenius` 5 张标准三行表头工作表的 XLSX，以及 PNG/SVG/PDF/TIFF 科研组图。 |

**再试一个小实验**：记下示例电池 Base-01 的活性物质量，减半后保存。选用 `mAh/g` 查看比容量，数值应约为原来的两倍。完成后改回原值，不要在真实课题上做这个练习。

## 3. 体验固态动力学与软包工具（6 标签页）

在「智能分析台」展开「更多模态」，选择「固态动力学 / 软包」，点「一键加载 EIT 固态电池示例数据」：

- **DC 极化**：输入厚度和直径，查看电流趋稳过程及电子电导率。计算离子迁移数需提供总电导率。
- **ESW**：比较氧化和还原起始电位，注意记录阈值法参数。
- **GITT**：升级为科研标准 `log₁₀(D_Li+)` vs 平衡电位 `E_eq (V)` 散点折线图，附逐脉冲拟合诊断表。
- **CV 动力学（新增）**：支持多扫速 b 值与 Dunn 分解，提供分电位 NNLS 非负物理约束开关，避免电容贡献率超过 100%。
- **分段 Arrhenius**：比较晶内、晶界及界面电阻活化能。
- **软包 N/P 与原位压力**：区分活性材料与整芯能量密度，核查首尾荷电状态一致后再解读压力差。

## 4. 导入自己的实验数据与电池看板管理

1. 在「数据与配方」新建独立课题。先用一个已完成写入、允许使用的文件试导入，保留原始文件备份。
2. 支持蓝电 CSV/Excel、新威 NDA/NDAX、VersaStudio PAR、ZPlot Z、Gamry DTA、DH/CS/CHI 工作站文本。相同课题按 SHA-256 查重，发现重复时整批不会写入。
3. **蓝电原生 `.cex`**：如果本机已安装 LANDdt，程序会查找其安装目录、`D:\LAND`、`C:\LAND` 或环境变量 `CELLLOOM_LAND_DIR` 中的 `LANDCex_x64.dll` 与 `LANHE.sys` 并隔离读取。本包不附带厂商 DLL 或驱动；未安装时请从 LANDdt 导出 CSV 或 Excel。
4. 遇到非标表头可用「5 秒自定义列映射」保存为本机模板；连续产出的导出目录可用「仪器目录增量扫描」。
5. **编号、别名与原件**：点击数字可修改或跨组互换编号；点击文件名可分别编辑显示名称与备注；点击「原始数据」在 SHA-256 校验通过后用默认程序只读打开副本，或在「编辑」中下载原件。
6. 未填活性物质量时先看绝对容量 `mAh`；只要仍有纳入统计的循环电池缺少质量，总表和组会报告就会统一使用 `mAh`。

## 5. 数据、AI 与交接

- 默认纯离线即可完成全部基础与高阶分析、组图和报表导出。Ollama 程序、模型权重及联网 API 账号需自行准备。
- 联网 AI 会向选定服务发送问题与部分实验摘要；未公开数据请保持离线，AI 建议需由实验人员复核。
- 在电芯行点「附件」可管理 SEM、TEM、照片与 PDF。交接时在「一键交付」导出 `.cellloom.zip`（含自定义编号、别名、备注、统计开关与原始文件，不含电芯附件），接收方在同一页面导入。
- 停机后备份整个 `data` 文件夹，里面可能含 AI 配置，请妥善保管，切勿上传到公开平台。

## 6. 从旧版升级与常见问题

升级前先停服并完整备份旧版 `data` 文件夹，将 V3.6.0 解压到新目录。如需沿用旧数据，首次启动前把 `data` 备份副本放到新版 `CellLoom.bat` 旁，程序会自动兼容 V3.5.1 / V3.5.2 数据库并保留原目录。

| 现象 | 处理方法 |
| --- | --- |
| 解压后没有 CellLoom.bat | 检查下载的是否为 Assets 中的 `CellLoom-Win64.zip`。Source code 只含说明文件。 |
| 浏览器打开的是旧版 | 保持控制台运行，复制本次窗口实际显示的完整网址，勿沿用旧端口。 |
| `CellLoom-Stop.bat` 提示未找到实例 | 仅支持退出同一目录下由 `CellLoom.bat` 启动的独立实例，否则请在原控制台按 `Ctrl+C`。 |
| 导入 `.cex` 提示不可用 | 确认本机已安装 LANDdt（含 `LANDCex_x64.dll` 与 `LANHE.sys`），或从 LANDdt 导出 CSV/Excel。 |
| 启动失败 | 确认完整解压到有写权限的短路径；如单位安全策略拦截，请先校验 SHA-256 并联系管理员。 |

如需反馈，请只提供系统版本、可复现步骤和已脱敏的错误信息。
