# CellLoom（芯织）V3.7.2 — 项目全景介绍与完整试用说明

> **定位**：面向 AI4Science 的离线可信科研数据底座与证据链诊断智能体（以高校化学与新能源/全固态电池实验室为首个深度标杆）。
> **项目仓库**：https://github.com/xiehaosd/CellLoom （默认分支：`cellloom-v3`）

---

<a id="v37"></a>

## V3.7.2 零阻力迁移与细节打磨

- **表格组图零门槛**：在「科研绘图 · 导入表格」中，全部 6 种表格版式新增 **「一键载入示例表」**、**「下载 CSV 模板」（带 UTF-8 BOM 防 Excel 中文乱码）** 及 **「粘贴 Excel」** 文本框，并支持直接识别带 BOM / 表头空格的 CSV 与 Tab 分隔 TSV。
- **一键复制表格到 Excel / PPT / Origin**：循环汇总表、组间显著性表、EIS Lin-KK 与拟合明细、Arrhenius 关键指标、极化电导率汇总表与谱学峰位移表新增 **「复制表格」**（TSV 格式，直接粘贴即成规整单元格）。
- **记住你的使用习惯（localStorage）**：自动记住上次打开的课题、仪器增量扫描目录、Origin 直导纯净模式开关（且所有页面 `Origin 表` 按钮统一遵循该偏好，EIS 拟合后自动附带拟合曲线列）、以及科研绘图配色 / 格式 / 可编辑 SVG / 参比电极等选项。
- **更顺滑的新手体验**：替换原生浏览器 `prompt()`/`confirm()` 为清爽课题新建/删除弹窗；通用谱学工作区支持真正拖拽上传；导入弹窗补齐 `Esc` 关闭与「只读不改原件、随时导出无锁定」提示；命令栏缺少课题时提供一键「载入示例课题」按钮。

## V3.7.1 易用性与新手引导升级

- 新增「功能地图」三合一弹窗（18 张按目标直达卡片、传统软件速查对照、5 分钟新手通关路线）。
- 顶部 `Ctrl+K` / `⌘+K` 升级为可点击交互搜索下拉框，支持直接搜 `ZView` / `Origin` / `Illustrator` / `LAND` / `新威` / `Excel` 等旧软件别名直达。
- 「智能分析台」默认平铺展示全部 5 大分析模态，不再折叠固态动力学与通用谱学。
- 内置《零基础新手教程》：`BEGINNER_TUTORIAL.md`（对比传统软件，10 分钟轻松上手）。

## V3.7.0 出版级出图与二次加工升级

- **SVG 文字保留可编辑**（默认开启）：在「科研绘图」弹窗选 SVG 格式时默认保留 `<text>` 对象，可在 Adobe Illustrator / Inkscape 中双击直接改字；取消勾选可切回轮廓路径防乱码。
- **顶刊字体优先链**：优先调用 `Arial` / `Helvetica`（Wiley 优先 `Times New Roman`），缺失再自动回退 `DejaVu` 与中文字体。
- **Origin 直导纯净模式**（默认开启）：在一键交付页去掉空白占位 A 列，第 1 列即为有效 X 数据，拖入 OriginPro 无需手动删空列；保留原 3 行标签列模式兼容选项。
- **全模块 Origin 总表**：`EIS` 表同步导出拟合曲线与参数误差摘要；总表自动覆盖 `Cycling`、`Charge-Discharge`、`dQ-dV`、`EIS`、`Arrhenius`、`DRT`、`Symmetric-CCD`，并支持 `GITT-Diffusion`、`CV-Kinetics`、`Spectroscopy`、`Polarization-Summary`。
- **组会高频出图增强**：倍率图支持填理论比容量自动标 `C` 倍率与手工标签覆盖；循环图支持「隐藏未完成末圈飞点」「纯散点」「隐藏右轴 CE」「起止圈筛选」；支持参比电极标注（`vs. Li⁺/Li` / `vs. Li–In`）、`dV/dQ` 与老化双联图（`EE%` + `ΔV`）矢量导出、多阶梯极化一键算电导率 `σ` 汇总表、多样品并排共享色标平滑 2D DRT 热图、以及 XRD/拉曼出版级矢量图与 Origin 表导出。

