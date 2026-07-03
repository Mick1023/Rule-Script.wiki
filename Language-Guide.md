# Language Guide

This guide documents the complete language in the current stable release, v1.6.0.

## Basic Syntax Rules

- Identifiers and function names are case-sensitive.
- Simple statements end with `;`.
- Block headers end with `:`.
- Whitespace is not significant outside strings.
- `//` starts a single-line comment.
- `/* ... */` creates a multi-line comment.
- `///` creates documentation metadata for the following function.
- `#region` and `#endregion` create editor folding regions.

```rulescript
// A comment
var distance = 519;
result = distance + 1;
```

Since v1.6.0, comments and editor directives have no runtime effect:

```rulescript
#region Player
/// Gets a player name.
/// @param id Player ID
/// @return Player name
function GetPlayerName(id):
    /* Host applications can read this documentation
       through analysis metadata. */
    return "Player";
endfunction
#endregion
```

## Values

### Numbers

Number literals support whole and decimal values and are evaluated as numeric runtime values.

```rulescript
var count = 10;
var ratio = 2.5;
var negative = -3;
```

### Strings

Strings use double quotes. Supported escapes are `\"`, `\\`, `\n`, `\r`, and `\t`.

```rulescript
var name = "RuleScript";
var message = "Line 1\nLine 2";
var quoted = "Say \"hello\"";
```

### Booleans

Boolean literals are `true` and `false`.

```rulescript
var enabled = true;
var stopped = false;
```

### Null

RuleScript v1.3.0 provides the `null` literal:

```rulescript
var value = null;
```

Null values can also come from:

- a declaration without an initializer: `var value;`
- `return;` or a function that reaches its end
- a Host Function
- parsed JSON
- `JsonGet` or other runtime data

### Arrays

Array literals are mutable `List<object?>` values and can contain mixed value types.

```rulescript
var values = [1, 2, 3];
var mixed = [1, "two", true];
var first = values[0];
```

Indexes are zero-based and must be whole-number values within bounds. Index access requires an `IList` value.

### Objects and Properties

Since v1.4.0, object literals use `{ property: value }`. Objects can also enter a script through JSON, the host context, or Host Functions.

```rulescript
var robot = { Status: "OK", Position: { X: 519 } };
var status = robot.Status;
var x = robot.Position.X;
```

Property access supports:

- `Dictionary<string, object?>`
- `IReadOnlyDictionary<string, object?>`
- public C# object properties

Accessing a missing property or accessing a property on null throws `RuntimeException`.

## Variables and Assignment

Declare a variable with `var`:

```rulescript
var distance = 519;
var result;
```

Assign with `=`:

```rulescript
distance = distance + 1;
result = "OK";
```

Since v1.4.0, `const` creates a readonly binding, and assignments may target array elements, object members, nested targets, mutable dictionaries, and writable host-object properties:

```rulescript
const threshold = 500;
var robot = { position: { x: 0 }, samples: [1, 2] };
robot.position.x = 519;
robot.samples[0] = 42;
```

Array and object destructuring declare multiple variables from one value:

```rulescript
var [first, second] = [10, 20];
var { name, enabled } = { name: "RuleScript", enabled: true };
```

At top level, variables are stored in the shared `RuntimeContext`. Inside a User Function, unqualified assignments always write to that function's local scope.

## Operators and Precedence

From highest to lowest precedence:

| Precedence | Operators | Meaning |
|---|---|---|
| 1 | `()` | grouping |
| 2 | `!`, unary `-` | boolean negation, numeric negation |
| 3 | `*`, `/`, `%` | multiplication, division, remainder |
| 4 | `+`, `-` | addition/concatenation, subtraction |
| 5 | `>`, `>=`, `<`, `<=` | comparison |
| 6 | `==`, `!=` | equality |
| 7 | `and` | boolean AND |
| 8 | `or` | boolean OR |
| 9 | `??` | null coalescing (since v1.4.0) |

