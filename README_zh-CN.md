<div align="center">

<h1>Unreal AI 工具精选</h1>
<img src="social-preview.svg" alt="Unreal AI 工具精选 — SeeleAI 精选维护" width="100%">
<p>由 SeeleAI 精选维护的 Unreal Engine AI、Agent、MCP、Skill、自动化和生成式工作流集合。</p>
<p><img src="https://img.shields.io/badge/Unreal%20Engine-5.x-0E1128?logo=unrealengine&logoColor=white" alt="Unreal Engine"> <img src="https://img.shields.io/badge/Curated%20by-SeeleAI-7C3AED" alt="Curated by SeeleAI"> <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="许可证：MIT"></a></p>
<p><a href="README.md">English</a> · <a href="README_zh-CN.md"><strong>中文</strong></a></p>
</div>

---

## 使用 AI 创建 Unreal 游戏

想更快制作原生 Unreal 游戏原型？SeeleAI 的 Seele Agent 可以将自然语言想法转化为浏览器中的可编辑 Unreal Engine 5 工程。

- 🧠 用自然语言描述游戏类型、场景、玩法机制或视觉方向，再通过 AI 生成的起始提示词塑造工程。
- 🏗️ 生成包含工程文件、Gameplay、摄像机、控制、环境和视觉方向的原生 `.uproject`，而不是非 Unreal 的演示页面。
- 🔍 通过 Pixel Streaming 在浏览器中查看运行中的游戏，迭代提示词，并在深入开发前检查生成结果。
- 🚀 继续进入 Unreal Editor，进行 Blueprint、C++、资产、平台和引擎级定制，然后打包、下载或发布结果。