## Windows 绿色版首次运行（V3.7.2）

[下载最新版](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-Win64.zip)，或前往[发布页](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest)在 Assets 中选择 `CellLoom-Win64.zip` 与 `SHA256SUMS.txt`。

将 ZIP 完整解压到一个可写的短路径，例如 `D:\CellLoom`。双击 `CellLoom.bat`，保留控制台窗口。首次启动可能需要数十秒。浏览器会在服务就绪后自动打开，如未打开，请复制窗口中的本机网址。默认端口 8765 被占用时，绿色版会自动选择空闲端口（也可通过环境变量 `CELLLOOM_PORT` 指定），请以控制台显示的地址为准。

点「载入完整电池示例」后进入「智能分析台」。示例默认已包含循环、5 温 EIS、Arrhenius 与对称电池 CCD 全套数据，可直接查看并导出多张工作表的 Origin 总表。体验示例不需要联网或 API Key。退出时可在控制台按 `Ctrl+C`，或双击同目录的 `CellLoom-Stop.bat` 输入 `Y` 安全退出（仅作用于当前目录由 `CellLoom.bat` 启动的独立实例，不会强杀其他进程）。备份前请先退出，再拷贝同目录下的 `data/`。绿色版不含源码仓库的公开样本集、厂商 DLL（如 `LANDCex_x64.dll`）、Ollama 或模型权重。下文第 3 节适用于源码部署。

## macOS 绿色版首次运行（V3.7.2）

支持 **Apple Silicon（M1/M2/M3/M4）** 与 **Intel（x86_64）**：
- Apple Silicon：[下载 CellLoom-macOS-arm64.tar.gz](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-macOS-arm64.tar.gz)
- Intel Mac：[下载 CellLoom-macOS-x86_64.tar.gz](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-macOS-x86_64.tar.gz)

在「终端」核对 `SHA256SUMS.txt` 并解压（未做 Apple 公证签名，首次运行前需清除一次隔离属性）：

```bash
shasum -a 256 CellLoom-macOS-*.tar.gz
tar -xzf CellLoom-macOS-arm64.tar.gz   # Intel 改为 x86_64
xattr -dr com.apple.quarantine CellLoom-V3.7.2
```

进入 `CellLoom-V3.7.2` 双击 **`CellLoom.command`** 启动（保持终端窗口打开），浏览器会自动打开本机地址；退出按 `Ctrl+C` 或双击 **`CellLoom-Stop.command`** 输入 `Y` 安全退出。macOS 可使用除蓝电原生 `.cex` 直读（依赖 Windows 闭源 DLL）外的全部功能；蓝电用户请先从 LANDdt 导出 CSV 或 Excel。

## V3.6.0 新功能亮点