```rulescript
var total = 2 + 3 * 4;       // 14
var grouped = (2 + 3) * 4;   // 20
var alarm = enabled and distance > 500;
```

`and`, `or`, and `!` require boolean operands. `+` performs numeric addition when both operands are numbers and string concatenation when a string is involved.

`value?.property` returns null when its receiver is null. `left ?? right` evaluates the right operand only when the left operand is null.

## Conditional Statements

```rulescript
if distance > 500 then:
    result = "NG";
else:
    result = "OK";
endif
```

The condition must evaluate to a boolean. Since v1.4.0, any number of `elseif` branches may appear before the optional `else`. `end` can replace `endif`:

```rulescript
if enabled then:
    result = "enabled";
end
```

## Switch Statements

In v1.3.0, `switch` selects the first eligible case and exits automatically without fallthrough.

```rulescript
switch status:
    case "ok":
        result = "Continue";
    case "warning", "error" when retryCount <= 3:
        result = "Inspect";
    case "warning" when retryCount > 3:
        result = "Escalate";
    case null:
        result = "Missing";
    default:
        result = "Unknown";
endswitch
```

- The switch expression is evaluated once.
- Labels are compared in source order using `==` equality behavior.
- Comma-separated labels and consecutive empty labels share a body.
- A `when` guard runs only after its label matches and must return a boolean.
- `default` is optional, unique, and last. Omitting it produces an analysis warning.
- `end` can replace `endswitch`.
- `break` is unnecessary and retains its loop-control meaning.

## While Loops

```rulescript
var i = 0;

while i < 5:
    i = i + 1;
endwhile
```

The condition must be boolean. `end` can replace `endwhile`.

`RuleScriptEngine.MaxLoopIterations` defaults to `100000` and protects both `while` and `foreach` from accidental infinite loops. A host may disable the limit with `LoopIterationLimitEnabled = false`, but should retain cancellation or `Stop()` support.

## Foreach Loops

```rulescript
var values = [1, 2, 3];
var sum = 0;

foreach item in values:
    sum = sum + item;
endforeach
```

`foreach` supports `List<object?>`, `object?[]`, `IEnumerable<object?>`, and strings. Strings iterate as one-character strings. `end` can replace `endforeach`.

## Break and Continue

```rulescript
foreach item in values:
    if item == 2 then:
        continue;
    endif

    if item > 10 then:
        break;
    endif
endforeach
```

- `break;` exits the nearest active `while` or `foreach`.
- `continue;` skips to the next iteration of the nearest active loop.
- Using either statement outside a loop throws `RuntimeException`.

## User-Defined Functions

Functions must be declared at the top level.

```rulescript
function Add(left, right):
    var total = left + right;
    return total;
endfunction

result = Add(10, 20);
```

Rules:

- Parameters and `var` declarations are local to the function.
- `return expression;` returns a value.
- `return;` returns null.
- Reaching `endfunction` without returning also returns null.
- `return` outside a function throws at runtime.
- Recursion is intentionally blocked.
- `end` can replace `endfunction`.

Function lookup order is User Function, Host Function, then built-in function. A User Function can therefore override a Host Function or built-in name.

## Parallel Execution (v1.5.0)

> `parallel`, `task`, `endtask`, and `endparallel` were added in **v1.5.0** and are not available in earlier RuleScript versions.

A parallel expression runs every declared task concurrently, waits for all of them, and returns results in declaration order. A task without `return` contributes `null`.

```rulescript
var values = parallel:
    task:
        return LoadA();
    endtask
    task:
        return LoadB();
    endtask
endparallel;
```

A statement-form block runs concurrent work without collecting a result:

```rulescript
parallel:
    task:
        SaveA();
    endtask
    task:
        SaveB();
    endtask
endparallel
```

Rules:

