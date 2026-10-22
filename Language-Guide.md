# Language Guide

This guide documents RuleScript language behavior for the current stable v2.0.0 line.

## Basic Syntax

- Identifiers and function names are case-sensitive.
- Simple statements end with `;`.
- Block headers end with `:`.
- `end` can close most blocks; dedicated endings such as `endif`, `endfunction`, `endtask`, and `endparallel` remain valid.
- `//` starts a single-line comment.
- `/* ... */` creates a multi-line comment.
- `///` creates documentation metadata for the next function.
- `#region` and `#endregion` create editor folding regions.

```rulescript
// A comment
var distance = 519;
result = distance + 1;
```

## Values

RuleScript supports:

| Value | Example |
|---|---|
| number | `10`, `2.5`, `-3` |
| string | `"RuleScript"`, `"Line 1\nLine 2"` |
| boolean | `true`, `false` |
| null | `null` |
| array | `[1, "two", true]` |
| object | `{ Status: "OK", Position: { X: 519 } }` |

Numbers are `decimal` values with 28 to 29 significant digits in the range of about ±7.9 × 10²⁸. Base-10 fractions are exact, so `0.1 + 0.2 == 0.3` is `true`. Literals outside the range are syntax errors. Converting a number to text removes trailing zeros: `1.50` becomes `1.5`, and `2.0` becomes `2`; use `FormatNumber(value, "0.00")` for a fixed number of decimals.

Strings use double quotes. Supported escapes are `\"`, `\\`, `\n`, `\r`, and `\t`.

Template strings use backticks and interpolate expressions with `${...}`:

```rulescript
var message = `Lot ${lot.id} arrived (${lot.qty * 2} units)`;
```

