<div align="center">

<h1>Awesome Unreal AI Tools</h1>
<img src="social-preview.svg" alt="Awesome Unreal AI Tools — curated by SeeleAI" width="100%">
<p>A curated collection of open-source Unreal Engine AI, Agent, MCP, Skill, automation, and generative workflows.</p>
<p><img src="https://img.shields.io/badge/Unreal%20Engine-5.x-0E1128?logo=unrealengine&logoColor=white" alt="Unreal Engine"> <img src="https://img.shields.io/badge/Curated%20by-SeeleAI-7C3AED" alt="Curated by SeeleAI"> <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT"></a></p>
<p><a href="README.md"><strong>English</strong></a> · <a href="README_zh-CN.md">中文</a></p>
</div>

---

## Build with AI

Want to prototype a native Unreal game faster? Seele Agent from SeeleAI turns a natural-language idea into an editable Unreal Engine 5 project in the browser.

- 🧠 Describe a genre, scene, mechanic, or visual direction in plain language, then use an AI-generated starter prompt to shape the project.
- 🏗️ Generate a native `.uproject` with project files, gameplay, camera, controls, environment, and visual direction instead of a non-Unreal mockup.
- 🔍 Review the running game in the browser through Pixel Streaming, iterate on the prompt, and inspect the result before moving deeper into development.
- 🚀 Continue in Unreal Editor for Blueprint, C++, asset, platform, and engine-level customization, then package, download, or publish the result.

