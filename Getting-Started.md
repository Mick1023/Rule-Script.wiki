# Getting Started

## Install RuleScript

```bash
dotnet add package RuleScript.Core --version 1.6.0
```

## Execute a Script

```csharp
using RuleScript.Core.Runtime;

var engine = new RuleScriptEngine();
var context = new RuntimeContext();

context.Set("Name", "Mick");
context.Set("Age", 30);

engine.Execute("""
    var message = "Hello " + Name;
    result = message + ", age " + ToString(Age);
    """, context);

Console.WriteLine(context.Get<string>("result"));
```

`RuntimeContext` is the boundary between RuleScript and the host application. Use `Set`, `Get`, `TryGet`, `Contains`, and `GetOrDefault` to exchange values.

## Execute a Project File

```csharp
var engine = new RuleScriptEngine
{
    WorkingDirectory = @"C:\rules"
};

var context = engine.ExecuteFile("main");
```

Extensionless paths use `.rules` by default. Set `ScriptFileExtension` when a project uses another extension.

## Asynchronous Execution

```csharp
engine.RegisterFunctionAsync("Delay", async (args, cancellationToken) =>
{
    await Task.Delay(Convert.ToInt32(args[0]), cancellationToken);
    return null;
});

var context = await engine.ExecuteAsync("""
    Delay(100);
    result = "done";
    """);
```

Use `Stop()` or a cancellation token to stop active asynchronous work.

Continue with the [Language Guide](Language-Guide) for complete syntax, including v1.6.0 comments, regions, documentation comments, and v1.5.0 `parallel` and `task` blocks, or the [API Reference by Class](API-Reference-by-Class) for host APIs.