- Values are converted to text the same way as string `+`: `null` becomes empty text, numbers use invariant formatting, and booleans are `true` or `false`.
- `` \` `` writes a backtick and `\$` writes a dollar sign. The double-quoted escapes also work. A `$` not followed by `{` is literal text.
- Substitutions can contain any expression, including nested template strings.
- Like double-quoted strings, template strings must end on the line where they start.

Arrays are mutable list values. Indexes are zero-based and must be whole-number values within bounds.

Object properties can be read from dictionaries, read-only dictionaries, object literals, JSON values, and public C# object properties:

```rulescript
var robot = { status: "OK", position: { x: 519 } };
var status = robot.status;
var x = robot.position.x;
```

`value?.property` returns null when the receiver is null. Missing properties and null member access without `?.` are runtime errors.

## Variables and Assignment

```rulescript
var distance = 519;
var result;
const threshold = 500;

distance = distance + 1;
result = distance > threshold;
```

`const` creates a read-only binding. Assignments can target variables, array elements, object members, nested targets, mutable dictionaries, and writable host-object properties:

```rulescript
var robot = { position: { x: 0 }, samples: [1, 2] };
robot.position.x = 519;
robot.samples[0] = 42;
```

Compound assignment with `+=`, `-=`, `*=`, `/=`, and `%=` updates the same kinds of targets:

```rulescript
total += amount;
robot.position.x -= 10;
robot.samples[i] *= 2;
global.processed += 1;
text += "!";
```

`x += y` behaves like `x = x + y`, including string concatenation for `+=`. Subexpressions of the target, such as the index in `items[NextIndex()] += 1`, are evaluated once. The variable must already exist, and constants cannot be updated.

Destructuring declares multiple variables:

```rulescript
var [first, second] = [10, 20];
var { name, enabled } = { name: "RuleScript", enabled: true };
```

Top-level variables live in `RuntimeContext`. Inside a function, normal assignments write to local scope. Use `global.name` for explicit shared context access:

```rulescript
var count = 0;

function Increment() -> void:
    global.count = global.count + 1;
    return;
endfunction
```

## Operators

From highest to lowest precedence:

| Precedence | Operators |
|---:|---|
| 1 | `()` |
| 2 | `!`, unary `-` |
| 3 | `*`, `/`, `%` |
| 4 | `+`, `-` |
| 5 | `>`, `>=`, `<`, `<=` |
| 6 | `==`, `!=` |
| 7 | `and` |
| 8 | `or` |
| 9 | `??` |
| 10 | `? :` |

`+` performs numeric addition when both operands are numbers and string concatenation when either side is a string. Division keeps 28 significant digits, so `1 / 3` is `0.3333333333333333333333333333`. Division or `%` by zero, and results outside the number range, stop the script with an error. `and`, `or`, and `!` require boolean operands. `left ?? right` evaluates the right side only when the left side is null.

`condition ? whenTrue : whenFalse` selects a value without an `if` block:

```rulescript
var label = count == 1 ? "item" : "items";
var size = weight > 100 ? "large" : weight > 10 ? "medium" : "small";
```

The condition must be a bool, like an `if` condition. Only the selected branch is evaluated. The operator is right-associative, so `a ? b : c ? d : e` means `a ? b : (c ? d : e)`. Analysis infers the result type from both branches; `flag ? "a" : null` is a nullable string.

## Control Flow

```rulescript
if distance > 500 then:
    result = "NG";
elseif distance == 500 then:
    result = "EDGE";
else:
    result = "OK";
endif
```

```rulescript
switch status:
    case "ok":
        result = "Continue";
    case "warning", "error" when retryCount <= 3:
        result = "Inspect";
    case null:
        result = "Missing";
    default:
        result = "Unknown";
endswitch
```

`switch` selects the first matching case and does not fall through. `default` is optional but analysis reports a warning when omitted.

## Loops

```rulescript
var i = 0;

while i < 5:
    i = i + 1;
endwhile
```

```rulescript
foreach item in [1, 2, 3]:
    if item == 2 then:
        continue;
    endif

    if item > 10 then:
        break;
    endif
endforeach
```

`foreach` supports lists, arrays, `IEnumerable<object?>`, and strings. `break` and `continue` apply to the nearest loop.

For counting loops, use `foreach` with the [`Range`](Built-in-Functions#ranges) built-in. The end value is excluded:

```rulescript
foreach i in Range(1, 11):        // 1 through 10
    total += i;
endforeach

foreach i in Range(10, -1, -2):   // 10, 8, 6, 4, 2, 0
    Print(i);
endforeach
```

## Functions

Functions are declared at top level. RuleScript supports both classic untyped functions and strongly typed signatures.

```rulescript
function Add(left: number, right: number) -> number:
    return left + right;
endfunction

function Log(message: string) -> void:
    Print(message);
    return;
endfunction
```

Supported type names are `any`, `null`, `number`, `string`, `bool`, `boolean`, `array`, `object`, and `void`.

Rules:

- Parameters and `var` declarations are local.
- `return expression;` returns a value.
- `return;` returns null and is required for `void` functions that return explicitly.
- A non-void typed function must return a compatible value on every path.
- Overloads may share a name when parameter signatures differ.
- Return type does not participate in overload resolution.
- Recursion is intentionally blocked.

## Imports and Modules

```rulescript
import "common";
import "robot" as robot;

result = Shared();
status = robot.GetStatus();
```

Imports are top-level only. Extensionless paths use `RuleScriptEngine.ScriptFileExtension`, `.rules` by default. Imported files may contain imports and declarations, but not top-level executable statements.

Use `export function` and `export const` to define a module's public surface:

```rulescript
export const DefaultLimit = 500;

export function IsHigh(value: number) -> bool:
    return value > DefaultLimit;
endfunction
```

Once a module contains any explicit export, unmarked declarations are private.

## Parallel Tasks

A parallel expression returns task results in declaration order:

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

Host Functions called from ordinary `task` blocks must be registered as thread-safe. Task-local variables and function call stacks are isolated; `RuntimeContext` is shared and synchronized.

## Host Trigger Dispatch

Host Trigger is RuleScript's long-running runtime syntax.

```rulescript
@HostTrigger("LotArrived")
function OnLotArrived(lotId: string) -> void:
    Print("lot arrived: " + lotId);
    return;
endfunction

parallel:
    trigger task:
        dispatch;
    endtask
endparallel
```

`@HostTrigger("Name")` marks a user function as callable by the host through `RuleScriptRuntime.TriggerAsync`. A `trigger task` is only valid directly inside `parallel`. `dispatch;` waits for one queued host trigger request, invokes the matching trigger function, and then the trigger task continues waiting.

See [Host Trigger](Host-Trigger) for runtime lifecycle details.

## JSON

```rulescript
var payload = JsonParse("{ \"robot\": { \"status\": \"OK\" }, \"items\": [1, 2, 3] }");

var status = payload.robot.status;
var second = payload.items[1];

if JsonExists(payload, "robot.status") then:
    result = JsonGet(payload, "robot.status");
endif
```

JSON objects become dictionaries, arrays become lists, and numbers become decimal values with their full precision. JSON numbers outside the number range make `JsonParse` throw. `JsonSet` mutates existing dictionaries or lists in place.

## Current Limitations

RuleScript does not include package management, generics, lambdas, delegates, language-level `async` / `await`, locks, channels, task handles, or fire-and-forget execution.
