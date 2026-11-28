# OptiCaptureHost 简体中文版（Windows x64）

本仓库用于存档与分享 **OptiCaptureHost v2.12.0 简体中文版**（Windows 64 位构建产物及对应源代码），方便直接下载使用，无需登录 GitHub Actions 下载构建产物。

## 简介

**OptiCaptureHost** 是一款基于 Windows 窗口捕获与 Direct3D 12 覆盖层的开源工具。它可以在**不修改、不注入游戏本体文件**的前提下，为几乎任何以窗口化或无边框全屏运行的游戏（包括 DX9 / DX11 / DX12 / Vulkan / OpenGL 老游戏与模拟器）接入 OptiScaler，开启 **DLSS / FSR 3-4 / XeSS 超分辨率** 以及 **2x ~ 6x 帧生成 / 多帧生成**。

## 下载与使用

1. **下载中文版压缩包**：直接下载仓库根目录的 [OptiCaptureHost-zh-CN-win64.zip](./OptiCaptureHost-zh-CN-win64.zip)（包含简体中文版 `OptiCaptureLauncher.exe`、`OptiCaptureHost.exe`、`ReShade depth` 及对应源代码）。
2. **准备运行依赖（推荐）**：由于开源构建包不包含第三方闭源运行时文件，建议前往官方原版发布页 [tegraultra/OptiCaptureHost Releases](https://github.com/tegraultra/OptiCaptureHost/releases) 下载对应版本的 `Full.Pack` 整合包。
3. **合并使用**：将官方 `Full.Pack` 解压后，用本中文版压缩包中的 `OptiCaptureLauncher.exe` 和 `OptiCaptureHost.exe` 覆盖替换原版英文 exe，即可得到开箱即用的完整中文版。
4. **运行要求**：
   - Windows 10 (2004+) 或 Windows 11 64 位，支持 DirectX 12 的显卡；
   - 游戏需设置为 **无边框全屏** 或 **窗口模式**（不支持独占全屏）；
   - 在启动器中选择游戏窗口、挑选预设并点击启动；打开/关闭 OptiScaler 菜单（默认 `Insert` 或 `Ctrl + Shift + F10`）后，请按 `Ctrl + Shift + F11` 将鼠标键盘焦点切回游戏。

> **注意事项**：虽然本工具不修改游戏本体文件，但窗口捕获与覆盖在部分带反作弊系统的联机网游中仍可能存在风险，建议仅用于单机游戏、老游戏与模拟器。

## 目录结构

- `OptiCaptureHost-zh-CN-win64.zip`：简体中文版打包压缩包（直接下载）
- `OptiCaptureHost-zh-CN-win64/`：解压后的完整内容，含：
  - `OptiCaptureLauncher.exe` / `OptiCaptureHost.exe`：简体中文版启动器与捕获宿主程序
  - `OptiCaptureHost.ini` / `OptiScaler.ini`：默认配置文件
  - `ReShade depth/`：可选的 ReShade 深度共享插件（仅限单机游戏）
  - `source/`：本次构建对应的完整 GPL-3.0 源代码及简体中文译文
- `LICENSE` / `NOTICE.md`：GPL-3.0 开源许可证与第三方组件声明

## 致谢与许可

- 原项目：[tegraultra/OptiCaptureHost](https://github.com/tegraultra/OptiCaptureHost)（by MK-JH）
- 简体中文汉化分支：[xrbbm/OptiCaptureHostCN](https://github.com/xrbbm/OptiCaptureHostCN)（`zh-cn` 分支）
- 开源协议：本项目遵循 **GNU General Public License v3.0**（详见 [LICENSE](./LICENSE)）。
