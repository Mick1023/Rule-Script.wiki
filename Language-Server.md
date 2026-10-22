# Language Server

`RuleScript.LanguageServer` is a dotnet tool, `rulescript-lsp`, that serves RuleScript `.rules` files over the [Language Server Protocol](https://microsoft.github.io/language-server-protocol/) on stdio. It is built on the [Editor Integration](Editor-Integration) APIs of `RuleScript.Core` and is versioned separately. The current version is **v0.4.0**, built on RuleScript.Core v1.16.0.

Use the language server for external editors such as VS Code, Neovim, Helix, or Zed. An app that embeds its own editor in the same .NET process can call `RuleScriptLanguageService` directly instead.

## Install

```bash
dotnet tool install --global RuleScript.LanguageServer
```

The server communicates over stdio:

```bash
rulescript-lsp
```

## Features

| LSP request | Behavior |
|---|---|
| `textDocument/publishDiagnostics` | Syntax and semantic diagnostics, refreshed on every change. Incomplete documents are analyzed tolerantly. |
| `textDocument/definition` | Functions, variables, parameters, and exported functions in imported files. |
| `textDocument/references` | All usages of the symbol under the cursor. |
| `textDocument/hover` | Signature with parameter and return types, plus `///` documentation. |
| `textDocument/completion` | In-scope variables and parameters, functions, import aliases, keywords, and block snippets; import members after `alias.`; `@HostTrigger` after `@`. |
| `textDocument/signatureHelp` | Parameter hints for the surrounding call, triggered by `(` and `,`. |
| `textDocument/rename`, `textDocument/prepareRename` | Renames variables, parameters, loop variables, and non-exported functions. Rejected renames return an LSP `RequestFailed` error with the reason. |
| `textDocument/documentSymbol` | Outline of imports, functions (with locals), variables, and constants. |
| `textDocument/foldingRange` | `#region` blocks, multi-line statements and blocks, and comments. Closing keywords stay visible. |
| `textDocument/formatting` | `RuleScriptFormatter`. Documents with syntax errors are left unchanged. |

Documents are synchronized in full on each change. Relative imports resolve from the document's own location and read unsaved edits from open editor buffers.

## Host Metadata (`rulescript.json`)

Host Functions and context variables are registered by the host application at runtime, so the server cannot see them. Declare them in a `rulescript.json` at the root of a workspace folder:

```jsonc
{
  "hostFunctions": [
    {
      "name": "GetDistance",
      "parameters": [{ "name": "sensorId", "type": "string" }],
      "returnType": "number",
      "documentation": "Reads a distance sensor."
    }
  ],
  "variables": [
    { "name": "Distance", "type": "number" }
  ]
}
```

Declared symbols get hover, completion, and signature help, and are no longer reported as undefined.

- Types are `any`, `null`, `number`, `string`, `boolean` (or `bool`), `array`, `object`, and `void`.
- Comments and trailing commas are allowed.
- Missing or unknown Host Function types fall back to `any`. Invalid entries are reported in the client's output log and skipped without stopping the server.
- The file is reloaded when it changes, if the client supports file watching.
- The manifest only describes metadata for analysis; the server never runs Host Functions.

## Workspace Folders

Each workspace folder gets its own engine, with that folder as `WorkingDirectory` and its own `rulescript.json`. A document belongs to the innermost folder that contains it.

## Editor Setup

### Neovim (0.11+)

```lua
vim.filetype.add({ extension = { rules = "rulescript" } })

vim.lsp.config("rulescript", {
  cmd = { "rulescript-lsp" },
  filetypes = { "rulescript" },
  root_markers = { ".git" },
})
vim.lsp.enable("rulescript")
```

### Other Editors

Any LSP client can launch `rulescript-lsp` over stdio for files with the `.rules` extension and the `rulescript` language id.

## Limitations

- Diagnostics of documents that import an edited file refresh when that file is saved. Hover, completion, and navigation see unsaved edits immediately.
- Rename does not update other files, so exported symbols cannot be renamed.
- Workspace folders added after startup are picked up only after the server restarts.
- Snippets are offered only to clients that declare snippet support.

## Related Documentation

- [Editor Integration](Editor-Integration)
- [Host Integration](Host-Integration)
- [API Reference by Class](API-Reference-by-Class)
