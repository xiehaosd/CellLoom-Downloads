# CellLoom 芯织 · 实验室试用版

当前版本 **V3.7.0**（同时提供 **Windows x64**、**macOS Apple Silicon** 与 **macOS Intel** 免安装绿色版）。

| 平台 | 直链下载 | 校验与说明 |
| --- | --- | --- |
| Windows x64 | **[下载 CellLoom-Win64.zip](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-Win64.zip)** (`138.29 MiB`) | [版本说明与 SHA256SUMS.txt](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest) |
| macOS Apple Silicon（M1–M4） | **[下载 CellLoom-macOS-arm64.tar.gz](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-macOS-arm64.tar.gz)** (`135.00 MiB`) | [新手操作指南](USAGE_GUIDE.md) |
| macOS Intel（x86_64） | **[下载 CellLoom-macOS-x86_64.tar.gz](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-macOS-x86_64.tar.gz)** (`144.52 MiB`) | [新手操作指南](USAGE_GUIDE.md) |

## V3.7.0 核心亮点
- **二次加工零阻力**：SVG 默认保留可编辑文字（适合 Illustrator / Inkscape），优先 `Arial / Helvetica`（Wiley 优先 `Times New Roman`），Origin 导出默认去掉空白占位 A 列直导纯净模式。
- **全模块 Origin 总表**：EIS 工作表附带拟合曲线与误差摘要；一键总表自动包含 `DRT` 与 `Symmetric-CCD`，并支持 `GITT-Diffusion`、`CV-Kinetics`、`Spectroscopy`、`Polarization-Summary`。
- **组会出图全套升级**：倍率图自动标注 `C` 倍率、循环图隐藏未完成末圈飞点/纯散点/起止圈筛选、参比电极 `vs. Li⁺/Li` / `vs. Li–In` 切换、`dV/dQ` 与老化双联图矢量导出、多阶梯极化一键算电导率 `σ` 汇总表、多样品并排共享色标平滑 2D DRT 热图、XRD / 拉曼矢量与 Origin 表导出。

## 第一次打开
- **Windows**：下载 **CellLoom-Win64.zip**（勿下 Source code），核对 `SHA256SUMS.txt` 后右键全部解压到可写短路径，双击 **`CellLoom.bat`** 启动；退出按 `Ctrl+C` 或双击 **`CellLoom-Stop.bat`** 输入 `Y`。
- **macOS**：下载对应架构 `.tar.gz`，在终端核对 SHA-256 并解压后清除一次隔离属性：
  ```bash
  tar -xzf CellLoom-macOS-arm64.tar.gz   # Intel 改为 x86_64
  xattr -dr com.apple.quarantine CellLoom-V3.7.0
  ```
  再双击 **`CellLoom.command`** 启动；退出按 `Ctrl+C` 或双击 **`CellLoom-Stop.command`** 输入 `Y`。
- **升级**：先停服备份旧目录 `data` 文件夹，解压新版到新目录后把 `data` 副本放到启动脚本旁即可平滑迁移。

默认纯离线运行，无需 API Key，未做代码签名 / Apple 公证，不含厂商 DLL、Ollama 或实验数据。macOS 用户导入蓝电 `.cex` 前请先从 LANDdt 导出 CSV / Excel。本仓库只提供安装包、校验文件和使用说明。
