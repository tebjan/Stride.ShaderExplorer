# VS Code extension: Stride Shader Tools

### Vision

Transform Stride shader development into a "spaceship-class" experience:
- **Extreme context awareness** - always know what's available from inheritance
- **AI-powered assistance** - Claude helps write optimal shaders
- **Full debugging** - step through shaders with HLSL→SDSL source mapping
- **Minimal, elegant code** - inheritance sidebar shows everything at a glance

### Architecture

```
stride-shader-tools/
├── vscode-extension/           # TypeScript VS Code extension
│   ├── src/extension.ts        # Entry point, LSP client
│   ├── syntaxes/sdsl.tmLanguage.json
│   └── package.json
├── language-server/            # C# Language Server (reuses ShaderExplorer code)
│   └── StrideShaderLanguageServer/
│       ├── Handlers/           # Completion, Hover, Definition, etc.
│       └── Analysis/           # ShaderWorkspace, InheritanceResolver
└── shared/                     # Ported from ShaderExplorer
    └── EffectUtils.cs, ParsedShader.cs
```

**Key Tech:**
- `OmniSharp.Extensions.LanguageServer` for C# LSP
- TextMate grammar for syntax highlighting
- Webview panels for sidebar (inheritance tree, members)
- Debug Adapter Protocol (DAP) for RenderDoc integration

### Install Flow

1. User installs from VS Code Marketplace
2. Extension activates on `.sdsl` file open
3. Checks for .NET 8 SDK (prompts if missing)
4. Language server auto-discovers shaders (NuGet, vvvv, workspace)
5. Ready!

## Status

Current status per feature is tracked in `VSCode/PROGRESS.md`. The language server has completion, hover, definition, signature help, semantic tokens, code actions, an inheritance resolver and a shader workspace index; the extension has webview panels and a debug folder. Remaining roadmap areas: RenderDoc debugger integration with HLSL to SDSL source maps, AI integration (context builder, inline completion, chat panel), and polish (live preview, performance hints, snippets, refactorings, code metrics).

## Future ideas

- **Visual + Text hybrid**: Switch between node graph and code view
- **Real-time collaboration**: Shared shader editing sessions
- **GPU performance prediction**: Estimate cost without running
- **Shader diff tool**: Compare inheritance overrides visually
- **Template gallery**: Start from proven shader patterns
- **VR/AR preview**: See shaders on 3D objects in immersive view
- **Shader unit tests**: Validate output colors/values programmatically
- **Hot reload**: Update running Stride app without restart
