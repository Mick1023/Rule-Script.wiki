# API Reference by Class

This reference covers the complete current stable public API in v1.8.0. It is organized by class so host applications can quickly choose the correct entry point without navigating by release version.

For reusable document analysis, navigation, and unified function symbol examples, see the [v1.8.0 API Reference](v1.8.0-API-Reference). Formatting and editor metadata examples remain documented in the [v1.6.0 API Reference](v1.6.0-API-Reference), and parallel examples remain documented in the [v1.5.0 API Reference](v1.5.0-API-Reference).

## Which Class Should I Use?

| Class | Use it for |
|---|---|
| `RuleScriptEngine` | Execute scripts, analyze code, register Host Functions, configure imports, breakpoints, and runtime events. |
| `RuntimeContext` | Exchange variables between the host and a script. |
| `RuleScriptDebugSession` | Run, pause, continue, step, inspect, and stop a debugging session. |
| `RuleScriptAnalysisResult` | Read diagnostics and symbols returned by strict static analysis. v1.8.0 adds unified function symbols through `Functions`. |
| `RuleScriptAnalysisAttempt` | Read partial symbols and diagnostics from incomplete code. |
| `RuleScriptAnalysisCache` | **Since v1.8.0.** Reuse per-document parse and analysis results in editor integrations. |
| `RuleScriptDocumentAnalysisResult` | **Since v1.8.0.** Hold source, tokens, statements, regions, and semantic analysis for one document. |
| `RuleScriptDiagnostic` | Inspect a non-throwing editor diagnostic and its source range. |
| `RuleScriptDiagnosticCodes` | **Since v1.2.0.** Use stable machine-readable semantic diagnostic codes. |
| `RuleScriptDiagnosticSeverity` | **Since v1.2.0.** Distinguish `Info`, `Warning`, and `Error` diagnostics. |
| `RuleScriptVariableSymbol` | Read an analyzed variable name and inferred type. |
| `RuleScriptFunctionSymbol` | Read a unified function symbol for user, imported, host, and built-in functions. v1.8.0 adds `Kind`, source ranges, and origin-specific metadata. |
| `RuleScriptHostFunctionSymbol` | Read a registered typed Host Function signature. In v1.8.0, this remains as a compatibility adapter; prefer `RuleScriptFunctionSymbol`. |
| `RuleScriptBuiltinFunctionSymbol` | **Since v1.4.0.** Read a typed built-in function signature. In v1.8.0, this remains as a compatibility adapter; prefer `RuleScriptFunctionSymbol`. |
| `RuleScriptFunctionKind` | **Since v1.8.0.** Distinguish `User`, `Imported`, `Host`, and `Builtin` function symbols. |
| `RuleScriptDefinitionInfo` | **Since v1.7.0.** Read Go To Definition metadata for editor integrations. |
| `RuleScriptReferenceInfo` | **Since v1.7.0.** Read Find References declaration and usage metadata. |
| `RuleScriptParameterSymbol` | Describe or inspect a typed function parameter. |
| `RuleScriptFunctionAttribute` | **Since v1.5.0.** Register decorated public instance methods and declare their script name/thread safety. v1.6.0 adds documentation metadata and attributed async support. |
| `RuleScriptHostFunctionOptions` | **Since v1.6.0.** Register Host Functions with typed metadata, thread safety, and documentation through one options object. |
| `RuleScriptFormatter` | **Since v1.6.0.** Format valid RuleScript source while preserving comments and editor directives. |
| `RuleScriptLanguageService` / `RuleScriptRegion` | **Since v1.6.0.** Read editor regions and function documentation metadata. v1.7.0 adds Go To Definition and Find References; v1.8.0 adds reusable document analysis overloads. |
| `RuleScriptBreakpoint` | Inspect a breakpoint location and optional condition. |
| `RuleScriptDebugSnapshot` | Inspect globals, locals, and the call stack at a pause point. |
| `RuleScriptRuntimeEvent` | Receive line, print, breakpoint, step, and error notifications. |
| `IImportResolver` | Load scripts from custom storage. |
| `FileSystemImportResolver` | Load scripts from the local file system. |
| `Lexer` / `Parser` | Build tokens or an AST without using the high-level engine. |
| `Interpreter` | Execute an already parsed statement list through the low-level runtime API. |
| `SwitchStatement` / `SwitchCase` / `SwitchLabel` | **Since v1.3.0.** Inspect parsed switch syntax and optional case guards. |
| `ParallelStatementSyntax` / `ParallelExpressionSyntax` / `TaskBlockSyntax` | **Since v1.5.0.** Inspect parsed parallel blocks and their tasks. |

