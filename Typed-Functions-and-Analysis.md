# Typed Functions and Analysis

RuleScript uses a typed function and overload model. User, host, and built-in functions participate in one signature-based resolution model.

## Typed User Functions

```rulescript
function Format(value: number, prefix: string, enabled: bool) -> string:
    if enabled then:
        return prefix + ToString(value);
    endif

    return prefix;
endfunction
```

Supported type names are:

- `any`
- `null`
- `number`
- `string`
- `bool` / `boolean`
- `array`
- `object`
- `void`

Untyped parameters accept any value. Old-style functions remain valid, but new code should declare parameter and return types when the contract matters.

Analysis reports a warning for every function parameter without a type annotation, whether or not the function declares a return type:

```text
Function 'Test' parameter 'a' has no declared type. Consider adding a parameter type annotation.
```

The warning lists only the untyped parameters, and an explicit `any` satisfies it. Untyped scripts still run.

## Void Functions

```rulescript
function Notify(message: string) -> void:
    Print(message);
    return;
endfunction
```

`void` functions must not return a value. `return;` is valid.

## Function Overloads

Functions may share a name when their parameter signatures differ:

```rulescript
function Format(value: number) -> string:
    return ToString(value);
endfunction

function Format(value: string) -> string:
    return value;
endfunction
```

Duplicate signatures are rejected. Overloads with the same name must use the same declared return type.

Overload resolution uses function name, argument count, argument type compatibility, and exact matches before `any`. Return type does not participate in overload resolution. Runtime does not perform automatic type conversion for overload selection.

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

## Unified Function Symbols

Use `RuleScriptAnalysisResult.Functions` for current editor-facing metadata:

```csharp
RuleScriptAnalysisResult symbols = engine.Analyze(script);

foreach (var function in symbols.Functions)
{
    Console.WriteLine($"{function.Kind}: {function.Signature}");
}
```

`RuleScriptFunctionSymbol.Kind` identifies:

- `User`
- `Imported`
- `Host`
- `Builtin`

`RuleScriptFunctionSymbol` can expose parameters, return type, declared return type, documentation, source location, import metadata, host metadata, built-in metadata, and Host Trigger metadata.

## Compatibility Projections

These APIs remain available for compatibility, but new integrations should prefer `Functions` and `RuleScriptFunctionSymbol`:

- `UserFunctions`
- `HostFunctions`
- `BuiltinFunctions`
- `UserFunctionNames`
- `HostFunctionNames`
- `BuiltinFunctionNames`
- `FunctionNames`
- `RuleScriptHostFunctionSymbol`
- `RuleScriptBuiltinFunctionSymbol`

`RuleScriptHostFunctionSymbol` and `RuleScriptBuiltinFunctionSymbol` are compatibility adapters around the unified symbol model.

## Cursor-Aware Analysis

```csharp
var symbols = engine.Analyze(script, line, column);
var suggestions = symbols.VisibleVariables;
```

Inside a function, visible variables include globals, that function's parameters, and its locals without exposing locals from other functions. `TryAnalyze(script, line, column)` provides best-effort completion for incomplete editor input. For full editor completion, see [Editor Integration](Editor-Integration).

## Host Trigger Metadata

Functions marked with `@HostTrigger` appear in `RuleScriptAnalysisResult.HostTriggers`:

```csharp
foreach (var trigger in symbols.HostTriggers)
{
    Console.WriteLine(trigger.HostTriggerMetadata?.Name);
    Console.WriteLine(trigger.Signature);
}
```

This lets a host discover trigger names and typed signatures before starting a runtime.
