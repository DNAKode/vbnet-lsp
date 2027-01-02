# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

### Added
- _None yet._

### Changed
- _None yet._

### Fixed
- Find references, rename, go to definition, go to type definition, go to implementation, call hierarchy, type hierarchy and workspace symbols now wait for a running workspace load instead of returning empty or partial results while it is in progress. The message loop stays responsive and waiting requests can be cancelled.
- Loading a large solution of legacy projects no longer compiles a referenced VB.NET project again for every project that references it.

### Known issues
- _None yet._

## 0.1.21

### Fixed
- `vbnet.diagnostics.enable: false` now disables both pushed and pulled diagnostics. Changing the setting clears diagnostics already shown by VS Code. (#17)
- Updated the bundled VB language server to Roslyn 5.0 to fix false `BC30649` errors on xUnit `Assert.Equal` calls with inferred array literals. (#17)

### Changed
- When Roslyn reports an unmatched assembly path for a project reference, `BC30002` diagnostics in the referring project now link to the referenced project and show the workspace-selected target when available. (#17)

## 0.1.20

### Fixed
- Configured `vbnet.workspace.solutionPath` and `vbnet.workspace.projectPaths` are now honored before broad workspace `.vbproj` discovery, avoiding large-repository scans before loading the selected solution.
- Workspace loads started by `workspace/didChangeConfiguration` now run in the same cancelable background path as initial startup loads, so configuration notifications cannot block later LSP requests during a long solution load.
- Open documents no longer publish standalone missing-reference diagnostics while the initial workspace load is still pending; diagnostics are deferred until the document can be associated with the loaded Roslyn workspace.
- Deferred project loading now preserves the workspace root so enabling `loadProjectsOnStart` from configuration can start the workspace load later.

### Known issues
- Very large solutions can still take time for Roslyn/MSBuildWorkspace to fully load; language features may be limited until the background workspace load completes.

## 0.1.19

### Fixed
- Large solution startup no longer blocks the language-server message loop while the initial MSBuild workspace load runs, so `didOpen`, hover/completion, and shutdown requests can be handled promptly during long workspace loads.
- Workspace context changes now serialize language-client restarts, avoiding overlapping stop/start cycles that could time out and force-kill the active server, resolving the restart loop seen in issue #16.

### Known issues
- Very large solutions can still take time for Roslyn/MSBuildWorkspace to fully load; language features may be limited until the background workspace load completes.

## 0.1.18

### Fixed
- Go to Definition from VB.NET into source-loaded C# `netstandard2.0` project references now maps metadata symbols back to their C# source declarations, resolving the "No definition found" result for `Utils.GetMessage()` in the issue #15 console sample.

### Known issues
- C# projects are still loaded for cross-project symbols only; the extension continues to serve VB.NET documents in the current phase.

## 0.1.17

### Fixed
- Classic VB.NET ASP.NET Web Application projects that reference SDK-style C# `netstandard2.0` projects now keep those C# project symbols visible through the legacy fallback path, resolving false `Imports MyLib` and `Utils is not declared` diagnostics in the issue #14 sample.

### Known issues
- Legacy project fallback remains best-effort and does not fully evaluate arbitrary imported MSBuild targets or all conditional project logic.

## 0.1.16

### Fixed
- `.sln` workspaces that contain classic VB.NET ASP.NET Web Application projects now fall back to project-level loading when Roslyn/MSBuildWorkspace fails or omits VB projects, matching the behavior that already worked for `.slnx` and direct `.vbproj` loading.
- Solution and solution-filter project discovery now shares one parser for `.sln`, `.slnf`, and `.slnx` files, including filtered `.slnf` project lists and fallback to the base `.sln` when no filter list is present.
- Workspace loading now keeps fallback recovery under the same load lock and preserves cancellation semantics during solution and project loads.

### Known issues
- Legacy project fallback remains best-effort and does not fully evaluate arbitrary imported MSBuild targets or all conditional project logic.

## 0.1.15

### Fixed
- Open documents are now rebound to the current Roslyn workspace after workspace reloads, preventing false missing-reference diagnostics when VS Code restores tabs while reopening a folder.
- Project-mode workspace reloads now recreate the MSBuild workspace before reloading projects, so open document associations cannot point at stale Roslyn document IDs.
- Workspace configuration reload checks now treat missing and empty path arrays equivalently, avoiding no-op reloads from default VS Code settings payloads.

### Known issues
- _None yet._

## 0.1.14

### Changed
- GitHub release workflow now publishes non-draft VSIX packages to the VS Code Marketplace after creating the GitHub Release.

### Fixed
- Roslyn backend startup now uses stdio transport instead of the extension-managed named-pipe path, avoiding Roslyn failures from launching with a bare `--pipe` argument.

### Known issues
- _None yet._

## 0.1.13

### Fixed
- Legacy WinForms fallback projection now avoids false diagnostics from old-style `My Project\Application.Designer.vb` startup artifacts while preserving application-framework entry point behavior.
- Legacy `packages.config` package resolution now falls back to the global NuGet cache when solution-local package folders are missing, covering shared repros that omit large restored packages.
- Exact issue #9 sample projects now load cleanly for the previously reported `My.Application.Info.DirectoryPath`, WinForms application-framework, and Roslyn alias/package-reference cases; intentionally removed third-party assemblies can still produce dependency diagnostics.

### Known issues
- Legacy project fallback remains best-effort and does not fully evaluate arbitrary imported MSBuild targets or all conditional project logic.

## 0.1.12

### Added
- Legacy non-SDK-style VB.NET Framework fallback loading now projects old project-file artifacts through an SDK-style-equivalent model that can be hardened over time.
- Fallback-generated VB project-system source now covers `My.Application.Info.DirectoryPath` and WinForms `MyApplication` base behavior used by legacy `Application.Designer.vb` files.
- `vbnet.output.language` setting for requesting English (`en-US`) language-server, .NET CLI, MSBuild, and Roslyn output when collecting diagnostics for support.
- Tests for the latest legacy project repro shapes: console `My.Application.Info.DirectoryPath`, WinForms `Application.Designer.vb`, Roslyn package alias imports, and mixed `.slnx` solutions containing legacy net48 plus SDK-style net10 projects.

### Changed
- `.slnx` fallback loading now preserves SDK-style projects by loading them normally before layering projected legacy projects into the workspace.
- Legacy package resolution now records package identity/version in the projection and considers `netstandard2.0` package assets with the .NET Framework `netstandard.dll` facade when available.

### Fixed
- Old-style net48 projects using Roslyn package assemblies from `packages.config` can now resolve common `Microsoft.CodeAnalysis`, C#, and VB alias imports through the fallback path when packages are restored.

### Known issues
- Legacy project fallback remains best-effort and does not fully evaluate arbitrary imported MSBuild targets or all conditional project logic.

## 0.1.11

### Added
- Workspace context status surfacing for solution mode, single-project mode, Workspace Dev Mode, ambiguous context selection, and empty workspaces.
- `VB.NET: Select Workspace Context` command for choosing Auto-detect, a solution, all discovered projects, or one `.vbproj` as the active language-server context.
- `vbnet.workspace.projectPaths` setting for explicit project-backed workspace context.
- VS Code harness coverage for workspace context reporting and explicit project context changes.

### Changed
- `VB.NET: Select Workspace Solution` now opens the unified workspace context picker for compatibility.
- The status bar now opens workspace context selection and shows the active solution/project context instead of only server state.
- Workspace context setting changes now restart the language client with a debounce so the loaded server context and status bar remain aligned.
- Restore and test commands now respect the selected workspace context when no active file gives a more specific project target.
- Multi-solution workspaces no longer silently select an arbitrary solution when no explicit context is configured.

### Fixed
- Linux/WSL debugger bundling now ensures `libdbgshim.so` is included with netcoredbg.

### Known issues
- Full VS Code LSP smoke coverage can still time out in broader service tests; the focused context harness passes with `SKIP_VBNET_SMOKE=1`.

## 0.1.10

### Added
- Roslyn-backed Extract Method code action support (`refactor.extract`) for project-backed VB.NET documents.
- Legacy non-SDK-style VB.NET project fallback loading, including .NET Framework reference assembly, COM reference, project reference, and NuGet package reference handling where resolvable.
- Zed adapter readiness gates, grammar support checks, and release validation scripts.

### Changed
- Code action resolution now distinguishes source option actions from extract refactor actions and honors LSP `CodeActionContext.only` filtering for `source`, `refactor`, and `refactor.extract`.
- Release and Marketplace packaging now include pre-publish artifact validation to catch cache directories and duplicate server payloads before publishing.

### Fixed
- Legacy/non-SDK-style project files now produce friendlier warnings and continue with best-effort workspace loading instead of silently dropping support.
- VSIX packaging now excludes transient debugger cache files and prevents nested `.server/publish` output from duplicating the bundled server payload.
- Zed grammar metadata now points to the public `DNAKode/tree-sitter-vbnet` source and rejects branch names when a release version pin is expected.

### Known issues
- Extract Method is intentionally Roslyn-only; unsupported documents or selections return no extract action rather than using a synthetic fallback.

## 0.1.9

### Added
- `vbnet.debugger.workarounds.stackTraceNoInterfaceFallback` setting (enabled by default) to keep debug sessions usable when netcoredbg returns `stackTrace` `0x80004002`.

### Changed
- VS Code debug adapter launch now uses a lightweight netcoredbg DAP proxy to apply a targeted fallback for `stackTrace` `E_NOINTERFACE` responses.

### Fixed
- WinForms/debugger flows no longer hard-fail stack expansion on the known upstream netcoredbg `0x80004002` bug path; the adapter now returns an empty stack as a temporary mitigation.

### Known issues
- Upstream netcoredbg tracking: issue https://github.com/Samsung/netcoredbg/issues/215, fix PR https://github.com/Samsung/netcoredbg/pull/216 (remove workaround after fix is merged and released in bundled binaries).

## 0.1.8

### Added
- Initialization options now include feature toggles and workspace caps for diagnostics/completion/formatting/code actions/semantic tokens and project loading limits.

### Changed
- Explicit project paths now take precedence over ancestor solution discovery when configured.

### Fixed
- VS Code workspace initialization now honors configured project paths for loading.

## 0.1.7

### Added
- Advanced navigation: call hierarchy, type hierarchy, type definition, implementation.
- Document highlight, selection range, and document link support.
- Pull diagnostics (`textDocument/diagnostic`, `workspace/diagnostic`).
- CodeAction resolve support.

### Changed
- Hover and signature help documentation formatting (summary/params/returns).
- Completion sorting now respects Roslyn sortText with stable fallback.
- Formatting defaults now honor trim/EOF options when omitted.

### Fixed
- Diagnostic tags now surface `Unnecessary` and `Deprecated` where applicable.
- Rename prepare uses identifier spans for better range precision.
- Invalid server path override now falls back to bundled server.

## 0.1.6

### Added
- VS Code harness connection-health suite and deeper stdio stream tracing for diagnostics.
- Named-pipe fixture settings tracked for the services workspace.

### Changed
- Server version now reports 0.1.6 in LSP initialize responses.
- VSIX packaging now bundles the VB.NET server implementation by default.

### Fixed
- VB stdio transport now emits proper CRLF headers so VS Code can parse initialize responses.

## 0.1.5

### Added
- Platform-targeted VSIX packaging scripts for Windows/Linux/macOS.
- Configurable netcoredbg bundling via `NETCOREDBG_PATH`/`NETCOREDBG_LICENSE`.
- Curated netcoredbg asset manifest (`src/extension/scripts/netcoredbg-assets.json`) and cache.
- Bundled netcoredbg for all platform VSIX targets (macOS arm64 ships the x64 binary under Rosetta).
- Bundled debugger license from `third_party/netcoredbg/LICENSE`.
- Preview tag `v0.1.1-preview.20260116` published via GitHub Actions.
- 0.1.3 preview published after Marketplace verification retry.

### Changed
- Non-Windows netcoredbg bundles now ensure the debugger is marked executable.
- VSIX publish workflows now preserve netcoredbg asset filenames and use Node 20.
- Package/publish workflows now use curated netcoredbg assets without URL inputs.
- `bundle-debugger` downloads curated assets when `NETCOREDBG_PATH` is not set.

### Fixed
- Signature help now returns multiple overloads after `(` in completion scenarios.
- Breakpoint toggling now works via `F9`/Run -> Toggle Breakpoint in the extension.

## 0.1.1

- Fix completion commit behavior that duplicated keywords (e.g., `AAs`).
- Add deterministic keystroke completion test in VS Code harness.
- Bundle language server into the VSIX by default.
- Bundle Windows netcoredbg into the VSIX and activate debug sessions reliably.
- Ensure marketplace README is included and icon transparency is correct.

**Known issues**
- Debugger is only bundled for Windows in this release; macOS/Linux still require external netcoredbg.

## 0.1.0-alpha

Initial alpha release with:
- Roslyn-backed `VB.NET` language server
- Core LSP features (diagnostics, completion, hover, definition, references, rename, symbols)
- Enhanced editing features (formatting, semantic tokens, signature help, folding ranges)
- Baseline code actions (Option Strict/Explicit/Infer)
- netcoredbg-based debugging integration
- VS Code extension packaging and harness coverage
