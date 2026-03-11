# Baidu Map HarmonyOS NEXT Skills

This repository provides a set of AI Coding Agent Skills for the **HarmonyOS NEXT Baidu Map** platform, helping developers efficiently create HarmonyOS applications, integrate the Baidu Map SDK, and develop ArkTS code within intelligent development tools (such as Cursor/ Claude Code).

## Skills Overview

This repository contains the following three Skills:

| Skill | Description |
| --- | --- |
| [baidu-map-harmonyos-sdk](skills/baidu-map-harmonyos-sdk/) | Baidu Map HarmonyOS SDK Development Assistant |
| [harmony-arkts-dev-assistant](skills/harmony-arkts-dev-assistant/) | HarmonyOS ArkTS Development Best Practices Assistant |
| [harmony-empty-project](skills/harmony-empty-project/) | HarmonyOS NEXT Empty Project Template Generator |

---

### baidu-map-harmonyos-sdk

A comprehensive development assistant Skill for the Baidu Map HarmonyOS NEXT SDK, covering the following core capabilities:

- **Map Display & Interaction** — Map component initialization, gesture controls, map type switching, custom styles, indoor maps, offline maps, etc.
- **Overlay Drawing** — Markers, polylines, polygons, circles, info windows, marker clustering, 3D models, track animations, etc.
- **Search Capabilities** — POI/AOI search, geocoding/reverse geocoding, building/district/weather/bus line search, recommended pickup points, etc.
- **Route Planning** — Driving, walking, cycling, transit, and intercity transit route planning
- **Walk & Ride Navigation** — Navigation engine initialization, route planning, navigation control & status monitoring, default navigation UI, simulated navigation, TTS voice guidance
- **Location Services** — Foreground/background continuous positioning, single positioning, latitude/longitude/address/POI retrieval
- **Utilities** — Distance/area calculation, coordinate conversion, spatial relationship analysis, launching Baidu Maps client

Supports standalone packages (`@bdmap/base`, `@bdmap/map`, `@bdmap/search`, `@bdmap/util`) and combo packages (`@bdmap/map_walkride_search`, `@bdmap/navi_map`), as well as the location SDK (`@bdmap/locsdk`).

### harmony-arkts-dev-assistant

A comprehensive HarmonyOS ArkTS development and type-safety best practices assistant that enforces coding standards when generating or refactoring ArkTS/ArkUI code, including:

- Component decorators and state management (`@State`/`@Prop`/`@Link`/`@Provide`/`@Consume`, etc.)
- Lifecycle conventions and resource cleanup
- Style/layout chained call ordering
- Type safety and null safety (ArkTSCheck compliance)
- Performance optimization (object caching/reuse, LazyForEach, state splitting, async threading)
- Error handling, logging standards, and code review checklists

### harmony-empty-project

A HarmonyOS NEXT empty project template generator that creates a standard Stage model + ArkTS minimal runnable project from scratch, including:

- Complete project directory structure (`AppScope`, `entry` module, `hvigor` configuration, etc.)
- Standard configuration files (`oh-package.json5`, `build-profile.json5`, `module.json5`, etc.)
- Entry ability (`EntryAbility`) and home page (`Index.ets`)
- Resource files and SVG icon placeholders
- Dependency management and build verification workflow

---

## Requirements

- **Platform**: HarmonyOS NEXT Developer Preview1 or above
- **IDE**: DevEco Studio NEXT Developer Preview1 or above
- **SDK Version**: HarmonyOS NEXT Developer Preview1 SDK or above
- **Devices**: Standard system, Huawei phones
- **ArkTS Version**: API 12+

## Directory Structure

```
harmony-sdk-skills/
├── CHANGELOG.md              # Changelog
├── README.md                 # Chinese README
├── README_EN.md              # This file (English)
└── skills/
    ├── baidu-map-harmonyos-sdk/
    │   ├── SKILL.md          # Skill definition file
    │   └── references/       # API docs, guidelines, and assets
    ├── harmony-arkts-dev-assistant/
    │   └── SKILL.md          # Skill definition file
    └── harmony-empty-project/
        └── SKILL.md          # Skill definition file
```

## Usage

### 1. Clone This Repository

```bash
git clone <repository-url>
cd harmony-sdk-skills
```

### 1. Download from Release (Optional)

You can also download the `harmony-sdk-skills.zip` attachment from the Release page, then extract and use it:

```bash
unzip harmony-sdk-skills.zip
cd skills
```

### 2. Register Skills with Your AI Assistant

Link or copy the `baidu-map-harmonyos-sdk`, `harmony-arkts-dev-assistant`, and `harmony-empty-project` directories under `skills/` to your AI assistant's skills directory. The AI will then automatically read these documents during conversations.

**Claude Code (Local)**

- Skills directory is typically: `~/.claude/skills/`
- Register via symlink (recommended):
  ```bash
  ln -sfn "$(pwd)/skills/baidu-map-harmonyos-sdk" ~/.claude/skills/baidu-map-harmonyos-sdk
  ln -sfn "$(pwd)/skills/harmony-arkts-dev-assistant" ~/.claude/skills/harmony-arkts-dev-assistant
  ln -sfn "$(pwd)/skills/harmony-empty-project" ~/.claude/skills/harmony-empty-project
  ```
- Or directly copy the folders under `skills/` to `~/.claude/skills/`.

**Cursor**

- Skills directory is typically: `~/.cursor/skills-cursor/`
- Register via symlink (recommended):
  ```bash
  ln -sfn "$(pwd)/skills/baidu-map-harmonyos-sdk" ~/.cursor/skills-cursor/baidu-map-harmonyos-sdk
  ln -sfn "$(pwd)/skills/harmony-arkts-dev-assistant" ~/.cursor/skills-cursor/harmony-arkts-dev-assistant
  ln -sfn "$(pwd)/skills/harmony-empty-project" ~/.cursor/skills-cursor/harmony-empty-project
  ```
- Or directly copy the folders under `skills/` to `~/.cursor/skills-cursor/`.

### 3. Use in Conversations

In clients that support Skills, when your questions involve keywords like "Baidu Map", "HarmonyOS Baidu Map SDK", "HarmonyOS NEXT", "ArkTS development standards", "HarmonyOS empty project", etc., the assistant will prioritize the corresponding Skill documents from this repository, providing code and usage guidance tailored to the Baidu Map HarmonyOS NEXT SDK.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for details.

## License

This is a Baidu internal project, authorized use only.