如果希望快速从想法进入可玩的 Unreal 原型，可以试试 [SeeleAI Unreal Game Creator](https://www.seeles.ai/features/create/unreal-game)。

## SeeleAI 开源插件

- **[seele-scatter-regions](https://github.com/SeeleAI/seele-scatter-regions)** · ★ 7 · MIT · UE5.5 / 5.8（Win64）

  按区域散布的编辑器插件，可用随机种子和 Static Mesh 配方布置村庄、农田与墓地。
- **[Seele-art-unreal](https://github.com/SeeleAI/Seele-art-unreal)** · ★ 2 · MIT · UE5.5 / 5.8（Win64）

  将 Seele Web 中的 FBX、GLB、glTF、OBJ 资产及可选贴图导入 Unreal Editor。

## 精选 AI 工具

> ★ GitHub Star 数量核验于 2026-12-01。

### 🧩 编辑器工具集

- **[VibeUE](https://github.com/kevinpbuckley/VibeUE)** · ★ 847 · MIT · UE5.9 Preview / UE5.8

  为 Unreal 原生 MCP 扩展编辑器工具和领域 Skill。主分支面向 UE 5.9 Preview，UE 5.8 使用 [`5-8` 分支](https://github.com/kevinpbuckley/VibeUE/tree/5-8)。
- **[UnrealBridge](https://github.com/TornLux/UnrealBridge)** · ★ 316 · MIT · UE5.3+

  类型化编辑器桥接，可检查资产、编写蓝图和动画蓝图，并可撤销关卡改动。构建矩阵覆盖 UE 5.3–5.8，[部分工具要求 UE 5.7+](https://github.com/TornLux/UnrealBridge/blob/main/docs/version-compatibility.md)。

- **[Kismet](https://github.com/kismetai-io/Kismet)** · ★ 13 · Apache-2.0（v0.10.0 起） · UE5.6–5.9

  内置于 Unreal Editor 的 AI Agent，支持自选模型提供商，可检查、编辑和编译蓝图、动画蓝图、材质与 UMG 控件。其[本地 MCP 服务](https://kismetai.io/docs/mcp-server)随编辑器运行，写入需要对应资产目录的授权。

### 📚 Agent Skill

- **[unreal-engine-skills](https://github.com/quodsoler/unreal-engine-skills)** · ★ 483 · MIT · 面向 UE5.8

  收录 31 个 Unreal C++ Skill，覆盖 Gameplay、渲染、网络、动画等方向。上游使用 UE 5.8 编译验证 C++ 示例。适用于支持 Agent Skills 规范的客户端。

### 💬 Claude 集成

- **[Unreal Engine Skills for Claude Code](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin)** · ★ 2,048 · MIT · UE5.8+（原生 MCP）

  Epic Games 提供的 Claude Code 插件，用于连接 Unreal Editor 内置的实验性 MCP 服务，并提供连接配置和编辑器工具使用相关的 Skill。

- **[UnrealClaude](https://github.com/Natfii/UnrealClaude)** · ★ 1,071 · MIT · UE5.7

  将 Claude Code CLI 集成到 Unreal Editor，提供 UE 文档上下文，并通过 MCP 开放编辑器工具。

### 🔌 MCP 服务与桥接

- **[unreal-mcp](https://github.com/chongdashu/unreal-mcp)** · ★ 2,134 · MIT（README 声明） · UE5.5+

  实验性的 Python MCP 服务与 C++ 编辑器插件，支持 Actor 和蓝图操作，附带 UE 5.5 示例工程。
- **[UnrealMCP](https://github.com/kvick-games/UnrealMCP)** · ★ 616 · MIT（见 README） · UE5.5（上游实测）

  由 Python MCP 桥接和 Unreal 编辑器插件组成，可检查场景、创建对象并修改 Actor 变换。
- **[EngineWire](https://github.com/ChiR24/Unreal_mcp)** · ★ 1,073 · MIT · UE5.0–5.8

  原名 Unreal_mcp。原生 C++ 编辑器插件通过 Streamable HTTP 提供 MCP，并为使用 stdio 的客户端提供可选的 Node.js 代理。
- **[ue-mcp](https://github.com/db-lyon/ue-mcp)** · ★ 526 · MIT · UE5.4–5.9（Windows）/ UE5.6+（macOS 和 Linux）

  用于工程检查、资产操作和编辑器自动化的 MCP 工具集。UE 5.8 起也可调用 Epic 原生编辑器工具。
- **[monolith](https://github.com/tumourlove/monolith)** · ★ 383 · MIT · UE5.7–5.8

  原生 C++ MCP 插件，提供蓝图、材质、Niagara、动画、UI 和 Gameplay 系统的读写工具。
- **[Unreal-MCP](https://github.com/IvanMurzak/Unreal-MCP)** · ★ 65 · Apache-2.0（核心） · UE5.5–5.8

  通过 C++ 插件和 .NET sidecar 将 Agent 接入 Unreal 编辑器和运行时，提供本地 MCP 选项和 CLI。随附的 RQL 和 Code-Exec 采用 PolyForm Shield 1.0.0。[许可证说明](https://github.com/IvanMurzak/Unreal-MCP#license)。

- **[PinWright](https://github.com/PinWright/pinwright-ue)** · ★ 18 · MIT · UE5.3–5.8

  Unreal Editor 本地 MCP 插件，可将蓝图、材质和 Control Rig 图表转换成可编辑文本，再写回图表。支持在编辑器内试玩时发送输入、查看运行状态和日志。[Windows 发布包](https://github.com/PinWright/pinwright-ue/releases/tag/v1.0.0)。

### ✨ 生成式 AI

- **[UnrealGenAISupport](https://github.com/prajwalshettydev/UnrealGenAISupport)** · ★ 690 · MIT · UE5.4–5.7+（上游声明）

  将大语言模型和其他生成模型接入 Gameplay 的 Unreal 插件。免费版仍提供 MCP 工具，上游已暂停该功能的开发。
- **[OpenAI-Api-Unreal](https://github.com/KellanM/OpenAI-Api-Unreal)** · ★ 769 · MIT · UE4.26–4.27 / UE5.0–5.3

  通过 Unreal Blueprint 调用 OpenAI API，提供聊天和文本补全接口。
- **[Autonomix](https://github.com/PRQELT/Autonomix)** · ★ 220 · MIT · UE5.3+（实测 5.3–5.5）

  使用自然语言操作 Unreal 编辑器的 Agent，可创建或编辑蓝图、C++、关卡、材质和控件。

- **[Llama-Unreal](https://github.com/getnamo/Llama-Unreal)** · ★ 197 · MIT · UE5.7–5.8（有发布包）

  为 Blueprint 提供运行时推理接口，可通过 llama.cpp 运行本地 GGUF 模型，或调用兼容 OpenAI 的端点。

- **[FANTASIA](https://github.com/antori/FANTASIA)** · ★ 36 · MIT（核心插件） · UE5.8（主分支）/ UE5.7（版本分支）/ UE5.6（插件发布版）

  用于在蓝图中制作可对话 MetaHuman 的 Unreal 插件，提供本地 Whisper 语音识别、兼容 OpenAI 的模型端点和语音合成。可选的 NVIDIA 口型同步集成采用独立许可。

- **[Comfy Textures](https://github.com/AlexanderDzhoganov/ComfyTextures)** · ★ 691 · MIT · UE5.x（上游声明）

  将 Unreal Editor 连接到 ComfyUI，使用扩散模型生成和细化场景贴图，支持基于摄像机的贴图投影与局部重绘。

## 收录原则

本目录收录专为 Unreal Engine AI 与自动化工作流开发的公开项目。条目应提供可使用的工具或 Agent Skill，并注明许可证和 Unreal Engine 兼容性。具体平台与版本以项目文档和发布说明为准。

## 贡献

提交公开仓库链接、许可证、支持的 UE 版本，以及该项目在 Unreal Engine 中的 AI 或自动化用途简介。
