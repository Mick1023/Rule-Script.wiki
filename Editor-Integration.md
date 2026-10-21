# Editor Integration

`RuleScriptLanguageService` provides the analysis behind a RuleScript editor: diagnostics, navigation, hover, completion, signature help, rename, outline, and folding. Use it directly when the editor runs in the same .NET process as RuleScript, such as a WPF, WinForms, or Blazor Hybrid app hosting Monaco. For external editors such as VS Code or Neovim, use the [Language Server](Language-Server), which is built on the same APIs.

## Analyze Once, Query Many Times

Every editor feature works on a `RuleScriptDocumentAnalysisResult`. Analyze the document once per change, then run each query against the result:

```csharp
using RuleScript.Core;
using RuleScript.Core.Runtime;

var engine = new RuleScriptEngine
{
    WorkingDirectory = @"C:\rules"
};
// Register the same Host Functions the app uses at runtime, so they are
// recognized, documented, and not reported as undefined.

var document = RuleScriptLanguageService.TryAnalyzeDocument(engine, source, @"eqp\crane.rules");

foreach (var diagnostic in document.Diagnostics)
{
    Console.WriteLine($"{diagnostic.Severity} {diagnostic.Code}: {diagnostic.Message}");
}
```

Use `TryAnalyzeDocument` for text being edited. It reports syntax errors in `Diagnostics` instead of throwing, and every query keeps working on the valid parts of the document. Pass the file path so relative imports resolve from the file's directory; omit it for unsaved buffers.

`AnalyzeDocument` is the strict variant and throws `SyntaxException` for syntax errors.

For several open documents, `RuleScriptAnalysisCache.GetOrTryAnalyze(documentId, source)` reuses the result until the text changes.

## Positions and Ranges

- Lines and columns are **1-based**. Columns count UTF-16 characters.
- `RuleScriptSourceRange` is **half-open**: `EndColumn` is the first character after the range.
- A null `File` on a range means the analyzed document; otherwise the range is in an imported file.

Monaco uses the same convention, so ranges map to `monaco.Range` without conversion. LSP positions are 0-based, so an LSP client subtracts 1 from lines and columns.

## Hover

```csharp
var hover = RuleScriptLanguageService.GetHover(document, line, column);
```

Returns `RuleScriptHoverInfo`, or null when nothing is under the cursor. `Signature` is a RuleScript-style declaration line:

```text
function AddOne(value: number) -> number
builtin function Substring(value: any, start: number, length: number) -> string
host function HostScore(playerId: string) -> number
(parameter) value: number
const LIMIT: number
```

`Documentation` holds `///` comments or Host Function documentation. `Range` covers the hovered occurrence, and `IsExternal` marks built-in and Host Functions.

## Completion

```csharp
var completions = RuleScriptLanguageService.GetCompletions(document, line, column);
```

Candidates depend on the cursor context:

| Context | Candidates |
|---|---|
| Code | Parameters and variables in scope; user, imported, Host, and built-in functions; import aliases; keywords; block snippets (`if`, `ifelse`, `foreach`, `while`, `function`, `switch`) |
| After `alias.` | Functions exported by the imported module |
| After `@` | `HostTrigger` |
| Strings, comments, new names (`var \|`), members of runtime values (`payload.`) | None |

Incomplete lines such as `var next = to` still produce candidates. Visible variables are all script-level variables plus the locals and parameters of the function containing the cursor.

Each `RuleScriptCompletionItem` has `Label`, `Kind`, `Detail` (for example `function Calc(rate: number) -> number`), `Documentation`, and `InsertText`. When `IsSnippet` is true, `InsertText` uses LSP snippet syntax such as `if ${1:condition} then:`; in Monaco, set `insertTextRules` to `InsertAsSnippet`. `ReplaceRange` covers the partially typed word that the selected candidate replaces; the editor filters candidates by that word.

Suggested triggers: `.` and `@`.

## Signature Help

```csharp
var help = RuleScriptLanguageService.GetSignatureHelp(document, line, column);
var signature = help?.Signatures[help.ActiveSignature];
// signature.Label: "Substring(value: any, start: number, length: number) -> string"
// help.ActiveParameter: zero-based index of the argument under the cursor
```

Returns null outside a call to a known function. Each `RuleScriptParameterInfo` gives `Start` and exclusive `End` offsets inside the signature label, which Monaco and LSP accept directly as parameter label ranges. The active parameter is tracked across nested calls, array and object literal arguments, and `alias.Function(...)` calls.

Suggested triggers: `(` and `,`.

## Rename

```csharp
var prepare = RuleScriptLanguageService.PrepareRename(document, line, column);
if (!prepare.CanRename)
{
    Console.WriteLine(prepare.RejectReason);
    return;
}

var result = RuleScriptLanguageService.Rename(document, line, column, "total");
if (result.Success)
{
    foreach (var range in result.Edits)
    {
        // Replace each range with result.NewName.
    }
}
else
{
    Console.WriteLine(result.ErrorMessage);
}
```

Variables, parameters, `foreach` loop variables, and functions declared in the document can be renamed. A rename is rejected with a message when:

- the symbol is a built-in or Host Function
- the symbol is exported, or declared in an imported file, because other files may use it
- the new name is not a valid identifier, is a keyword, or is `global`
- a variable, parameter, function, or import alias with the new name already exists
- after the edits, the new name would not resolve to exactly the same occurrences

Renaming a symbol to its current name succeeds with no edits.

## Definition and References

```csharp
var definition = RuleScriptLanguageService.GetDefinition(document, line, column);
var references = RuleScriptLanguageService.FindReferences(document, line, column);
```

Both resolve variables, parameters, `foreach` loop variables, symbols inside `parallel` tasks, user and imported functions, Host Functions, and built-ins. Imported files with syntax errors do not make navigation throw.

## Outline

```csharp
var symbols = RuleScriptLanguageService.GetDocumentSymbols(document);
```

Returns a hierarchical outline of imports, functions, variables, and constants. Functions list their local declarations as `Children`, and `Detail` shows the signature, for example `@HostTrigger("LotArrived") (lotId: string) -> void`. Declarations that fail to parse are omitted, so the outline stays usable while the document is being edited.

## Folding

```csharp
var ranges = RuleScriptLanguageService.GetFoldingRanges(document);
```

Returns ranges for `#region` blocks, multi-line statements and blocks, multi-line comments, and consecutive `///` lines. `StartLine` and `EndLine` are 1-based and inclusive. For blocks, `EndLine` is the line of the closing keyword such as `endif`; use `EndLine - 1` to keep the closing keyword visible when the block is folded.

## Formatting

```csharp
using RuleScript.Core.Formatting;

if (document.Success)
{
    var formatted = RuleScriptFormatter.Format(source);
}
```

`RuleScriptFormatter` requires valid source. Skip formatting while the document has syntax errors so code that is still being typed is not rewritten.

## Related Documentation

- [Language Server](Language-Server)
- [Debugging and Analysis](Debugging-and-Analysis)
- [Typed Functions and Analysis](Typed-Functions-and-Analysis)
- [API Reference by Class](API-Reference-by-Class)