- A `parallel` block must contain at least one `task`; only task blocks are allowed directly inside it.
- `end` may replace `endtask` and `endparallel`.
- Task-local variables and User Function call stacks are isolated. The host `RuntimeContext` is shared and synchronized.
- Concurrent reads and writes are safe, but compound read-modify-write operations are not atomic.
- Host Functions are denied inside tasks unless registered with `threadSafe: true` or `[RuleScriptFunction(ThreadSafe = true)]`.
- `Stop()`, cancellation tokens, execution timeout, loop limits, call-depth limits, and statement limits apply cooperatively.
- A task failure cancels sibling tasks and reports the task's declaration index.
- v1.5.0 does not add `async`, `await`, locks, channels, task handles, or fire-and-forget execution to the language.

### Explicit Global Access

Use `global.name` when a function must read or modify the shared `RuntimeContext`:

```rulescript
var count = 0;

function Increment():
    global.count = global.count + 1;
endfunction

Increment();
result = global.count;
```

A global read requires the value to exist. A global assignment can create or replace the value.

## Function Calls

Functions can be used as expression statements or nested inside expressions:

```rulescript
Print("starting");
var distance = ParseInt(Substring(raw, 6, 3));
result = ToString(distance);
```

Argument counts and supported values are validated by the called function. See the [Built-in Function Reference](Built-in-Functions).

## Imports and Modules

### Global Import

```rulescript
import "common";

result = Shared();
```

A global import merges exported functions into the current file's function table.

### Alias Import

```rulescript
import "robot" as robot;

result = robot.GetSensor();
```

Alias imports do not expose their functions globally. Import names and aliases are case-sensitive.

### Import Rules

- Imports are allowed only at top level.
- Imported files may contain imports and function declarations, but no top-level executable statements.
- Relative paths are resolved from the importing file.
- Extensionless paths use `RuleScriptEngine.ScriptFileExtension` (`.rules` by default).
- Nested imports are supported.
- Circular imports throw `RuntimeException` with the import chain.
- Later global imports replace earlier functions with the same name.
- Functions in the current file replace globally imported functions with the same name.

Since v1.4.0, `export function` and `export const` define a module's public surface. Once a module contains any explicit export, unmarked declarations are private. Modules with no explicit exports preserve the earlier implicit function behavior.

## JSON

Use JSON built-ins to parse and serialize JSON text or to work with dynamic paths:

```rulescript
var payload = JsonParse("{ \"robot\": { \"status\": \"OK\" }, \"items\": [1, 2, 3] }");

var status = payload.robot.status;
var second = payload.items[1];

if JsonExists(payload, "robot.status") then:
    result = JsonGet(payload, "robot.status");
endif
```

JSON objects become dictionaries, arrays become lists, and numbers become decimal values. `JsonSet` mutates existing dictionaries or lists in place.

## Complete Example

```rulescript
import "alarm" as alarm;

function Average(values):
    var total = 0;
    var count = 0;

    foreach value in values:
        total = total + value;
        count = count + 1;
    endforeach

    if count == 0 then:
        return 0;
    endif

    return total / count;
endfunction

var payload = JsonParse("{ \"readings\": [490, 519, 530] }");
var average = Average(payload.readings);

if average > 500 then:
    alarm.Notify("Distance too high: " + ToString(average));
    result = "NG";
else:
    result = "OK";
endif
```

## Diagnostics and Common Errors

Syntax and runtime failures include line and column information when available. Common failures include:

- missing semicolons or block terminators
- using non-boolean conditions
- undefined local or global variables
- invalid array indexes
- missing properties
- wrong function argument counts
- imports with missing files, duplicate aliases, or executable top-level code
- exceeding the loop iteration limit
- duplicate or incompatible switch case labels and non-boolean guards

## Current Limitations

- package management
- generic collections
- language-level `async` / `await`, locks, channels, and task handles

Typed function parameters and cursor-aware typed symbols are available and documented under [Typed Functions and Analysis](Typed-Functions-and-Analysis). Conditional breakpoints are available through `RuleScriptEngine.AddBreakpoint` and documented under [Debugging and Analysis](Debugging-and-Analysis#breakpoints).
