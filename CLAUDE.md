# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Preview

This is a fork of the Microsoft ASP.NET documentation repository, published via Open Publishing to docs.microsoft.com.

```sh
# Local preview with DocFX (run inside aspnet/ or aspnetcore/)
docfx --serve
# Then open http://localhost:8080
```

Requires .NET Framework (Windows) or Mono (Linux/macOS). The PowerShell build script `.openpublishing.build.ps1` drives the full CI pipeline.

## Architecture

Two parallel documentation sets share this repo:
- `aspnet/` — ASP.NET 4.x (classic, not Core)
- `aspnetcore/` — ASP.NET Core (versioned via monikers `>= aspnetcore-1.0`)

Both are built by DocFX and published to docs.microsoft.com via the Open Publishing platform configured in `.openpublishing.publish.config.json`.

### Content Conventions
- Markdown is DocFX-flavored; use `xref:` syntax for internal cross-references rather than relative file paths
- Code snippets are included via DocFX `[!code-*[...](path)]` directives, not pasted inline
- Images go in a `_static/` subdirectory alongside the article
- URL redirects (when moving or renaming articles) must be added to `.openpublishing.redirection.json`

### Branching
- `master` → staging/preview build
- `live` → production publish to docs.microsoft.com

### Contribution Workflow
See `CONTRIBUTING.md` for the full fork → branch → PR flow. A CLA (Contributor License Agreement) is required for external contributions. The Docs Authoring Pack VSCode extension is recommended for local editing.
