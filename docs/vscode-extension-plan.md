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

## Implementation phases

### Phase 1: Extension Scaffold (complete)
- [x] Create VS Code extension project with `yo code`
- [x] Create TextMate grammar for SDSL (reference YounessKafia's patterns)
- [x] Register `.sdsl` file association and icon
- [x] Create C# Language Server project with OmniSharp.Extensions.LanguageServer
- [x] Implement .NET SDK detection and launch logic
- [x] Wire up extension ↔ language server communication (stdio)
- [ ] Test: extension activates, syntax highlighting works

### Phase 2: Core Language Server (complete)
- [x] Port `EffectUtils.cs` from ShaderExplorer (as ShaderParser service)
- [x] Port `ParsedShader.cs` from ShaderExplorer (as ParsedShader class)
- [x] Implement `TextDocumentSyncHandler` (track open files)
- [x] Implement basic `CompletionHandler` (keywords, HLSL intrinsics, base shaders)
- [x] Implement `HoverHandler` (type info, method signatures)
- [x] Implement `DiagnosticsPublisher` (parse errors as VS Code problems)

### Phase 3: Semantic Intelligence
- [ ] Build `ShaderWorkspace` - index all shaders in workspace + NuGet + vvvv
- [ ] Implement `InheritanceResolver` - trace full hierarchy
- [ ] Enhance completions: inherited members, streams, compositions
- [ ] Implement context-aware completions (after `:` vs in method body)
- [ ] Implement `DefinitionHandler` (go-to-definition across files)
- [ ] Implement `ReferencesHandler` (find all references)
- [ ] Implement `SemanticTokensHandler` (inheritance-aware colors)

### Phase 4: Sidebar Panels
- [ ] Create Webview-based Inheritance Tree panel
- [ ] Create Member Explorer panel (variables, methods, streams)
- [ ] Implement bidirectional navigation (click → jump to code)
- [ ] Add breadcrumb navigation

### Phase 5: RenderDoc Debugger Integration
- [ ] Research Stride's EffectCompiler HLSL generation
- [ ] Design source map format: `{ hlslLine → (sdslFile, sdslLine) }`
- [ ] Hook into Stride compilation to emit source maps
- [ ] Create VS Code debug configuration for RenderDoc
- [ ] Build Debug Adapter Protocol (DAP) server
- [ ] Implement breakpoint translation (SDSL ↔ HLSL)
- [ ] Create debugger UI panel with variable inspection
- [ ] Add vector watch visualization (3D vectors in panel)

### Phase 6: AI Integration
- [ ] Build `ContextBuilder` - extract shader context for AI prompts
- [ ] Integrate Claude API
- [ ] Implement inline completion provider (ghost text suggestions)
- [ ] Create AI chat webview panel
- [ ] Build "What can I add?" suggestions engine
- [ ] Add shader optimization suggestions

### Phase 7: Polish
- [ ] Live preview integration (if feasible with Stride)
- [ ] Performance hints panel
- [ ] Snippet library (fresnel, PBR, noise patterns)
- [ ] Refactoring tools (rename, extract method, extract composition)
- [ ] Code metrics (texture samples, ALU ops, branching)

## Future ideas

- **Visual + Text hybrid**: Switch between node graph and code view
- **Real-time collaboration**: Shared shader editing sessions
- **GPU performance prediction**: Estimate cost without running
- **Shader diff tool**: Compare inheritance overrides visually
- **Template gallery**: Start from proven shader patterns
- **VR/AR preview**: See shaders on 3D objects in immersive view
- **Shader unit tests**: Validate output colors/values programmatically
- **Hot reload**: Update running Stride app without restart