- **原生电池看板（数据与配方）**：支持「网格 / 列表 / 按配方组」三种视图与实时搜索；每个课题自动分配最小可用正整数编号并支持跨配方组原子互换编号；同一电池多个测试文件可分别设置显示名称与备注；点击「原始数据」只读打开留存副本（打开前校验 SHA-256），也可下载原件；支持一键切换「计入统计（是/否）」，无需先填质量即可排除异常/陪测电芯。
- **蓝电 LAND `.cex` 原生隔离读取**：在「批量导入数据」中选择「自动识别」或「充放电循环 / 倍率」时，程序会在独立子进程中调用本机安装的 `LANDCex_x64.dll` / `LANHE.sys`（自动查找 LANDdt 安装目录、`D:\LAND`、`C:\LAND` 或环境变量 `CELLLOOM_LAND_DIR`）。本包不分发厂商 DLL 与驱动；解析失败不会将 `.cex` 误作 EIS 文本，无 DLL 时请从 LANDdt 导出 CSV 或 Excel。
- **科研多面板组图工作台**：支持四联总览（`overview`）、循环对比与倍率台阶（`comparison`）、分样品曲线（`profiles`）、共享色标对数热图（`matrix`）、阶跃极化拟合（`polarization`）、`dQ/dV` 叠图（`derivative`）与 2D 变温 DRT 热图（`drt_map`），一键导出 **PNG / SVG / PDF / TIFF**。
- **高阶电化学与统计严谨性**：
  - **EIS 智能诊断**：基于 Jacobian 协方差输出各参数相对标准误差 `±%` 与简化卡方 `χ²_red`；支持 AICc 自动推荐最优等效电路、基于 `max |Z|` 的自适应量级上限守卫与真实等效直流总电阻计算。
  - **DRT 升级**：支持 L-Curve 最大曲率自动选 `λ` 与低频电容/扩散尾解耦。
  - **循环老化与差分电压**：新增能量效率 `EE (%)`、电压滞后 `ΔV (mV)`、中值电压衰减、估算 DCIR、`dQ/dV` 峰距漂移与 `dV/dQ` (DVA) 双模式，边界导数尖刺自动裁切，CE 右轴遇到 `<80%` 点时自动下延显示。
  - **组内离群与显著性检验**：平行组样本 `≥3` 且质量偏离中位数 `>35%` 时自动标记 `mass_outlier` 并剔除出最优评比；组间自动计算 **Welch t-test** `p` 值与 **Hedges' g** 效应量。
  - **固态动力学 6 标签页**：DC 极化、ESW、GITT（科研标准 `log₁₀(D_Li+)` vs `E_eq` 散点折线图 + 逐脉冲诊断表）、**CV 动力学（b 值 & Dunn 分解，含分电位 NNLS 非负物理约束）**、分段 Arrhenius、软包 N/P 与原位压力。

## V3.5 从仪器文件到课题交接

### 导入仪器数据

在「数据与配方」选好课题，打开「批量导入数据」。先用一个文件核对表头、单位和电流符号，再批量处理同批文件。

| 文件来源 | 操作与核对 |
| --- | --- |
| 蓝电 LAND `.cex` | 将可信的 GPL 插件另装到 `plugins/land_cex_converter/cex_to_land.py`。桥接层通过 `subprocess` 传入文件路径，读取标准输出中的 LAND CSV。插件以当前用户权限执行，进程隔离不提供沙箱。没有插件时从 LANDdt 导出 CSV 或 Excel。 |
| VersaStudio `.par`、ZPlot `.z`、Gamry `.dta` | 拖入文件，复核识别结果。阻抗谱核对频率、实部、虚部及符号，时序曲线核对秒、伏、毫安。 |
| DH/CS/CHI 工作站文本 | 极化、LSV、CV、GITT 可选「工作站动力学」，阻抗数据选 EIS。非标准列名按下面的映射步骤处理。 |

- **5 秒自定义列映射**。选择 CSV、TXT 或 TSV，在预览中指定测试类型、物理量及单位，忽略无关列。在「记住为本机仪器模板」填写名称，点「应用列映射并入库」。下次看到模板命中提示时，先检查仪器是否改过单位。
- **仪器目录增量扫描**。填入后端所在电脑的导出目录，点「扫描新增」。系统只读扫描，用 SHA-256 排除当前课题已有内容和重复文件。勾选已写完的文件后导入。下批文件生成后再次扫描。

### 固态动力学与 EIT 扩展

在「智能分析台」打开固态动力学，或按 Ctrl+K 输入“极化”。「一键加载 EIT 固态电池示例数据」会重置所有标签。换成实测数据时，先替换示例参数，上传只更新当前分析。

