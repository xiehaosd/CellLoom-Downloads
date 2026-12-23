# CellLoom V3.7.2（芯织）

面向电池与电化学实验室的本地可信分析与科研出图工作台。V3.7.2 在 V3.7.0/V3.7.1 出版级出图与新手引导基础上，聚焦 **「低阻力迁移体验」**（不堆砌新功能，打磨日常搬家痛点：记住用户偏好、一键复制表格到 Excel/PPT、内置 CSV 模板与示例及 Excel 直粘、全站统一 Origin 直导偏好与清爽弹窗）。

完整变更见 [CHANGELOG_V3.7.md](CHANGELOG_V3.7.md)。

## 核心亮点

- **二次加工零阻力**：SVG 文字默认保留可编辑（`svg.fonttype = 'none'`），优先 `Arial / Helvetica`（Wiley 优先 `Times New Roman`），Origin 导出新增无空白占位 A 列直导纯净模式。
- **全模块 Origin 总表**：EIS 工作表附带拟合曲线与误差摘要；总表自动覆盖 `Cycling`、`Charge-Discharge`、`dQ-dV`、`EIS`、`Arrhenius`、`DRT`、`Symmetric-CCD`，并支持 `GITT-Diffusion`、`CV-Kinetics`、`Spectroscopy`、`Polarization-Summary`。
- **组会高频出图升级**：倍率图自动换算标注 `C` 倍率、循环图隐藏未完成末圈飞点/纯散点/起止圈筛选、参比电极 `vs. Li⁺/Li` / `vs. Li–In` 切换、`dV/dQ` 与老化双联图矢量导出、多阶梯极化一键算电导率 `σ` 汇总表、多样品并排共享色标平滑 2D DRT 热图、XRD / 拉曼矢量导出。
- **三端免安装**：同时提供 **Windows x64**、**macOS Apple Silicon（M1–M4）** 与 **macOS Intel** 独立运行包。

## 本地运行与测试

```powershell
# 1. 后端测试
cd backend
$env:CELLLOOM_DATA_DIR = "$env:TEMP\cellloom_v37_test"
python -m pytest -q

# 2. 构建前端
cd ..\frontend
npm ci
npx tsc --noEmit
npm run build

# 3. 启动服务
cd ..\backend
$env:CELLLOOM_DATA_DIR = ".\data"
python -m uvicorn app.main:app --host 127.0.0.1 --port 8765
```

> 默认离线运行，无需 API Key。本仓库不包含任何厂商 DLL、真实实验原档或模型权重。
