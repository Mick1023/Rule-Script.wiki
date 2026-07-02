# RuleScript Wiki

RuleScript is a lightweight, embeddable .NET 8 scripting engine for rule-oriented workflows, automation, validation, JSON processing, and host-controlled execution.

## Current Stable Release

The current stable release is **v1.3.0**. It adds non-fallthrough `switch` statements, guarded and multi-value cases, a `null` literal, and switch-specific diagnostics while preserving v1.2.0 script and host API compatibility.

```bash
dotnet add package RuleScript.Core --version 1.3.0
```

- [v1.3.0 overview and migration notes](v1.3.0-Overview)
- [v1.3.0 API reference and examples](v1.3.0-API-Reference)

## Current Prerelease

**v1.4.0-rc1.0** adds object literals, nested assignment, null-safe operators, destructuring, explicit module exports, collection mutation helpers, and richer type analysis.

```bash
dotnet add package RuleScript.Core --version 1.4.0-rc1.0
```

- [v1.4.0 overview and migration notes](v1.4.0-Overview)
- [v1.4.0 API reference and examples](v1.4.0-API-Reference)

## Documentation

- [Getting Started](Getting-Started)
- [Language Guide](Language-Guide)
- [Built-in Function Reference](Built-in-Functions)
- [Host Integration](Host-Integration)
- [Debugging and Analysis](Debugging-and-Analysis)
- [Typed Functions and Analysis](Typed-Functions-and-Analysis)
- [API Reference by Class](API-Reference-by-Class)

These pages describe the complete current stable language and API. Versioned pages summarize the changes and migration considerations for a specific release.

## Release History

- [v1.4.0](v1.4.0-Overview) - current release candidate.
- [v1.3.0](v1.3.0-Overview) - current stable release.
- [v1.2.0](v1.2.0-Overview) - previous stable release.
- [v1.1.0](v1.1.0-Overview) - previous stable release.
- [v1.0.0](v1.0.0-Overview) - initial stable release.
