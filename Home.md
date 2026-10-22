# RuleScript Wiki

RuleScript is a lightweight, embeddable .NET 8 scripting engine for rule-oriented workflows, automation, validation, JSON processing, and host-controlled execution.

This wiki documents the current stable API and language behavior for **RuleScript.Core v1.16.0** and **RuleScript Language Server v0.4.0**.

Two capabilities define the current line:

- **Host Trigger**: hosts can start a long-running RuleScript runtime, enqueue named trigger requests, and let script-defined handlers process those requests through a dispatcher task.
- **Editor tooling**: `RuleScriptLanguageService` analyzes documents that are still being edited and provides hover, completion, signature help, rename, outline, and folding. The `rulescript-lsp` tool serves the same features over the Language Server Protocol.

## Start Here

- [Getting Started](Getting-Started) - install, execute scripts, run files, register host functions, and start a Host Trigger runtime.
- [Language Guide](Language-Guide) - complete syntax for values, control flow, imports, typed functions, parallel tasks, and Host Trigger dispatchers.
- [Host Trigger](Host-Trigger) - long-running runtime model, `@HostTrigger`, `trigger task`, `dispatch`, `StartAsync`, `TriggerAsync`, and `StopAsync`.
- [Host Integration](Host-Integration) - host functions, async functions, typed metadata, imports, runtime events, and trigger-driven embedding.
- [Built-in Function Reference](Built-in-Functions) - built-in functions available to scripts.
- [Typed Functions and Analysis](Typed-Functions-and-Analysis) - typed user functions, overloads, host function metadata, and editor analysis.
- [Debugging and Analysis](Debugging-and-Analysis) - breakpoints, debug sessions, formatter, diagnostics, document analysis, and Host Trigger runtime debugging.
- [Editor Integration](Editor-Integration) - tolerant document analysis, hover, completion, signature help, rename, outline, and folding for embedded editors such as Monaco.
- [Language Server](Language-Server) - the `rulescript-lsp` tool for VS Code, Neovim, and other LSP editors, plus `rulescript.json` host metadata.
- [API Reference by Class](API-Reference-by-Class) - current public API organized by entry point.

## Current Model

RuleScript is intended to be embedded by a host application. A host can:

- execute one script with `RuleScriptEngine.Execute` or `ExecuteAsync`
- execute a project file with `ExecuteFile` or `ExecuteFileAsync`
- analyze source without executing it through `Analyze` or `TryAnalyze`
- power editor features such as completion, hover, and rename through `RuleScriptLanguageService`
- register synchronous or asynchronous Host Functions
- expose typed signatures and documentation to editor tooling
- run long-lived Host Trigger scripts through `RuleScriptRuntime`

The wiki is maintained as current-version documentation, not release-history documentation.