| 分析 | 输入和读数 |
| --- | --- |
| DC 极化 | 上传时间、电压、电流，填厚度和直径，查看电子电导率 σ_e。输入总电导率（S/cm）后查看 t_ion。锂离子迁移数另见下方 API。 |
| ESW 稳定窗口 | 上传 LSV 电位和电流，核对电极直径及阈值（μA/cm²）。分别查看氧化、还原起始电位，记录采用阈值法还是切线法。 |
| GITT 扩散系数 D_Li+ | 上传包含脉冲和静置段的时序数据，填活性质量、摩尔质量、摩尔体积和直径。逐段检查 √t 拟合的 R² 与告警，再解读 log₁₀ D。 |
| 分段 Arrhenius | 无表头粘贴多行 `温度(°C),晶内电阻(Ω),晶界电阻(Ω),界面电阻(Ω)`，例如 `25,42,68,115`。至少给出两个不同温度，核对几何参数后重新计算，分别查看 Ea_bulk、Ea_gb、Ea_ct。 |
| 软包 N/P 与电芯级能量密度 | 输入正负极活性质量及比容量求 N/P。用放电能量（mWh）、电芯总重（g）和总体积（cm³）核算 Wh/kg 与 Wh/L，注意区分活性材料与整芯口径。 |
| 原位堆叠压力 | 在软包页逐行粘贴 `时间(s),电压(V),压力(MPa)`，不带表头。对照电压查看周期性呼吸幅度。首尾荷电状态一致时才用压力差估计不可逆漂移。 |

