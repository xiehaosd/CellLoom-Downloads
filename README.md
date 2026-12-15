# CellLoom 芯织 · 实验室试用版

**[下载 Windows x64 免安装版](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest/download/CellLoom-Win64.zip)**　·　[新手操作指南](USAGE_GUIDE.md)　·　[版本说明与校验文件](https://github.com/xiehaosd/CellLoom-Downloads/releases/latest)

当前版本 **V3.5.0**。CellLoom 是电池与电化学实验室的本地分析工作台。可以比较多颗电池的循环表现、回查异常数据、分析阻抗谱，并导出 Origin 工作簿。第一次试用只需内置示例，无需仪器文件、API Key 或开发环境。

## 第一次打开

1. 用 Windows 64 位电脑点击上方下载链接，选择 **CellLoom-Win64.zip**。GitHub 的绿色 Code 按钮和 Source code 压缩包只包含说明文档。
2. 右键选「全部解压」，放到可写的短路径，例如 `D:\CellLoom`。请勿在压缩包中直接启动。
3. 双击 **CellLoom.bat**，保持控制台窗口打开。若浏览器没有自动启动，请复制控制台显示的 `http://127.0.0.1:端口号/` 到浏览器。
4. 点击「载入完整电池示例」→「智能分析台」，查看循环曲线，再到「一键交付」下载多 Sheet 总表。更多练习见[新手操作指南](USAGE_GUIDE.md)。
5. 结束时在控制台按 Ctrl+C。备份前先停止服务，再复制同目录的 `data` 文件夹。

## 试用范围

- 仅提供 Windows x64 绿色包。当前版本未做代码签名。如遇单位安全策略拦截，请联系管理员核验。
- 默认离线。首次体验建议使用模拟数据。联网 AI 会向选定服务发送问题和部分实验信息，未公开实验请保持离线。
- 不含 Ollama、模型权重或蓝电原生 `.cex` 转换插件。蓝电用户可先用 LANDdt 导出 CSV 或 Excel。
- 反馈问题时请注明版本、操作步骤和错误提示。公开 Issues 中请勿上传真实实验文件、配方、账号凭据或带个人信息的截图。

本仓库只提供安装包、校验文件和使用说明。
