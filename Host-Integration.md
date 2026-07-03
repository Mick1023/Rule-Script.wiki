# Host Integration

## Register a Host Function

```csharp
var engine = new RuleScriptEngine();

engine.RegisterFunction("GetDistance", _ => 519);
engine.RegisterFunction("Alarm", args =>
{
    Console.WriteLine(args[0]);
    return null;
});
```

Host Functions receive `IReadOnlyList<object?>` and return `object?`. Registering the same name replaces the previous delegate.

## Async Host Functions

```csharp
engine.RegisterFunctionAsync("ReadAsync", async (args, cancellationToken) =>
{
    return await service.ReadAsync(args[0]?.ToString(), cancellationToken);
});
```

Async Host Functions require `ExecuteAsync` or `ExecuteFileAsync`.

## Typed Host Functions

Use the typed overloads when the engine or editor must know parameter and return types before execution.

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

Typed Host Functions validate argument count and types before invocation and validate the returned value afterward. Equivalent typed overloads are available for `RegisterFunctionAsync`.

## Parallel-Safe Host Functions (v1.5.0)

Host Functions called from a `parallel` task must be explicitly marked thread-safe. Pass `threadSafe: true` only when concurrent calls are safe:

```csharp
engine.RegisterFunction(
    "LoadSensor",
    args => sensorService.Load(args[0]?.ToString()),
    threadSafe: true);

engine.RegisterFunctionAsync(
    "LoadSensorAsync",
    async (args, cancellationToken) =>
        await sensorService.LoadAsync(args[0]?.ToString(), cancellationToken),
    threadSafe: true);
```

The typed sync and async registration overloads also accept `threadSafe`. `RegisteredHostFunctions` and analysis results expose the value through `RuleScriptHostFunctionSymbol.IsThreadSafe`; untyped registrations also report `IsVariadic`.

## Attribute-Based Registration

`RegisterFunctions(object)` registers public instance methods decorated with `RuleScriptFunctionAttribute` and returns the number registered. `Name` optionally changes the script-visible name, `ThreadSafe` permits calls from parallel tasks, and since v1.6.0, `Documentation` exposes editor metadata.

```csharp
public sealed class SensorFunctions
{
    [RuleScriptFunction(
        Name = "LoadSensor",
        ThreadSafe = true,
        Documentation = "Loads a sensor reading by name.")]
    public decimal Load(string name) => 519m;
}

var count = engine.RegisterFunctions(new SensorFunctions());
```

Attributed parameters and return values are converted into typed Host Function metadata. Since v1.6.0, attributed methods may return `Task` or `Task<T>` and are registered through the asynchronous Host Function path. A final `CancellationToken` parameter is supplied by the engine and is not exposed as a script argument.

## Host Function Options and Documentation (v1.6.0)

Use `RuleScriptHostFunctionOptions` when registration needs typed metadata, thread-safety, and documentation without adding more positional overload arguments:

```csharp
engine.RegisterFunction(
    "FindPlayer",
    args => FindPlayer(args[0]),
    new RuleScriptHostFunctionOptions
    {
        Parameters = [new RuleScriptParameterSymbol("id", RuleScriptValueType.Number)],
        ReturnType = RuleScriptValueType.String,
        ThreadSafe = true,
        Documentation = "Finds a player by ID."
    });
```

The same options type is available for `RegisterFunctionAsync`. Registered documentation appears in `RuleScriptEngine.RegisteredHostFunctions` and `RuleScriptAnalysisResult.HostFunctions`.

## Runtime Events

```csharp
engine.RuntimeEventHandler = runtimeEvent =>
{
    if (runtimeEvent.Kind == RuleScriptRuntimeEventKind.Print)
    {
        Console.WriteLine(runtimeEvent.Value);
    }

    return RuleScriptExecutionDirective.Continue;
};
```

RuleScript reports current-line changes, `Print`, breakpoint hits, step pauses, and errors. `RuntimeEventHandlerAsync` is available for asynchronous hosts.

## Imports and Custom Resolvers

Implement `IImportResolver` to load scripts from virtual storage, databases, archives, or another host-defined source.

See [API Reference by Class](API-Reference-by-Class) for every Host Function and import-related member.
