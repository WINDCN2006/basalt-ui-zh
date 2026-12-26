# Basalt UI 简体中文界面

这是 [Basalt UI](https://github.com/hvmzx/Basalt-UI) 的简体中文界面修改版，用于从 Windows 系统托盘管理 Basalt 推理服务器。

[English](README.en.md) · 简体中文

![Basalt UI 仪表盘，显示配置、硬件状态和控制台](docs/screenshot.png)

## 汉化范围

桌面窗口、设置、模型浏览与下载、托盘菜单和常用状态提示已汉化。Basalt 引擎提供的网页界面保持原样。配置字段名称保留英文，以匹配引擎要求。

## 构建

需要 .NET 10 SDK 和 Windows 桌面开发组件。

```powershell
dotnet build src/BasaltUI/BasaltUI.csproj -c Release
dotnet publish src/BasaltUI/BasaltUI.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish
```

## 上游项目

本项目基于 [hvmzx/Basalt-UI](https://github.com/hvmzx/Basalt-UI)。汉化内容集中在 `src/BasaltUI/UiText.cs` 以及桌面视图和状态显示代码中。

仓库没有附加许可证文件。上游项目的授权条件请以原仓库为准。