## `RuleScriptEngine`

Namespace: `RuleScript.Core.Runtime`

This is the primary API for most applications.

### Execution

| Member | Function |
|---|---|
| `Execute(string)` | Execute text with a new `RuntimeContext` and return it. |
| `Execute(string, RuntimeContext)` | Execute text using host-provided variables. |
| `ExecuteAsync(...)` | Execute text asynchronously; required for asynchronous Host Functions. |
| `ExecuteFile(string)` | Resolve and execute a script file. |
| `ExecuteFileAsync(...)` | Resolve and execute a script file asynchronously. |
| `Stop()` | Request cancellation of the current engine execution. |

```csharp
var engine = new RuleScriptEngine();
var context = new RuntimeContext();
context.Set("Distance", 519);

engine.Execute("result = Distance > 500;", context);
var result = context.Get<bool>("result");
```

### Runtime and Project Configuration

| Property | Function |
|---|---|
| `MaxLoopIterations` | Maximum iterations allowed for each `while` or `foreach` loop. |
| `LoopIterationLimitEnabled` | Enable or disable the loop limit. |
| `ExecutionTimeout` | **Since v1.2.0.** Maximum elapsed execution time. |
| `ExecutionTimeoutEnabled` | **Since v1.2.0.** Enable or disable the timeout. |
| `MaxCallDepth` | **Since v1.2.0.** Maximum active User Function call depth. |
| `CallDepthLimitEnabled` | **Since v1.2.0.** Enable or disable the call-depth limit. |
| `MaxExecutedStatements` | **Since v1.2.0.** Maximum statements executed in one run. |
| `StatementExecutionLimitEnabled` | **Since v1.2.0.** Enable or disable the statement limit. |
| `WorkingDirectory` | Base directory for relative main-file and import paths. |
| `ScriptFileExtension` | Extension appended to extensionless paths; default is `.rules`. |
| `ImportResolver` | Resolver used by file execution and imports. |
| `StepExecution` | Pause before every executable statement when runtime handlers permit it. |

### Host Functions

| Member | Function |
|---|---|
| `RegisterFunction(...)` | Register or replace a synchronous Host Function. |
| `RegisterFunctionAsync(...)` | Register or replace an asynchronous Host Function. |
| `RegisterFunctions(object)` | **Since v1.5.0.** Register decorated public instance methods; returns the count registered. |
| `UnregisterFunction(string)` | Remove both synchronous and asynchronous registrations with the name. |
| `ClearFunctions()` | Remove all Host Functions. |
| `RegisteredFunctionNames` | Snapshot of all registered Host Function names. |
| `RegisteredHostFunctions` | Typed Host Function signatures registered on the engine. |
| `RegisteredFunctionSymbols` | **Since v1.8.0.** Unified function symbols for registered Host Functions. |

Typed overloads accept `IReadOnlyList<RuleScriptParameterSymbol>` and a `RuleScriptValueType` return type. Legacy untyped overloads remain supported. Since v1.5.0, sync and async overloads accepting `threadSafe` mark functions that may run inside parallel tasks. Since v1.6.0, options-based overloads accept `RuleScriptHostFunctionOptions` for parameters, return type, thread safety, and documentation.

