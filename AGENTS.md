# Stride.ShaderExplorer

## Project Overview

Shader Explorer for Stride is a WPF desktop application that displays built-in shaders from the Stride game engine and visualizes their inheritance hierarchy. It parses `.sdsl` shader files from NuGet packages or dev sources and presents them in a navigable tree view with syntax highlighting.

## Build Commands

```bash
# Build the solution
dotnet build Stride.ShaderExplorer.sln

# Build release
dotnet build Stride.ShaderExplorer.sln -c Release

# Run the application
dotnet run --project Stride.ShaderExplorer/Stride.ShaderExplorer.csproj
```

Requires .NET 8 SDK. Target framework is `net8.0-windows`.

## Architecture

### Solution Structure

- **Stride.ShaderExplorer/** - Main WPF application
- **SyntaxHighlightBox/** - Third-party syntax highlighting control (AurelienRibon.Ui.SyntaxHighlightBox)

### Core Components

**ViewModels (MVVM pattern using CommunityToolkit.Mvvm):**
- `MainViewModel` - Central orchestrator: discovers shader paths, builds the shader inheritance tree, manages filtering and navigation state. Uses `Stride.Shaders.Parser` NuGet package for parsing.
- `ShaderViewModel` - Represents a single shader with its source text, parsed data, base/derived shader relationships, and tree view children.
- `MemberViewModel` / `MemberList` - Represents shader members (variables, methods) for the member info panel.

**Shader Parsing (Stride.ShaderParser namespace):**
- `EffectUtils` - Static utilities for parsing shaders using Stride's `StrideShaderParser`. Maintains a parser cache and handles shader resolution from different sources.
- `ParsedShader` - Wraps parsed shader AST, exposing base shaders, compositions, variables, and methods.

**Key Data Flows:**
1. On startup, `MainViewModel.Refresh()` resolves paths based on mode (Official NuGet vs Dev source)
2. `BuildShaderTree()` scans for `.sdsl` files, parses each with `EffectUtils.TryParseEffect()`, and builds inheritance relationships
3. Shaders without base classes become `RootShaders` displayed at tree root
4. `FindMember()` locates member definitions across the inheritance hierarchy

### Shader Path Resolution

Two modes controlled by `StrideSourceDirMode`:
- **Official** - Scans `%NUGET_PACKAGES%` or `~/.nuget/packages` for `stride.*` packages
- **Dev** - Uses `%StrideDir%` environment variable or prompts for folder selection

**vvvv Integration:**
- On first run, auto-detects vvvv gamma installations in `C:\Program Files\vvvv\vvvv_gamma_*`
- Adds VL.Stride shader paths: `lib\packs\VL.Stride.Runtime.*\stride\Assets\Effects`
- Manual detection via "Detect vvvv Paths" button in Add Shader Dirs dialog
- First-run tracking via `VvvvPathsDetected` user setting

Additional custom paths can be added via `AdditionalPaths` (persisted in user settings).

### Export Feature

`ExportShaderHierarchy()` exports the full shader tree to JSON using `System.Text.Json`:
- Includes shader names, paths, base shaders, variables, methods
- Hierarchical structure following the inheritance tree

## VS Code extension

The `VSCode/` folder holds the "Stride Shader Tools" extension (TypeScript client plus a C# language server that reuses `EffectUtils` and `ParsedShader`). Vision, architecture, install flow, phase checklist and future ideas are in [docs/vscode-extension-plan.md](docs/vscode-extension-plan.md).
