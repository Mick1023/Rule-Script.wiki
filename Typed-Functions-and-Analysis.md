# Typed Functions and Analysis

## Typed User Functions

```rulescript
function Format(value: number, prefix: string, enabled: bool):
    if enabled then:
        return prefix + ToString(value);
    endif
    return prefix;
endfunction
```

Supported types are `number`, `string`, `bool`/`boolean`, `array`, `object`, `null`, and `any`. Untyped parameters accept any supported value.

## Typed Host Functions

```csharp
engine.RegisterFunction(
    "Add",
    parameters:
    [
        new("left", RuleScriptValueType.Number),
        new("right", RuleScriptValueType.Number)
    ],
    returnType: RuleScriptValueType.Number,
    function: args => Convert.ToDouble(args[0]) + Convert.ToDouble(args[1]));
```

Typed Host Functions validate argument count and types before invoking the delegate, then validate its return value. Equivalent overloads exist for `RegisterFunctionAsync`.

## Typed Analysis

```csharp
var symbols = engine.Analyze(script);

var variables = symbols.Variables;
var userFunctions = symbols.UserFunctions;
var hostFunctions = symbols.HostFunctions;
```

- `Variables` contains variable names and inferred `RuleScriptValueType` values.
- `UserFunctions` contains User Function names, input parameters, inferred return type, nullability, and export metadata.
- `HostFunctions` contains typed Host Function parameters, return types, async flags, and since v1.5.0, `IsThreadSafe` and `IsVariadic` metadata.
- Since v1.6.0, User Functions and Host Functions can expose `Documentation` metadata for editor hovers and completion details.
- `BuiltinFunctions` contains typed built-in signatures (since v1.4.0).

## Cursor-Aware Completion

```csharp
var symbols = engine.Analyze(script, line, column);
var suggestions = symbols.VisibleVariables;
```

Inside a User Function, visible variables include globals, that function's parameters, and its locals without exposing locals from other functions. `TryAnalyze(script, line, column)` provides best-effort completion for incomplete editor input.