```csharp
engine.RegisterFunction(
    "Add",
    [
        new RuleScriptParameterSymbol("left", RuleScriptValueType.Number),
        new RuleScriptParameterSymbol("right", RuleScriptValueType.Number)
    ],
    RuleScriptValueType.Number,
    args => Convert.ToDouble(args[0]) + Convert.ToDouble(args[1]));
```

### `RuleScriptFunctionAttribute`

Apply this attribute to public instance methods consumed by `RegisterFunctions(object)`.

| Property | Function |
|---|---|
| `Name` | Optional script-visible name; the CLR method name is used when omitted. |
| `ThreadSafe` | Allows the function to be invoked from v1.5.0 parallel tasks. |
| `Documentation` | **Since v1.6.0.** Exposes Host Function documentation to analysis and editor tooling. |

`RegisterFunctions` infers parameter and return metadata from CLR types. Since v1.6.0, attributed methods may return `Task` or `Task<T>`; a final `CancellationToken` parameter is injected by the engine and omitted from script-visible metadata.

### Formatting and Editor Metadata (v1.6.0)

| Member | Function |
|---|---|
| `RuleScriptFormatter.Format(source)` | Format valid source with canonical spacing, four-space indentation, normalized block layout, and preserved comments/directives. |
| `RuleScriptLanguageService.GetRegions(source)` | Return named, nested `#region` / `#endregion` source ranges. |
| `RuleScriptLanguageService.GetFunctionDocumentation(source, functionName)` | Return normalized `///` documentation for a user function. |
| `Parser.Regions` | Exposes region metadata after parsing. |

### Navigation and Reusable Document Analysis (v1.7.0-v1.8.0)

| Member | Function |
|---|---|
| `RuleScriptLanguageService.GetDefinition(source, line, column)` | **Since v1.7.0.** Return definition metadata for the symbol at a one-based source position. |
| `RuleScriptLanguageService.GetDefinition(engine, source, line, column)` | **Since v1.7.0.** Use engine metadata such as Host Function registrations and imports while resolving definitions. |
| `RuleScriptLanguageService.FindReferences(...)` | **Since v1.7.0.** Return declaration and usage metadata for the symbol at a one-based source position. |
| `RuleScriptLanguageService.AnalyzeDocument(source)` | **Since v1.8.0.** Parse and analyze a document once for reuse by editor features. |
| `RuleScriptLanguageService.AnalyzeDocument(engine, source)` | **Since v1.8.0.** Analyze a document with a configured engine. |
| `RuleScriptLanguageService.GetDefinition(document, line, column)` | **Since v1.8.0.** Reuse a prior `RuleScriptDocumentAnalysisResult`. |
| `RuleScriptLanguageService.FindReferences(document, line, column)` | **Since v1.8.0.** Reuse a prior `RuleScriptDocumentAnalysisResult`. |

```csharp
var document = RuleScriptLanguageService.AnalyzeDocument(engine, source);

var definition = RuleScriptLanguageService.GetDefinition(document, line: 4, column: 1);
var references = RuleScriptLanguageService.FindReferences(document, line: 4, column: 1);
```

### Analysis

| Member | Function |
|---|---|
| `Analyze(string)` | Strictly parse current code and return symbols; throws on syntax errors. |
| `Analyze(string, line, column)` | Strict analysis plus variables visible at the cursor. |
| `TryAnalyze(string)` | Return partial symbols and diagnostics for incomplete code. |
| `TryAnalyze(string, line, column)` | Best-effort analysis plus cursor-visible variables. |
| `GetVariableNames(RuntimeContext)` | Return a sorted snapshot of runtime variable names. |
| `KnownVariables` | **Since v1.2.0.** Snapshot of host-provided symbols used by semantic analysis. |
| `SetKnownVariable(name, type)` | **Since v1.2.0.** Add or replace a host-provided analysis variable. |
| `RemoveKnownVariable(name)` | **Since v1.2.0.** Remove one known variable. |
| `ClearKnownVariables()` | **Since v1.2.0.** Remove all known variables. |

