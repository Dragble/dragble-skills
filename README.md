# Dragble Editor -- AI Agent Skills

AI agent skills that give coding assistants expert-level knowledge of the [Dragble](https://dragble.com) drag-and-drop editor SDK. Your AI writes correct integration code on the first try -- no hallucinated APIs, no outdated patterns.

## Install

```bash
npx skills add dragble/dragble-skills
```

The CLI auto-detects your installed AI tools and lets you choose where to install.

### Target specific agents

```bash
npx skills add dragble/dragble-skills -a claude-code
npx skills add dragble/dragble-skills -a opencode
npx skills add dragble/dragble-skills -a cursor
npx skills add dragble/dragble-skills -a github-copilot
npx skills add dragble/dragble-skills -a windsurf
npx skills add dragble/dragble-skills -a codex
npx skills add dragble/dragble-skills --all
```

### Update

```bash
npx skills update
```

### Remove

```bash
npx skills remove dragble-integration dragble-custom-tools dragble-export dragble-config dragble-ai dragble-template-importer dragble-mcp
```

## Skills

| Skill | Description |
|---|---|
| `dragble-integration` | Add the editor to React, Vue, Angular, or vanilla JS. Events, callbacks, versioning, TypeScript types, Modules API. |
| `dragble-custom-tools` | Build custom drag-and-drop tools and property editor widgets. Template engine, property states, transformers, validators. |
| `dragble-export` | Export HTML, JSON, plain text, image, PDF, or ZIP. Save/load designs, auto-save, design JSON structure, validation. |
| `dragble-config` | Configure appearance, features, merge tags, fonts, localization, display conditions, collaboration, and editor behavior. |
| `dragble-ai` | Configure AI text/image generation, external AI backends, asset storage, and image upload. |
| `dragble-template-importer` | Import Unlayer and Beefree template JSON via `importDesign()`, with image re-hosting (`keep`/`upload`), storage-limit auto-fallback, and fidelity reports. |
| `dragble-mcp` | Connect AI coding agents (Claude Code, Cursor, OpenCode, Codex) or backend AI copilots to live Dragble editor sessions via MCP. |

## How It Works

Each skill is a focused, self-contained knowledge file. Your AI coding assistant reads the relevant skill as context before generating responses -- picking the right one based on your question.

Ask about adding the editor to React? The AI loads `dragble-integration`. Ask about merge tags? It loads `dragble-config`. No manual routing needed.

## Supported AI Tools

- [Claude Code](https://claude.ai)
- [OpenCode](https://opencode.ai)
- [Cursor](https://cursor.sh)
- [GitHub Copilot](https://github.com/features/copilot)
- [Windsurf](https://codeium.com/windsurf)
- [Codex](https://openai.com/codex)

And [50+ more agents](https://www.npmjs.com/package/skills#supported-agents) supported by the `skills` CLI.

## Example Prompts

```
"Add the Dragble editor to my React app with save and load"
"Create a custom product card tool with image, title, price, and buy button"
"Set up auto-save that debounces on design changes"
"Configure external AI callbacks for smart heading generation"
"Set up merge tags for my email templates"
"Enable dark theme with the indigo accent color"
"Configure external S3 storage for image uploads"
"Add collaboration with commenting for reviewer role"
"Import an Unlayer or Beefree JSON template and re-host its images to Dragble storage"
"Connect my Dragble editor to Claude Code or my own AI backend using Dragble MCP"
```

## Packages

| Package | Purpose |
|---------|---------|
| `dragble-react-editor` | React wrapper |
| `dragble-vue-editor` | Vue 3 wrapper |
| `dragble-angular-editor` | Angular wrapper |
| `dragble-types` | Shared TypeScript types |

## Resources

- [Documentation](https://docs.dragble.com)
- [Dashboard](https://developers.dragble.com)
- [GitHub](https://github.com/dragble)

## License

MIT