**本地 API 操作**。运行后打开 [FastAPI 交互文档](http://127.0.0.1:8765/docs)，展开下列 POST 路由，点 Try it out，填入 JSON 后执行。时序数组须等长并逐点对齐。

- **Bruce–Vincent t_Li+** 用 `/api/kinetics/dc_polarization`。提供 `test_id` 或 `time_s`、`current_ma`、`voltage_v`，补充极化前后界面电阻 `r0_ohm` 与 `rss_ohm`，读取 `t_li_plus`。
- **CV b 值与 Dunn 分解** 用 `/api/kinetics/cv`。在 `cv_curves` 中放入至少两条不同扫速的曲线，每条填写 `scan_rate_mv_s`、`voltage_v`、`current_ma`、`area_cm2`。核对峰电流拟合与各扫速电容贡献率。
- **自放电与浮充漏电** 用 `/api/eit/self_discharge`。提供静置时间 `time_s`、电压 `voltage_v`，分析浮充时补充 `current_ma`。有静置前后容量时填写 `rest_cap_before_mah` 与 `rest_cap_after_mah`。

### 交接、附件与 Windows 绿色包

1. 在「数据与配方」点电芯行的「附件」，选择 SEM、TEM、照片或笔记标签，上传 PNG、JPEG、WebP 或 PDF（单文件上限 20 MiB）。可按电芯查看和删除附件。
2. 在「一键交付」点「一键全套多 Sheet 总表」下载 Origin 工作簿。各表前三行是长名称、单位和备注，数据从第 4 行开始。
3. 点「导出当前课题包」得到 `.cellloom.zip`。包中有课题元数据、原始文件与 Parquet，保留文件名和实验内容。分享前检查隐私，另行移交电芯附件。接收方点「导入他人课题包」，导入会生成新 ID，完成后核对电芯、测试数量及原始记录。
4. 制作 Windows 绿色免安装包时，先按第 3.2 节构建前端，再在根目录运行 `powershell.exe -File .\scripts\build_portable_win.ps1`。制作时需联网下载嵌入式 Python 和依赖（也可传入 `-PythonEmbedZip` 与 `-BuilderPython`）。用 `Get-FileHash .\dist\CellLoom-Win64.zip` 与 `dist/SHA256SUMS.txt` 比对。解压至可写目录，双击 `CellLoom.bat` 启动，双击 `CellLoom-Stop.bat` 安全退出。运行数据保存在解压目录的 `data/`，请分发原始构建包。

---

## 一、项目全景介绍：为什么做 CellLoom？

### 1.1 高校化学与电池实验室的 4 大现实痛点
1. **多仪器格式地狱**：实验室混用蓝电（LAND）、新威（Neware `.nda`/`.ndax`）、辰华（CHI660E）、BioLogic 等设备，上位机封闭老旧，无法跨品牌同图对比，中文 GB18030/GBK 编码与尾部多逗号/多 Tab 陷阱频发。
2. **手工换算与成图断链**：测试机上漏填/错填活性物质量（mg）、活性物占比或压片厚度极为常见；在 Excel 手算、复制到 Origin 画图再贴进 PPT 后，图片与原始文件、配方条件、堆叠压力完全断链，导师或审稿人追问异常点来源时极难回溯。
3. **高阶电化学分析耗时**：全固态电池常用的“5 温度点变温 EIS → ZView 逐个拟合 → Excel 算电导率 → Origin 拟阿伦尼乌斯活化能 Ea”耗时长达 30–45 分钟；传统软件不自带 DRT（弛豫时间分布）和对称电池 CCD 软短路自动判别。
4. **科研 AI 落地两难**：未发表顶刊/专利配方不敢上传公有云 SaaS；而直接把数据交给通用大模型极易产生编造数值和虚构结论的幻觉，同时零散的实验文件无法沉淀成标准机器学习训练集。

### 1.2 CellLoom 相对传统实验软件的核心优势

| 对比维度 | 蓝电 LANDdt / 新威 BTSDA / CHI | OriginPro / Excel | ZView / ZSimpWin | **CellLoom V3.6** |
| :--- | :--- | :--- | :--- | :--- |
| **跨品牌统一对比** | 封闭单品牌，仅 Windows | 需逐个导出再人工拼表 | 仅单条 EIS | **蓝电 + 新威 + CHI + BioLogic 统一同屏对比** |
| **质量/几何无损重算** | 改参数繁琐或需重导 | 改错公式整表报废 | 手工抄电阻算电导率 | **底层仅存绝对物理量 Parquet，行内改质量/片厚毫秒级无损重算** |
| **高阶电化学套件** | 极弱 | 需手写脚本或买插件 | 无 DRT，批量拟合慢 | **Lin-KK 校验、多电路拟合、一键阿伦尼乌斯 Ea、DRT 反演、平滑 dQ/dV、CCD 软短路判别** |
| **科研诚信与溯源** | 无条件核查与平行统计 | 成图即断链 | 无配方关联 | **点击任意数据点直达原表行号；跨组压力/温度/电压/载量未对齐自动标黄；异常只标旗不删点** |
| **数据安全与 AI 赋能** | 无 AI | 无 AI | 无 AI | **纯离线 / 联网双模式；强制脱敏 + 证据编号锚定 + 伪造编号与编造数值拦截** |
| **无缝衔接与数据资产** | 截图丑 | 排版强但清洗极耗时 | 图丑 | **一键导出 Origin 三行表头 `.xlsx` + Nature/ACS/Wiley 600 DPI 图 + 组会汇报 + AI4Science 训练集 ZIP** |

---

## 二、工作区与双模式 AI 功能一览

1. **总览与配方管理**：按 `课题 → 配方组 → 平行电池 → 测试文件` 管理；跨组电压窗口/堆叠压力/温度/面载量（>20% 差异）未对齐自动黄色告警；支持 Excel 装配表直接批量粘贴电池；行内修改活性物质量/直径实时无损重算。
2. **循环与曲线分析**：循环 + CE 双轴（支持平行电池 `Mean ± SD`）、倍率台阶自动切分统计、指定圈充放电曲线（如 `1, 2, 10, 50`）、Savitzky-Golay 防噪平滑 `dQ/dV`；异常圈红点提示，点击图上任意点滑出原表行号与 SHA-256 溯源抽屉。
3. **对称电池与 CCD**：长周期电压-时间曲线（极值保留降采样）+ 极化过电位包络线（mV）+ 3 段自动/自定义局部放大子图 + 阶梯电流软/硬短路自动检测（精准定位 `ccd_ma_cm2`、短路时刻与 `source_row` 回查）。
4. **EIS 与全固态电导率**：CHI / BioLogic / 3 列文本自动识别与符号规范化；Lin-KK 稳态检验灯；4 套电池/固态电路（含 CPE 与 Warburg）批量复数拟合；输入压片厚度与模具直径一键求解阿伦尼乌斯活化能 `Ea`（eV）与室温电导率 `σ(25°C)`（mS/cm）；一键高斯 RBF Tikhonov NNLS DRT 反演（可调正则 λ）。
5. **通用化学/材料谱学（XRD / Raman / FT-IR / UV-Vis）**：批量拖入两列 X-Y 文本，实时调 ALS 稀疏矩阵去基线、4 种归一化、瀑布叠图偏移，自动寻峰并计算相对基准谱的主峰位移 `Δx`。
6. **科研体检与四重导出**：集中列出非破坏性异常标旗与回查入口；一键导出 Origin 三行表头 `.xlsx`、Nature/ACS/Wiley 顶刊图件（8.3/17.5 cm，SVG/PDF/600 DPI TIFF）、Markdown 组会汇报、LL24 脱敏复核任务包、AI4Science FAIR 训练集 ZIP（`dataset.parquet` + `dataset.jsonl` + `DATA_DICTIONARY.md`）。
7. **双模式可验证 AI 科研助手（🔒 纯离线 ⇄ 🌐 联网 AI）**：默认纯离线安全模式（硬拦截公网请求，支持本机 Ollama 与离线演示回放）；可随时切换联网模式接入 DeepSeek / Qwen / 校内 OpenAI 兼容 API（自动脱敏 + Key 永不明文回传），支持自然语言工具路由、可点击 `[C1]`/`[F1]`/`[D:18]` 溯源胶囊、证据锚定得分与伪造编号/数值拦截、中/英文顶刊 Figure Caption 生成。

---

<a id="install"></a>

## 三、安装与启动指南

### 3.1 Windows 一键启动（环境已就绪）
1. 双击 `scripts/start_win.bat`，等待 3 秒浏览器自动打开 **`http://127.0.0.1:8765`**。
2. 停止服务直接关闭弹出的 `CellLoom API` 控制台窗口即可。
3. 可通过环境变量 `CELLLOOM_DATA_DIR` 指定本地数据库存储路径（默认 `backend/data/`）。

### 3.2 新电脑从 GitHub 克隆部署
```powershell
git clone -b cellloom-v3 https://github.com/xiehaosd/CellLoom.git CellLoom
cd CellLoom

# 1. 创建 Python 3.12 虚拟环境并安装依赖
py -3.12 -m venv backend\.venv
backend\.venv\Scripts\python.exe -m pip install fastapi uvicorn python-multipart pydantic duckdb pandas pyarrow numpy scipy openpyxl python-calamine NewareNDA matplotlib pytest httpx

# 2. 构建前端静态资源到 backend/static
cd frontend
npm ci
npm run build
cd ..

# 3. 运行自动化回归验收
cd backend
.\.venv\Scripts\python.exe -m pytest -q
cd ..

# 4. 启动工作台
.\scripts\start_win.bat
```

---

## 四、5 大真实场景分步试用说明

### 场景 1：内置示例课题全链路体验
1. 点击左侧 **「载入电池模拟示例」** → 在「总览与配方管理」查看跨组堆叠压力未对齐黄色告警。
2. 点击 `Base-01` 右侧 **「修改质量」** 将活性物质量减半并保存 → 切到「循环与曲线分析」可见比容量实时翻倍。
3. 依次体验「循环 + CE 双轴」（勾选/取消 `平行电池 Mean ± SD`、点击 `Base-02` 第 18 圈红点拉出原表溯源抽屉）、「倍率台阶」、「指定圈充放电（1, 2, 10, 50）」、「平滑 dQ/dV」。
4. 点击右上角 **「导出 Origin 三行表头表」** 与 **「顶刊矢量图」**（Nature / 单栏 8.3 cm / SVG 或 600 DPI TIFF）。

### 场景 2：全固态变温 EIS 阿伦尼乌斯 / DRT & 对称电池 CCD
1. 切到 **「EIS 与固态电导率」**，选择 `R0-p(R1,CPE1)-p(R2,CPE2)-W1`，保持压片厚度 `0.8 mm`、模具直径 `10.0 mm`，点击 **「一键拟合 + 算 Ea」**（约 2–3 秒输出 5 温拟合曲线、室温电导率 `~1.85 mS/cm`、`Ea ~ 0.340 eV`、`R² > 0.999`）。
2. 点击 **「一键算 DRT」** 查看弛豫时间分布峰，可切换 λ 对比分辨率。
3. 切到 **「对称电池与 CCD」** 查看 `1.00 mA/cm²` 软短路自动标定、点击回查原表行号、查看过电位包络线与 3 段局部放大图。

### 场景 3：用 `sample_data/public/` 7 份真实公开仪器文件实测
新建空白课题 → 点 **「批量导入数据」**，直接拖入以下真实公开文件：
- 蓝电：`zenodo_landt_grigr2032_25c.csv`、`zenodo_landt_grigr2032_25c.txt`
- 新威：`navani_test.ndax`、`navani_test.nda`
- EIS：`impedance_chi_exampleData.txt`（CHI660E）、`impedance_exampleData.csv`、`pydrt_LIB_data.txt`（锂电 DRT 实测）

> 文件名命名如 `NCM811_FEC2_1.85mg_#1.xlsx` 或 `LPSC_45C_EIS.txt` 可自动提取配方组、电池号、活性物质量与温度。

### 场景 4：通用化学/材料谱学（XRD / Raman / FT-IR / UV-Vis）
切到 **「通用谱学 (XRD/Raman)」** → 点 **「载入 NCM811 XRD 峰位移示例」**，体验 ALS 去基线开关、归一化切换、瀑布偏移滑块与主峰位移 `Δ(2θ)` 表；也可批量上传自己的 `.xy/.txt/.csv`。

### 场景 5：双模式 AI 科研助手 & AI4Science 训练集导出
- **纯离线演示**：保持顶栏 **🔒 纯离线安全模式** → 点 **「证据链 AI 助手」** → 输入 `绘制第1、10、50圈的dQ/dV曲线` 体验自然语言路由 → 勾选 `离线演示回放` 点 **「证据链失效诊断」** 与 **「EN Caption」**，点击 `[F1]` 胶囊直达原表行号。
- **联网接 API / 本机 Ollama**：点击顶栏模式胶囊，选择 `DeepSeek API`、`通义 Qwen` 或 `本机 Ollama（纯离线）` 预设，填入模型与 Key（保持自动脱敏勾选），取消 `离线演示回放` 即可调用真实大模型并体验防幻觉核验（拦截伪造编号与未经核实数值）。
- **AI4Science 导出**：在 **「一键交付」** 点击 **「导出 AI4Science 数据包 (.zip)」**，解压后可用 `pandas.read_parquet("dataset.parquet")` 直接读取宽表训练模型。

---

## 五、常见问题（FAQ）
- **端口 8765 冲突**：关闭旧的 `CellLoom API` 窗口，或修改 `scripts/start_win.bat` 中的 `PORT=8765`。
- **离线模式调用公网 API 返回 HTTP 403**：这是安全护栏生效（防止涉密实验数据意外外传），请切至联网模式、改用本机 Ollama 或勾选离线演示回放。
- **整机备份**：停止服务后备份整个数据目录。备份可能含 AI 配置和凭据，请妥善保管。课题交接请使用上面的导出功能。


## 升级与数据安全说明

1. 先停机并备份旧版整个 `data/` 目录（其中包含 DuckDB、原始文件、Parquet 以及可能的 AI 配置），将 V3.7.2 新包解压至新目录，保留旧目录备查。
2. 需要沿用旧数据时，在首次启动前将旧版 `data/` 副本复制到新版启动脚本旁。V3.7.2 向下兼容 V3.5 / V3.6 / V3.7.x 备份库。
3. 导出前建议先在「数据与配方」核对统计范围开关与活性物质量（mg）。只要仍有纳入统计的循环电池缺少质量，课题总表与组会报告将统一使用绝对容量 `mAh`。
4. `.cellloom.zip` 课题交接包包含自定义编号、文件别名、备注、统计范围开关与原始文件，不含电芯附件（SEM/TEM/PDF 需另行移交）。
5. 蓝电原生 `.cex` 解析仅读取本机已安装的 `LANDCex_x64.dll` 与 `LANHE.sys`，程序包不附带任何厂商 DLL 或实验数据。
