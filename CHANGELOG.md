# Changelog

## 1.2.0 (2026-12-13)

### New

- `dragble-template-importer` -- Import external Unlayer and Beefree JSON templates via `sdk.importDesign()`, covering format auto-detection, React/Vue/Angular/Vanilla JS usage, `images: "keep" | "upload"` re-hosting, automatic `STORAGE_LIMIT_REACHED` fallback, `ImportDesignResult` reporting, and `"design:imported"` event.
- `dragble-mcp` -- Connect AI agents (Claude Code, Cursor, OpenCode, Codex) or backend AI copilots to live Dragble editor sessions via MCP: three-credential model, BYOI deterministic session IDs, SDK MCP methods (`joinMCP`, `startMCPPairing`, `getPairingCode`, `endPairing`, `disconnectMCP`, `getMCPStatus`, `onAIToolFired`), pairing vs backend orchestration, and troubleshooting.

### Updated

- `dragble-integration` -- Removed nonexistent `"stable"` editor channel in favor of `"latest"` and exact version pins (`"1.0.0"`, `"1.0.1"`); added `"design:imported"` event, `db_*` key prefix, and cross-references to `importDesign()` and MCP session methods.
- `dragble-export` -- Fixed async `getDesign(): Promise<{ html, json }>` signature, added `{ preserveHistory }` to `loadDesign` / `loadDesignAsync`, documented `loadTemplate()`, added `carousel` content type, and fixed target-object signatures for `selectElement`, `highlightElement`, `scrollToElement`, and `execCommand`.
- `dragble-config` -- Added `features.mcp` toggle, `carousel` built-in tool, `registerColumns`, `setOptions`, `setEditorMode`, `showComment` / `openCommentPanel`, and aligned `editorVersion` with `"latest"` / exact release pins.
- `dragble-ai` -- Fixed `dragble.init()` config to use `editorKey` and nest `ai` / `assetStorage` inside `options` (instead of top-level `projectId`), and added full asset/storage utility methods (`listAssets`, `deleteAsset`, `listAssetFolders`, `createAssetFolder`, `getStorageInfo`).

## 1.1.0 (2026-07-04)

### Updated

- `dragble-integration` -- Added Modules API docs: `Module` type, `addModule()`, `removeModule()`, `onModuleDelete` callback, `ModuleDeleteData` interface, synced modules, category normalization
- `dragble-config` -- Added `categories` and `defaultCategory` to Modules Library side panel config

## 1.0.0 (2026-05-12)

### New

- `dragble-integration` -- Add the editor to React, Vue, Angular, or vanilla JS
- `dragble-custom-tools` -- Build custom drag-and-drop tools and property editor widgets
- `dragble-export` -- Export HTML, JSON, plain text, image, PDF, ZIP. Save/load designs.
- `dragble-config` -- Configure appearance, features, merge tags, fonts, localization, collaboration
- `dragble-ai` -- Configure AI features, external AI backends, asset storage
