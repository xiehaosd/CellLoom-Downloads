# CellLoom 芯织 · 实验室试用版

当前版本 **V3.7.1**（同时提供 **Windows x64**、**macOS Apple Silicon** 与 **macOS Intel** 免安装绿色版）。

| 平台 | 直链下载 | 教程与校验 |
| --- | --- | --- |
| Windows x64 | **[下载 CellLoom-Win64.zip](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-Win64.zip)** (`138.31 MiB`) | [版本说明与 SHA256SUMS.txt](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest) |
| macOS Apple Silicon（M1–M4） | **[下载 CellLoom-macOS-arm64.tar.gz](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-macOS-arm64.tar.gz)** (`135.04 MiB`) | **[零基础新手教程（必看）](BEGINNER_TUTORIAL.md)** |
| macOS Intel（x86_64） | **[下载 CellLoom-macOS-x86_64.tar.gz](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-macOS-x86_64.tar.gz)** (`144.52 MiB`) | [精简操作指南](USAGE_GUIDE.md) |

## 新手怎么最快上手？
1. 先看 **[《零基础新手教程：对比传统软件，10 分钟轻松上手》](BEGINNER_TUTORIAL.md)**（逐条对比 LANDdt / 新威 / Excel / ZView / OriginPro / Illustrator 与 CellLoom）。
2. 启动后记住 3 个入口就行：左侧「4 步流水线」、顶部 **`Ctrl+K` / `⌘+K` 搜索栏**（直接搜旧软件名如 `ZView` / `Origin` / `Illustrator` / `蓝电`），以及右上角 **「功能地图」** 一键直达弹窗。

## V3.7.1 核心亮点
- **不迷路引导体系**：新增「功能地图」三合一弹窗（18 张目标卡片 + 传统软件对照 + 5 分钟通关路线）、交互式 `Ctrl+K` 任务搜索下拉，5 大分析模态全部平铺展示，并随包内置《零基础新手教程》。
- **二次加工零阻力（V3.7.0 特性）**：SVG 默认保留可编辑文字、优先 `Arial / Helvetica`、Origin 默认无空白 A 列直导、EIS 附带拟合列、全模块总表（含 `DRT` / `Symmetric-CCD`）、倍率自动标 `C`、极化电导率 `σ` 汇总表、多样品并排平滑 2D DRT 热图、XRD/拉曼矢量导出。

## 第一次打开
- **Windows**：下载 **CellLoom-Win64.zip**（勿下 Source code），核对 `SHA256SUMS.txt` 后右键全部解压，双击 **`CellLoom.bat`** 启动；退出按 `Ctrl+C` 或双击 **`CellLoom-Stop.bat`** 输入 `Y`。
- **macOS**：下载对应架构 `.tar.gz`，终端核对 SHA-256 并解压后执行一次 `xattr -dr com.apple.quarantine CellLoom-V3.7.1`，再双击 **`CellLoom.command`** 启动；退出按 `Ctrl+C` 或双击 **`CellLoom-Stop.command`** 输入 `Y`。
- **升级**：先停服备份旧目录 `data` 文件夹，解压新版到新目录后把 `data` 副本放到启动脚本旁即可平滑迁移。

默认纯离线运行，无需 API Key，未做代码签名 / Apple 公证，不含厂商 DLL、Ollama 或实验数据。macOS 导入蓝电 `.cex` 前请先从 LANDdt 导出 CSV / Excel。本仓库只提供安装包、校验文件和使用说明。