Analysis reads current script and import content but does not execute it.

### Breakpoints and Events

| Member | Function |
|---|---|
| `AddBreakpoint(...)` | Add a line breakpoint, optionally scoped to a file. |
| `AddBreakpoint(..., condition)` | Add a conditional breakpoint using a RuleScript boolean expression. |
| `RemoveBreakpoint(...)` | Remove breakpoints at a file and line. |
| `ClearBreakpoints()` | Remove every breakpoint. |
| `Breakpoints` | Snapshot of registered `RuleScriptBreakpoint` values. |
| `RuntimeEventHandler` | Synchronous runtime-event callback. |
| `RuntimeEventHandlerAsync` | Asynchronous runtime-event callback. |

## `RuntimeContext`

Namespace: `RuleScript.Core.Runtime`

Stores the variables shared by the host and the running script.

| Member | Function |
|---|---|
| `Set(name, value)` | Add or replace a host/script variable. |
| `Get(name)` / `Get<T>(name)` | Read a variable; throws when missing. |
| `TryGet(name, out value)` | Read without throwing when missing. |
| `GetOrDefault(...)` | Read with an untyped or typed fallback value. |
| `Contains(name)` | Test whether a variable exists. |
| `Remove(name)` / `Clear()` | Remove one or all variables. |
| `GetValue(name)` / `SetValue(name, RuntimeValue)` | Access the low-level runtime wrapper. |
| `Variables` | Read-only snapshot of names and `RuntimeValue` objects. |
| `VariableNames` | Sorted name snapshot. |
| `CurrentLocation` | Last source location reported during execution. |

Each execution can reuse an existing context or create a fresh one.

## `RuleScriptDebugSession`

Namespace: `RuleScript.Core.Runtime`

Provides host-controlled debugging on top of a `RuleScriptEngine`.

| Member | Function |
|---|---|
| `RunAsync(...)` | Run script text on a background task. |
| `RunFileAsync(...)` | Run a script file on a background task. |
| `WaitForPauseAsync(...)` | Wait for a breakpoint or step pause. |
| `Continue()` | Resume until the next breakpoint or completion. |
| `StepOver()` | Execute one statement and pause before the next one. |
| `Stop()` | Cancel a running or paused debug session. |
| `IsPaused` | Whether the session is currently paused. |
| `CurrentPause` | Most recent pause `RuleScriptRuntimeEvent`. |
| `CurrentSnapshot` | Globals, locals, and call stack captured at the pause. |
| `Context` | Context used by the current or most recent run. |
| `RuntimeEvent` | Event raised for every runtime notification seen by the session. |

```csharp
var session = new RuleScriptDebugSession(engine);
var run = session.RunFileAsync("main.rules");

var pause = await session.WaitForPauseAsync();
Console.WriteLine(pause.Location.Line);
session.StepOver();
pause = await session.WaitForPauseAsync();
session.Continue();

var context = await run;
```

## Analysis Classes

### `RuleScriptAnalysisResult`

Returned by `Analyze` and available through `RuleScriptAnalysisAttempt.Symbols`.

| Property | Content |
|---|---|
| `VariableNames` | All discovered variable names. |
| `Variables` | Variables with inferred or declared `RuleScriptValueType`. |
| `VisibleVariableNames` / `VisibleVariables` | Variables visible at the requested cursor. |
| `UserFunctionNames` / `UserFunctions` | Local and imported User Functions and signatures. |
| `HostFunctionNames` / `HostFunctions` | Registered Host Functions and typed signatures. |
| `BuiltinFunctionNames` | Built-ins available to the script. |
| `BuiltinFunctions` | **Since v1.4.0.** Typed built-in signatures. |
| `Functions` | **Since v1.8.0.** Unified function symbols for user, imported, host, and built-in functions. |
| `FunctionNames` | Combined User, Host, and built-in names. |
| `ImportAliases` | Aliases declared by imports. |
| `Diagnostics` | **Since v1.2.0.** Semantic diagnostics produced by strict analysis. |

