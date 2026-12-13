---
name: dragble-template-importer
description: Import external Unlayer and Beefree JSON templates into the Dragble editor using sdk.importDesign(). Covers format auto-detection, React/Vue/Angular/Vanilla JS usage, image re-hosting (keep vs upload), automatic storage-limit fallback, fidelity reporting, validation summaries, and the design:imported event.
license: MIT
metadata:
  author: dragble
  version: "1.0"
---

# Dragble Template Importer (Unlayer & Beefree Migration)

## Overview

`importDesign()` migrates existing **Unlayer** and **Beefree** JSON templates into Dragble's native design format in a single SDK call. The importer runs inside the editor, converts layouts, blocks, merge tags, display conditions, and mobile overrides, loads the converted design onto the canvas, and optionally re-hosts external/base64 images into your project storage.

### Supported Source Formats

| Format | Schemas & Versions Supported | `options.format` Hint |
|---|---|---|
| **Unlayer** | Schema v7–v27+ (`body.rows`, `headers`, `footers`, `cols`) and `{ name, type, design }` export envelopes | `"unlayer"` or `"auto"` |
| **Beefree** | Full Native JSON (`page.body` / `page.rows` / `descriptor`) and Simple Schema (`template.rows` / `weight` / flat modules) | `"beefree"` or `"auto"` |
| **Dragble** | Native Dragble `DesignJson` passthrough (still supports `images: "upload"` asset re-hosting) | `"dragble"` or `"auto"` |

---

## Quick Start

Always call `importDesign()` **after** the editor emits `ready` / `editor:ready`. It returns `Promise<ImportDesignResult>`.

### React

```tsx
import { useRef } from "react";
import {
  DragbleEditor,
  type DragbleEditorRef,
  type ImportDesignResult,
} from "dragble-react-editor";

export default function TemplateMigrator() {
  const editorRef = useRef<DragbleEditorRef>(null);

  const handleImport = async (externalJson: unknown) => {
    const editor = editorRef.current?.editor;
    if (!editor) return;

    const result: ImportDesignResult = await editor.importDesign(externalJson, {
      format: "auto",
      images: "upload",
      fallbackMode: "html",
    });

    if (!result.success || !result.design) {
      console.error("Import failed:", result.report.warnings);
      return;
    }

    console.log(
      `Imported ${result.report.sourceFormat} (${result.report.fidelityScore}% fidelity)`,
      result.report.stats,
    );

    // Persist the converted native Dragble JSON and rendered HTML
    const html = await editor.exportHtml({ minify: true });
    await saveTemplateToBackend({ designJson: result.design, html });
  };

  return (
    <DragbleEditor
      ref={editorRef}
      editorKey="ek_your_editor_key"
      editorMode="email"
      height="800px"
    />
  );
}
```

### Vue 3

```vue
<template>
  <DragbleEditor
    ref="editorRef"
    editor-key="ek_your_editor_key"
    editor-mode="email"
    height="800px"
  />
</template>

<script setup lang="ts">
import { ref } from "vue";
import { DragbleEditor, type ImportDesignResult } from "dragble-vue-editor";

const editorRef = ref<InstanceType<typeof DragbleEditor>>();

async function importTemplate(externalJson: unknown) {
  const result: ImportDesignResult | undefined =
    await editorRef.value?.importDesign(externalJson, {
      format: "auto",
      images: "upload",
      fallbackMode: "html",
    });

  if (result?.success) {
    console.log("Imported design:", result.design, result.report);
  }
}
</script>
```

### Angular

```typescript
import { Component, ViewChild } from "@angular/core";
import {
  DragbleEditorComponent,
  type ImportDesignResult,
} from "dragble-angular-editor";

@Component({
  selector: "app-template-migrator",
  template: `
    <dragble-editor
      #editor
      editorKey="ek_your_editor_key"
      editorMode="email"
      height="800px"
    ></dragble-editor>
  `,
})
export class TemplateMigratorComponent {
  @ViewChild("editor") editor!: DragbleEditorComponent;

  async importTemplate(externalJson: unknown) {
    const result: ImportDesignResult = await this.editor.importDesign(
      externalJson,
      {
        format: "auto",
        images: "upload",
        fallbackMode: "html",
      },
    );

    if (result.success) {
      console.log("Fidelity score:", result.report.fidelityScore);
    }
  }
}
```

### Vanilla JavaScript

```javascript
dragble.addEventListener("editor:ready", async () => {
  const result = await dragble.importDesign(externalJson, {
    format: "auto",
    images: "upload",
    fallbackMode: "html",
  });

  if (result.success) {
    console.log("Converted Dragble JSON:", result.design);
    console.log("Import stats:", result.report.stats);
  }
});
```

---

## Signature & Options

```ts
importDesign(
  design: unknown,
  options?: ImportDesignOptions,
): Promise<ImportDesignResult>
```

### `ImportDesignOptions`

