# Nodra

**Design without boundaries.**

A local-first visual design editor for humans and AI, built around an open document format and native Model Context Protocol (MCP) integration.

> **Project status:** Planning / pre-alpha. The editor and MCP server are not implemented yet.

## Why Nodra?

Design visually, keep your projects in Git, and let your preferred AI agent work directly with the same design document. No mandatory cloud account or vendor-specific AI subscription.

## Planned capabilities

- Infinite canvas, artboards, layers and visual property editing.
- Reusable components, variants, design tokens and responsive layouts.
- Native MCP tools for reading, creating and editing design elements.
- Local desktop and self-hosted web editions.
- Claude Design and HTML/CSS import, with additional formats planned.
- HTML/CSS, React, SVG, PNG and eventual Flutter export.

## Architecture

```mermaid
flowchart TD
  AI[Codex / Claude / MCP clients] --> MCP[MCP server]
  MCP --> Core[Design Core]
  Editor[Visual editor] <--> Core
  Core --> Renderer[DOM/CSS renderer]
  Core <--> Files[Local project files / Git]
```

Planned stack: TypeScript, React, Vite, Zustand, Tauri 2 and the official MCP TypeScript SDK.

## Roadmap

- [ ] Foundation: document model, renderer, canvas and initial importer
- [ ] Visual editing: layers, selection, properties and undo/redo
- [ ] MCP: shared live state, screenshots and editing tools
- [ ] Design system: components, variants and tokens
- [ ] Export: web code, images and additional targets
- [ ] Distribution: desktop builds, self-hosting and remote MCP

See [plan.md](plan.md) for the detailed architecture and acceptance criteria.

## Contributing

Ideas and architectural feedback are welcome through GitHub Issues. Please discuss major changes before implementation. Development setup will be documented once the initial workspace exists.

## License

License selection is pending. Public repository visibility does not grant permission to redistribute or modify the code.