### `RuleScriptAnalysisAttempt`

| Property | Content |
|---|---|
| `Success` | `true` when analysis has no error diagnostics; warnings are allowed **since v1.2.0**. |
| `Symbols` | Partial or complete `RuleScriptAnalysisResult`. |
| `Diagnostics` | Non-throwing syntax diagnostics and, **since v1.2.0**, semantic diagnostics. |

### Symbol Classes

| Class | Important properties |
|---|---|
| `RuleScriptVariableSymbol` | `Name`, `Type`, `IsReadOnly`, `IsExported` |
| `RuleScriptFunctionSymbol` | `Name`, `Parameters`, `ReturnType`, `IsReturnTypeNullable`, `IsExported`, `Documentation`, `Kind`, `Location`, `Range`, `HostMetadata`, `BuiltinMetadata`, `ImportMetadata` |
| `RuleScriptHostFunctionSymbol` | `Name`, `Parameters`, `ReturnType`, `IsAsync`, `IsThreadSafe`, `IsVariadic`, `Documentation` |
| `RuleScriptBuiltinFunctionSymbol` | `Name`, `Parameters`, `ReturnType`, `Documentation` |
| `RuleScriptParameterSymbol` | `Name`, `Type` |
| `RuleScriptValueType` | `Unknown`, `Any`, `Null`, `Number`, `String`, `Boolean`, `Array`, `Object` |

`RuleScriptFunctionSymbol` is the preferred editor-facing function symbol model in v1.8.0. Use `Kind` to distinguish user-defined, imported, host, and built-in functions. `RuleScriptHostFunctionSymbol` and `RuleScriptBuiltinFunctionSymbol` remain available for compatibility.

### `RuleScriptAnalysisCache`

Use `RuleScriptAnalysisCache` when an editor keeps multiple open documents and wants to avoid reparsing unchanged source text.

```csharp
var cache = new RuleScriptAnalysisCache(engine);
var document = cache.GetOrAnalyze("main.rules", source);

var definition = RuleScriptLanguageService.GetDefinition(document, 4, 1);
```

`GetOrAnalyze` replaces the cached document when source text changes. `TryGetDocument`, `Remove`, and `Clear` manage cache lifetime.

## Diagnostics and Source Classes

| Class | Function |
|---|---|
| `RuleScriptDiagnostic` | Editor diagnostic with `Message`, location fields, token text, source file, and optional `Range`. `Code` and `Severity` are available **since v1.2.0**. |
| `RuleScriptDiagnosticCodes` | Stable diagnostic constants. `DuplicateCase` and `MissingDefaultBranch` were added in v1.3.0; `PropertyNotFound` through `DuplicateObjectProperty` in v1.4.0; parallel codes `RS3001` through `RS3008` in v1.5.0. |
| `RuleScriptDiagnosticSeverity` | **Since v1.2.0.** `Info`, `Warning`, and `Error`. |
| `RuleScriptException` | Base class for thrown RuleScript failures and their source information. |
| `SyntaxException` | Lexer or parser failure. |
| `RuntimeException` | Runtime or Host Function failure. |
| `RuleScriptSourceLocation` | File plus optional 1-based line and column. |
| `RuleScriptSourceRange` | Half-open start/end range; `EndColumn` is exclusive. |

Use exceptions for strict parse/execution failure and `RuleScriptDiagnostic` for non-throwing `TryAnalyze` results.

## Runtime Event and Debug Model Classes

### `RuleScriptRuntimeEvent`

Properties: `Kind`, `Location`, `Message`, `Value`, `Exception`, `Range`, and `DebugSnapshot`.

`RuleScriptRuntimeEventKind` values:

