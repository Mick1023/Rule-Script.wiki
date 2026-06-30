# RuleScript Wiki

RuleScript is a lightweight, embeddable .NET 8 scripting engine for rule-oriented workflows, automation, validation, JSON processing, and host-controlled execution.

## Current Stable Release

The current stable release is **v1.2.0**. It adds realtime semantic diagnostics, host-provided analysis symbols, and independent execution timeout, call-depth, and statement-count limits while keeping v1.1.0 public APIs source compatible.

```bash
dotnet add package RuleScript.Core --version 1.2.0
```

- [v1.2.0 overview and migration notes](v1.2.0-Overview)
- [v1.2.0 API examples](v1.2.0-API-Reference)

## Current Preview

The current preview is **v1.3.0-rc1.0**, the first package in the **v1.3.0+** line. It adds switch statements, guarded and multi-value cases, a `null` literal, and switch diagnostics.

```bash
dotnet add package RuleScript.Core --version 1.3.0-rc1.0
```

- [v1.3.0 overview and migration notes](v1.3.0-Overview)
- [v1.3.0 API reference and examples](v1.3.0-API-Reference)

## Documentation

- [Getting Started](Getting-Started)
- [Language Guide](Language-Guide)
- [Built-in Function Reference](Built-in-Functions)
- [Host Integration](Host-Integration)
- [Debugging and Analysis](Debugging-and-Analysis)
- [Typed Functions and Analysis](Typed-Functions-and-Analysis)
- [API Reference by Class](API-Reference-by-Class)

These pages describe the current stable API and clearly mark preview-only **v1.3.0+** features. Versioned pages summarize the changes and migration considerations for a specific release.

## Release History

- [v1.3.0](v1.3.0-Overview) - preview line; starts at v1.3.0-rc1.0.
- [v1.2.0](v1.2.0-Overview) - current stable release.
- [v1.1.0](v1.1.0-Overview) - previous stable release.
- [v1.0.0](v1.0.0-Overview) - initial stable release.