| Option | Type | Default | Description |
|---|---|---|---|
| `format` | `"auto" \| "unlayer" \| "beefree" \| "dragble"` | `"auto"` | Source format hint. `"auto"` inspects the payload structure to identify Unlayer, Beefree, or native Dragble. |
| `images` | `"keep" \| "upload"` | `"keep"` | `"keep"` retains original external URLs. `"upload"` downloads and re-hosts extracted external/base64 images into your project storage. |
| `fallbackMode` | `"html" \| "skip"` | `"html"` | How unsupported custom/add-on blocks are handled: `"html"` degrades markup into an HTML block; `"skip"` omits them with a warning. |
| `preserveHistory` | `boolean` | `true` | Keep undo/redo history intact when loading the converted design into the editor. |
| `runAudit` | `boolean` | `false` | Run Dragble's built-in design audit immediately after import and include `result.audit`. |

---

## Image Re-Hosting & Storage-Limit Auto-Fallback

When you pass `images: "upload"`, the importer extracts unique image URLs across body/row/column backgrounds, image blocks, video thumbnails, carousels, and inline `<img>` tags inside HTML blocks, then uploads them in one batch:

- **Auto-routed storage:** Uploads route automatically to either Dragble's managed R2 storage or your project's configured external S3/R2 storage backend.
- **Enterprise guardrails:** Enforces SSRF protection on remote URLs, MIME type validation, a **15 MB** per-image cap, a **100-URL** batch cap, URL deduplication, and skips dynamic merge-tag image URLs (such as `{{product.image}}`).
- **Automatic storage-limit fallback:** If your Dragble storage quota is exceeded or a custom S3/R2 bucket returns a storage-full / quota error mid-batch, the importer stops attempting further uploads, keeps original external URLs for remaining images so the import never crashes, and emits a `STORAGE_LIMIT_REACHED` warning in `result.report.warnings`.

```ts
const result = await editor.importDesign(beefreeJson, {
  images: "upload",
});

const storageWarning = result.report.warnings.find(
  (w) => w.code === "STORAGE_LIMIT_REACHED",
);
if (storageWarning) {
  console.warn("Reverted remaining images to source URLs:", storageWarning.message);
}
```

---

## Return Value & Events

### `ImportDesignResult`

```ts
type DetectedTemplateFormat = "dragble" | "unlayer" | "beefree" | "unknown";

interface ImportWarning {
  code: string;
  severity: "info" | "warning" | "error";
  message: string;
  sourcePath?: string;
  targetElementId?: string;
  blockType?: string;
}

interface ImportStats {
  rowsImported: number;
  columnsImported: number;
  blocksImported: number;
  blocksDegraded: number;
  blocksSkipped: number;
  assetsFound: number;
  assetsUploaded: number;
  assetsFailed: number;
  displayConditionsPreserved: number;
  mobileOverridesPreserved: number;
}

interface ImportReport {
  sourceFormat: DetectedTemplateFormat;
  sourceSchemaVersion?: number | string;
  fidelityScore: number; // 0-100
  stats: ImportStats;
  warnings: ImportWarning[];
}

interface ImportValidationSummary {
  validRowsCount: number;
  invalidRowsCount: number;
  validColumnsCount: number;
  invalidColumnsCount: number;
  validContentsCount: number;
  invalidContentsCount: number;
}

interface ImportDesignResult {
  success: boolean;
  design: DesignJson | null; // Converted native Dragble JSON loaded into the editor
  report: ImportReport;
  validation?: ImportValidationSummary;
  audit?: AuditResult;       // Populated when options.runAudit is true
}
```

### `"design:imported"` Event

Every successful `importDesign()` call emits `"design:imported"`:

```ts
const unsubscribe = editor.addEventListener("design:imported", (payload) => {
  console.log("Imported format:", payload.report.sourceFormat);
  console.log("Fidelity score:", payload.report.fidelityScore);
});
```

---

## What Gets Preserved

- **Multi-column layouts:** Converts Unlayer ratio/percentage splits and Beefree 12-column weights (`grid-columns` / `weight`) into normalized Dragble column percentages.
- **Content blocks:** Text/paragraph (with XSS-safe HTML sanitization that keeps merge tags intact), heading, button, image (preserving `autoWidth` / fixed-width sizing), dividers (transparent/`0px` dividers map cleanly to spacers), social icons, Beefree `icons` modules, menus, countdown timers, videos, carousels, forms, and raw HTML blocks.
- **Responsive & conditional rules:** Row display conditions (`hideable` / conditional syntax), hide-on-desktop / hide-on-mobile flags, stacking order, and mobile style overrides.

---

## Common Mistakes & Troubleshooting

### 1. Passing an unparsed JSON string
Pass a parsed JavaScript object (from `JSON.parse(fileText)`), not a raw JSON string, or check `typeof input === "string"` and parse it before calling `importDesign()`.

### 2. Calling `importDesign()` before `editor:ready`
Wait for `onReady` / `@ready` / `(ready)` / `addEventListener("editor:ready")` before calling `importDesign()`. Calling it earlier throws because the editor iframe is not ready.

### 3. Passing external JSON directly to `loadDesign()`
`loadDesign()` expects native Dragble `DesignJson` and will not convert Unlayer or Beefree schemas. Always use `importDesign()` first to migrate external formats, then persist `result.design` (native Dragble JSON) so future reloads can use `loadDesign(savedDesign)`.

### 4. Only keeping temporary external URLs for production emails
By default, `images` is `"keep"`, meaning converted blocks still point to third-party image CDNs (Unlayer/Beefree URLs). If those old accounts expire or delete images, your email images will break — pass `images: "upload"` for permanent migration into your project's storage.