Try [SeeleAI Unreal Game Creator](https://www.seeles.ai/features/create/unreal-game) when you want to move from an idea to a playable Unreal prototype quickly.

## SeeleAI open-source plugins

- **[seele-scatter-regions](https://github.com/SeeleAI/seele-scatter-regions)** · ★ 7 · MIT · UE5.5 / 5.8 (Win64)

  A region-based scattering plugin that uses seeds and Static Mesh recipes to place villages, farms, and cemeteries.
- **[Seele-art-unreal](https://github.com/SeeleAI/Seele-art-unreal)** · ★ 2 · MIT · UE5.5 / 5.8 (Win64)

  An editor plugin that imports assets from Seele Web, including FBX, GLB, glTF, and OBJ, with optional textures.

## Featured AI tools

> ★ GitHub star counts were checked on 2026-12-01.

### 🧩 Editor toolsets

- **[VibeUE](https://github.com/kevinpbuckley/VibeUE)** · ★ 847 · MIT · UE5.9 Preview / UE5.8

  Extends Unreal’s native MCP with editor toolsets and domain skills. The main branch targets UE 5.9 Preview. Use the [`5-8` branch](https://github.com/kevinpbuckley/VibeUE/tree/5-8) for UE 5.8.
- **[UnrealBridge](https://github.com/TornLux/UnrealBridge)** · ★ 316 · MIT · UE5.3+

  A typed editor bridge for inspecting assets, authoring Blueprints and Animation Blueprints, and editing levels with undo support. Its build matrix covers UE 5.3–5.8, and [some tools require UE 5.7+](https://github.com/TornLux/UnrealBridge/blob/main/docs/version-compatibility.md).

- **[Kismet](https://github.com/kismetai-io/Kismet)** · ★ 13 · Apache-2.0 (v0.10.0+) · UE5.6–5.9

  An in-editor AI agent that uses your own model provider to inspect, edit, and compile Blueprints, Animation Blueprints, materials, and UMG widgets. Its [local MCP server](https://kismetai.io/docs/mcp-server) runs inside Unreal Editor and requires folder-scoped grants for edits.

### 📚 Agent skills

- **[unreal-engine-skills](https://github.com/quodsoler/unreal-engine-skills)** · ★ 483 · MIT · UE5.8 target

  A collection of 31 Unreal C++ skills for gameplay, rendering, networking, animation, and more. Upstream compiles its C++ examples against UE 5.8. Works with clients that support the Agent Skills specification.

### 💬 Claude integrations

- **[Unreal Engine Skills for Claude Code](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin)** · ★ 2,048 · MIT · UE5.8+ (native MCP)

  Epic Games’ Claude Code plugin for connecting to Unreal Editor’s experimental, built-in MCP server. It includes skills for setting up the connection and working with editor toolsets.

- **[UnrealClaude](https://github.com/Natfii/UnrealClaude)** · ★ 1,071 · MIT · UE5.7

  An Unreal Editor integration for the Claude Code CLI that provides UE documentation context and exposes editor tools through MCP.

### 🔌 MCP servers & bridges

- **[unreal-mcp](https://github.com/chongdashu/unreal-mcp)** · ★ 2,134 · MIT (README declaration) · UE5.5+

  An experimental Python MCP server and C++ editor plugin for actor and Blueprint operations. Includes a UE 5.5 starter project.
- **[UnrealMCP](https://github.com/kvick-games/UnrealMCP)** · ★ 616 · MIT (in README) · UE5.5 (upstream-tested)

  A Python MCP bridge and Unreal editor plugin for inspecting a scene, creating objects, and changing actor transforms.
- **[EngineWire](https://github.com/ChiR24/Unreal_mcp)** · ★ 1,073 · MIT · UE5.0–5.8

  A native C++ editor plugin, formerly Unreal_mcp, that serves MCP over Streamable HTTP. A Node.js proxy is available for clients that use stdio.
- **[ue-mcp](https://github.com/db-lyon/ue-mcp)** · ★ 526 · MIT · UE5.4–5.9 (Windows) / UE5.6+ (macOS and Linux)

  An MCP toolkit for project inspection, assets, and editor automation. On UE 5.8 and newer it also exposes Epic’s native editor tools.
- **[monolith](https://github.com/tumourlove/monolith)** · ★ 383 · MIT · UE5.7–5.8

  A native C++ MCP plugin offering read and write tools for Blueprints, materials, Niagara, animation, UI, and gameplay systems.
- **[Unreal-MCP](https://github.com/IvanMurzak/Unreal-MCP)** · ★ 65 · Apache-2.0 (core) · UE5.5–5.8

  Connects agents to Unreal Editor and the runtime through a C++ plugin and .NET sidecar, with a local MCP option and CLI. Bundled RQL and Code-Exec use PolyForm Shield 1.0.0. [License details](https://github.com/IvanMurzak/Unreal-MCP#license).

- **[PinWright](https://github.com/PinWright/pinwright-ue)** · ★ 18 · MIT · UE5.3–5.8

  A local Unreal Editor MCP plugin that round-trips Blueprint, material, and Control Rig graphs through editable text. Its Play In Editor tools can send input and inspect live state and logs. [Windows builds](https://github.com/PinWright/pinwright-ue/releases/tag/v1.0.0).

### ✨ Generative AI

- **[UnrealGenAISupport](https://github.com/prajwalshettydev/UnrealGenAISupport)** · ★ 690 · MIT · UE5.4–5.7+ (upstream)

  An Unreal plugin for integrating LLMs and other generative models into gameplay. The free plugin’s MCP tools are available with development paused upstream.
- **[OpenAI-Api-Unreal](https://github.com/KellanM/OpenAI-Api-Unreal)** · ★ 769 · MIT · UE4.26–4.27 / UE5.0–5.3

  An OpenAI API integration exposing chat and completion calls to Unreal Blueprints.
- **[Autonomix](https://github.com/PRQELT/Autonomix)** · ★ 220 · MIT · UE5.3+ (tested on 5.3–5.5)

  A natural-language editor agent that can create or edit Blueprints, C++, levels, materials, and widgets.

- **[Llama-Unreal](https://github.com/getnamo/Llama-Unreal)** · ★ 197 · MIT · UE5.7–5.8 (release builds)

  Blueprint-accessible runtime inference using local GGUF models through llama.cpp or an OpenAI-compatible endpoint.

- **[FANTASIA](https://github.com/antori/FANTASIA)** · ★ 36 · MIT (core plugin) · UE5.8 (main) / UE5.7 (branch) / UE5.6 (plugin release)

  An Unreal plugin for building conversational MetaHumans in Blueprints. It combines local Whisper speech recognition, OpenAI-compatible model endpoints, and text-to-speech. The optional NVIDIA lip-sync integration has separate licensing.

- **[Comfy Textures](https://github.com/AlexanderDzhoganov/ComfyTextures)** · ★ 691 · MIT · UE5.x (upstream declaration)

  Connects Unreal Editor to ComfyUI to generate and refine scene textures using diffusion models. It supports camera-based texture projection and inpainting.

## Curation principles

This catalog lists public projects built specifically for Unreal Engine AI and automation workflows. Each entry should provide a usable tool or Agent Skill with a documented license and Unreal Engine compatibility. Check upstream documentation and release notes for platform and version details.

## Contributing

Submit a public repository URL, license information, supported UE versions, and a short description of the Unreal Engine AI or automation workflow.