- `CurrentLineChanged`
- `Print`
- `BreakpointHit`
- `StepPaused`
- `Error`

Handlers return a `RuleScriptExecutionDirective`:

- `Continue`
- `StepOver`

### `RuleScriptBreakpoint`

Contains `File`, 1-based `Line`, and an optional `Condition` expression.

### `RuleScriptDebugSnapshot`

Contains `Location`, `Globals`, `Locals`, and `CallStack` for the current pause point.

## Import Classes

### `IImportResolver`

Implement this interface to load files from memory, a database, a network store, or another virtual file system.

```csharp
public interface IImportResolver
{
    string GetFullPath(string path);
    bool Exists(string path);
    string ReadAllText(string path);
}
```

### `FileSystemImportResolver`

The default `IImportResolver`. It normalizes local paths, checks file existence, and reads complete script text.

## Low-Level Language Classes

Most hosts should use `RuleScriptEngine`. The following classes are available when building custom tooling or a lower-level pipeline.

| Class | Public API |
|---|---|
| `Lexer` | `Lexer(string source)`, `Tokenize()` |
| `Token` / `TokenType` | Represent token kind, source text, literal value, line, and column. v1.5.0 adds `Parallel`, `Task`, `EndParallel`, and `EndTask`; v1.6.0 adds comment and region token kinds for tooling. |
| `Parser` | `Parser(tokens)`, `Parse()`, `ParseWithDiagnostics()` |
| `RuleScriptParseResult` | `Statements`, `Diagnostics`, `Success` |
| `Interpreter` | Construct with `BuiltinFunctions`; execute parsed statements synchronously or asynchronously. |
| `BuiltinFunctions` | `Names`, `Register`, `Invoke`, `TryInvoke` |
| `RuntimeValue` | Wrap a runtime value through `Value`, `FromObject`, and `As<T>()`. |

### AST Base Classes

- `Statement` is the base record for executable and declarative statements.
- `Expression` is the base record for value-producing expressions.

### Statement Records

`VarStatement`, `AssignmentStatement`, `GlobalAssignmentStatement`, `ExpressionStatement`, `IfStatement`, `WhileStatement`, `ForeachStatement`, `FunctionDeclarationStatement`, `ImportStatement`, `ReturnStatement`, `BreakStatement`, and `ContinueStatement`.

**Since v1.3.0:** `SwitchStatement` contains ordered `SwitchCase` records; each case contains one or more `SwitchLabel` records with an optional `Guard` expression.

**Since v1.4.0:** `ConstStatement`, `TargetAssignmentStatement`, and `DestructuringVarStatement`, plus `ArrayDestructuringPattern` and `ObjectDestructuringPattern`.

**Since v1.5.0:** `ParallelStatementSyntax` contains ordered `TaskBlockSyntax` records.

`FunctionParameterDefinition` describes a parsed function parameter through `Name` and optional `TypeName`; `FunctionDeclarationStatement.ParameterDefinitions` exposes these typed definitions while `Parameters` remains the name-only view.

### Expression Records

`LiteralExpression`, `IdentifierExpression`, `GlobalIdentifierExpression`, `ArrayExpression`, `UnaryExpression`, `BinaryExpression`, `FunctionCallExpression`, `ModuleFunctionCallExpression`, `IndexExpression`, and `MemberAccessExpression`.

**Since v1.4.0:** `ObjectLiteralExpression`, `ObjectProperty`, `ConditionalMemberAccessExpression`, and `NullCoalescingExpression`.

**Since v1.5.0:** `ParallelExpressionSyntax` contains ordered `TaskBlockSyntax` records and evaluates to an ordered result array.

## Related Documentation

- [Getting Started](Getting-Started)
- [Language Guide](Language-Guide)
- [Built-in Function Reference](Built-in-Functions)
- [Host Integration](Host-Integration)
- [Debugging and Analysis](Debugging-and-Analysis)
- [Typed Functions and Analysis](Typed-Functions-and-Analysis)
