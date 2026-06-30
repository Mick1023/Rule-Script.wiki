# Debugging and Analysis

## Breakpoints

```csharp
engine.AddBreakpoint("main.rules", 3);
engine.AddBreakpoint("main.rules", 5, "score > 80");

var session = new RuleScriptDebugSession(engine);
var runTask = session.RunFileAsync("main.rules");

var pause = await session.WaitForPauseAsync();
session.StepOver();
pause = await session.WaitForPauseAsync();
session.Continue();

var context = await runTask;
```

Use `Stop()` to cancel a running or paused debug session.

At a pause point, `RuleScriptDebugSession.CurrentSnapshot` exposes the current source location, global variables, function locals, and active call stack.

## Static Analysis

```csharp
var symbols = engine.Analyze(script);

var variables = symbols.VariableNames;
var functions = symbols.FunctionNames;
var imports = symbols.ImportAliases;
var typedVariables = symbols.Variables;
var userFunctions = symbols.UserFunctions;
var hostFunctions = symbols.HostFunctions;
```

`Analyze` does not execute the script. It returns script variables, inferred types, User Function signatures, registered Host Function signatures, built-ins, and import aliases.

For cursor-aware completion, call `Analyze(script, line, column)` and read `VisibleVariables` or `VisibleVariableNames`.

For incomplete editor input:

```csharp
var attempt = engine.TryAnalyze(script);

if (!attempt.Success)
{
    foreach (var diagnostic in attempt.Diagnostics)
    {
        Console.WriteLine(diagnostic.Message);
    }
}
```

Best-effort analysis collects recoverable syntax errors while preserving partial symbols when possible.

## Semantic Diagnostics — Since v1.2.0

`Analyze` and `TryAnalyze` report undefined symbols, incompatible known types, and duplicate declarations without caching previous source text.

```csharp
engine.SetKnownVariable("Distance", RuleScriptValueType.Number);

var attempt = engine.TryAnalyze(script);

foreach (var diagnostic in attempt.Diagnostics)
{
    Console.WriteLine($"{diagnostic.Code} {diagnostic.Severity}: {diagnostic.Message}");
}
```

New APIs marked **Since v1.2.0**:

- `RuleScriptDiagnosticCodes`
- `RuleScriptDiagnosticSeverity`
- `RuleScriptDiagnostic.Code`
- `RuleScriptDiagnostic.Severity`
- `RuleScriptAnalysisResult.Diagnostics`
- `RuleScriptEngine.KnownVariables`
- `RuleScriptEngine.SetKnownVariable(...)`
- `RuleScriptEngine.RemoveKnownVariable(...)`
- `RuleScriptEngine.ClearKnownVariables()`

## Runtime Limits — Since v1.2.0

Each new limit has an independent enable switch, matching the existing loop-iteration limit pattern.

```csharp
var engine = new RuleScriptEngine
{
    ExecutionTimeout = TimeSpan.FromSeconds(10),
    ExecutionTimeoutEnabled = true,
    MaxCallDepth = 50,
    CallDepthLimitEnabled = true,
    MaxExecutedStatements = 100_000,
    StatementExecutionLimitEnabled = true
};
```

Set an `...Enabled` property to `false` to disable only that limit. The limits apply to synchronous, asynchronous, file, and debug-session execution.
