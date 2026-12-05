# Nodra — implementation plan

## Vision
An open-source, local-first, AI-native visual design editor inspired by Figma and Claude Design. Humans and any compatible AI client edit the same document through a shared core and MCP. No mandatory account, cloud service or vendor-specific AI subscription.

## Architecture
- TypeScript monorepo: `apps/editor`, `apps/desktop`, `packages/core`, `packages/renderer`, `packages/mcp`, `packages/importers`, `packages/exporters`.
- React + Vite + Zustand editor; Tauri 2 desktop shell for Linux, macOS and Windows; browser/self-hosted edition.
- DOM/CSS renderer with SVG selection overlays; infinite canvas, pan/zoom and artboards.
- Shared Design Core owns validation, transactions, stable node IDs, undo/redo, persistence and change events. Editor and MCP use the same authoritative document service; do not independently overwrite files.
- Native versioned JSON document with pages, artboards, node trees, component definitions/instances, variants, tokens, layout constraints and asset references. CSS/HTML exports are derived, not a second source of truth. Deterministic serialization for Git; atomic saves and revision checks.
- Local document service broadcasts changes to editor via IPC or WebSocket. MCP stdio adapter connects to the same service; optional authenticated Streamable HTTP endpoint for remote clients.

## Editor
Infinite canvas, layer tree, multi-selection, drag/resize, snapping, alignment, text and shape tools, property inspector, flex/grid auto layout, reusable components, variants, theme/token editing, preview mode, undo/redo and keyboard shortcuts. Distinguish design editing from interactive preview.

## MCP contract
Use official TypeScript MCP SDK. Read tools: `get_project`, `get_canvas`, `get_node`, `get_selection`, `get_screenshot`. Write tools: `create_node`, `update_node`, `delete_node`, `move_node`, `create_component`, `set_tokens`, `import_design`, `export_design`, `apply_operations` (atomic batch). Validate schemas, return stable IDs and revision numbers; support expected revision for writes, bounded queries, structured errors and undoable transactions. Screenshots return image content. Restrict filesystem access to approved project roots; authenticate remote clients and distinguish read/write permissions. Never execute imported scripts in a privileged desktop context.

Example Codex configuration (after executable is implemented and installed):

```toml
[mcp_servers.nodra]
command = "nodra-mcp"
args = ["--stdio"]
```

Support other MCP clients according to their transport and tool capabilities. Remote access is opt-in; no public unauthenticated listener.

## Import/export
First test fixture: Kestrel redesign project exported from Claude Design. Inspect actual `.dc.html`, runtime, canvas metadata and assets before defining the importer. Preserve original sources; map supported nodes, tokens and layout into the native model; report unsupported constructs rather than silently dropping them. Use isolated preview for unsupported interactive components. Verify redistribution rights before committing third-party runtime or private design assets. HTML/CSS and SVG import next; Figma/Penpot later subject to available APIs and formats. Export HTML/CSS, React, SVG/PNG and eventually Flutter; document limitations for dynamic behavior and round-trip fidelity.

## Roadmap
1. **Foundation / MVP:** workspace, document schema, core transactions, persistence, renderer, infinite canvas and artboards; inspect and import Kestrel fixture. Acceptance: open/save/reopen and render supported screens; report unsupported elements.
2. **Visual editing:** layers, selection, move/resize, property inspector, snapping, undo/redo. Acceptance: edits persist and undo restores prior state.
3. **MCP:** stdio server, read/write tools, screenshots, shared live state and Codex integration test. Acceptance: AI creates/edits a node, editor updates immediately, and manual edits are readable through MCP; conflicts are rejected safely.
4. **Design system:** components, instances, variants, tokens, themes, flex/grid auto layout. Acceptance: component and token updates propagate predictably.
5. **Export:** standalone HTML/CSS, React, SVG/PNG, then Flutter. Acceptance: exported supported screens render without editor runtime; visual regression checks.
6. **Distribution and collaboration:** Tauri packages, self-hosting, authenticated remote MCP, history and optional multi-user collaboration. Evaluate CRDTs only when collaboration requirements justify them.

## Testing and quality
Unit tests for schema, operations and migrations; integration tests for MCP and persistence; Playwright editor tests and screenshot regression tests; importer fixtures and export smoke tests. CI for Linux/macOS/Windows. Accessibility and keyboard navigation. Benchmark large canvases; virtualize offscreen artboards if necessary.

## Open decisions
Project name: Nodra. License requires owner decision. Native schema details, service process lifecycle, importer fidelity, and remote authorization need implementation spikes. No implementation is claimed complete by this plan.
