# Built-in Function Reference

Function names are case-sensitive. Wrong argument counts, invalid conversions, invalid paths, and out-of-range indexes throw `RuntimeException`.

Built-ins participate in the same overload resolution model as user and host functions. New integrations should read built-in metadata through `RuleScriptAnalysisResult.Functions` and `RuleScriptFunctionSymbol` where `Kind == RuleScriptFunctionKind.Builtin`.

Built-ins added in v1.16.0 declare `any` parameters and validate their arguments when they run. A user function or Host Function with the same name takes precedence over them whenever it accepts the arguments, so adding them did not change which function existing scripts call. Earlier built-ins, such as `Max` and `Range`, declare typed parameters and outrank an untyped function with the same name.

## General and Type Helpers

| Function | Return | Description |
|---|---|---|
| `Print(value)` | `any` | Returns `value` and reports a host-observable `Print` runtime event. |
| `ToString(value)` | `string` | Converts a value to invariant text; null becomes an empty string. |
| `TypeOf(value)` | `string` | Returns `null`, `string`, `bool`, `number`, `array`, or `object`. |
| `IsNull(value)` | `bool` | Returns whether the value is null. |
| `Coalesce(value, fallback)` | `any` | Returns `value` unless it is null; otherwise returns `fallback`. |

## Conversion

| Function | Return | Description |
|---|---|---|
| `ParseInt(value)` | `number` | Parses a string or whole numeric value as an integer number. |
| `ParseDecimal(value)` | `number` | Parses a string or numeric value as a decimal number. |
| `ParseBool(value)` | `bool` | Parses a bool or string value as a boolean. |

## Strings

| Function | Return | Description |
|---|---|---|
| `Trim(value)` | `string` | Converts to text and trims whitespace. |
| `ToUpper(value)` | `string` | Converts to uppercase invariant text. |
| `ToLower(value)` | `string` | Converts to lowercase invariant text. |
| `StartsWith(value, prefix)` | `bool` | Tests with ordinal comparison. |
| `EndsWith(value, suffix)` | `bool` | Tests with ordinal comparison. |
| `Contains(value, searchValue)` | `bool` | Tests with ordinal comparison. |
| `Split(value, separator)` | `array` | Splits text into an array. |
| `Join(separator, values)` | `string` | Joins array values into text. |
| `Replace(value, oldValue, newValue)` | `string` | Replaces ordinal text matches. |
| `Substring(value, start, length)` | `string` | Extracts a zero-based range. |
| `Length(value)` | `number` | Returns array count or text length. |
| `IndexOf(value, searchValue)` | `number` | Zero-based index of the first ordinal match, or -1. |
| `LastIndexOf(value, searchValue)` | `number` | Zero-based index of the last ordinal match, or -1. |
| `PadLeft(value, totalWidth)` | `string` | Pads on the left with spaces to `totalWidth`. |
| `PadLeft(value, totalWidth, padding)` | `string` | Pads on the left with a single padding character. |
| `PadRight(value, totalWidth)` | `string` | Pads on the right with spaces to `totalWidth`. |
| `PadRight(value, totalWidth, padding)` | `string` | Pads on the right with a single padding character. |
| `FormatNumber(value, format)` | `string` | Formats with a .NET numeric format string, such as `"0.00"` or `"N0"`, using invariant culture. |

```rulescript
var code = PadLeft(lot.seq, 5, "0");             // "00042"
var weight = FormatNumber(lot.weight, "0.00");   // "12.50"
```

`totalWidth` must be a whole number from 0 to 1,000,000. Use [template strings](Language-Guide#values) for general text formatting.

## Regular Expressions

| Function | Return | Description |
|---|---|---|
| `RegexIsMatch(value, pattern)` | `bool` | Tests whether the text contains a match. |
| `RegexMatches(value, pattern)` | `array` | Returns the text of every match. |
| `RegexReplace(value, pattern, replacement)` | `string` | Replaces every match; the replacement can refer to groups as `$1`. |

```rulescript
var isLot = RegexIsMatch(lotId, "^LOT-\\d{4}-\\d+$");
var numbers = RegexMatches("a1b22c333", "\\d+");                         // ["1", "22", "333"]
var swapped = RegexReplace("2026-10-22", "(\\d+)-(\\d+)-(\\d+)", "$3/$2/$1");  // "22/10/2026"
```

Patterns use .NET regular expression syntax with invariant culture. Write `\` as `\\` inside a RuleScript string. Each call may run for at most 1 second; a slower pattern throws instead of hanging the script. Invalid patterns throw.

## Arrays

`ArrayAdd`, `ArrayInsert`, `ArrayRemove`, `ArrayRemoveAt`, `ArraySort`, `ArrayReverse`, and `ArrayClear` change the supplied array. `ArraySlice` and `ArrayDistinct` return a new array and leave the input unchanged.

| Function | Return | Description |
|---|---|---|
| `ArrayAdd(array, value)` | `array` | Appends a value and returns the same array. |
| `ArrayInsert(array, index, value)` | `array` | Inserts a value at a zero-based index. |
| `ArrayRemove(array, value)` | `bool` | Removes the first matching value and returns whether one was removed. |
| `ArrayRemoveAt(array, index)` | `any` | Removes and returns the indexed value. |
| `ArraySort(array)` | `array` | Sorts an all-string or all-number array ascending. |
| `ArrayReverse(array)` | `array` | Reverses the array and returns the same array. |
| `ArrayContains(array, value)` | `bool` | Tests whether the array contains a matching value. |
| `ArrayIndexOf(array, value)` | `number` | Returns the index of the first matching value, or -1. |
| `ArraySlice(array, start)` | `array` | Returns the items from `start` to the end. |
| `ArraySlice(array, start, end)` | `array` | Returns the items from `start` up to, but not including, `end`. |
| `ArrayDistinct(array)` | `array` | Returns the values without duplicates, keeping first occurrences. |
| `ArrayClear(array)` | `array` | Removes all items and returns the same array. |

```rulescript
var values = [3, 1, 2];
ArrayAdd(values, 4);
ArraySort(values);
var hasTwo = ArrayContains(values, 2);
var firstTwo = ArraySlice(values, 0, 2);   // [1, 2]
var unique = ArrayDistinct([1, 2, 1, 3]);  // [1, 2, 3]
```

Values match the same way in `ArrayRemove`, `ArrayContains`, `ArrayIndexOf`, and `ArrayDistinct`: numbers compare by value, so `1` and `1.0` are equal. `ArraySlice` throws when the range is outside the array.

## Ranges

| Function | Return | Description |
|---|---|---|
| `Range(start, end)` | `array` | Returns the integers from `start` up to, but not including, `end`. |
| `Range(start, end, step)` | `array` | Same, counting by `step`; a negative `step` counts down. |

Arguments must be integers, and `step` cannot be 0. A range returns at most 1,000,000 items; larger ranges throw. Loops over a range still follow `MaxLoopIterations`.

```rulescript
foreach i in Range(0, 5):         // 0, 1, 2, 3, 4
    total += i;
endforeach

var evens = Range(0, 10, 2);      // [0, 2, 4, 6, 8]
var countdown = Range(3, 0, -1);  // [3, 2, 1]
```

`Range` is typed, so an untyped user or host function named `Range` with two parameters is outranked by the built-in. Rename such functions or give their parameters types.

## Objects

| Function | Return | Description |
|---|---|---|
| `ObjectKeys(object)` | `array` | Returns property names in ordinal sort order. |
| `ObjectContainsKey(object, key)` | `bool` | Tests whether a string key exists. |
| `ObjectRemove(object, key)` | `bool` | Removes a key and returns whether it was present. Read-only objects throw. |
| `ObjectMerge(first, second)` | `object` | Returns a new object with the keys of both; keys in `second` win. Neither input changes. |

```rulescript
var robot = { status: "OK", distance: 519 };
var keys = ObjectKeys(robot);
var hasStatus = ObjectContainsKey(robot, "status");
ObjectRemove(robot, "distance");
var updated = ObjectMerge(robot, { status: "NG", line: 3 });   // { status: "NG", line: 3 }
```

## Mathematics

| Function | Return | Description |
|---|---|---|
| `Abs(value)` | `number` | Returns the absolute value. |
| `Min(left, right)` | `number` | Returns the smaller number. |
| `Max(left, right)` | `number` | Returns the larger number. |
| `Clamp(value, min, max)` | `number` | Restricts a number to an inclusive range. |
| `Round(value)` | `number` | Rounds to the nearest whole number. |
| `Floor(value)` | `number` | Rounds down. |
| `Ceiling(value)` | `number` | Rounds up. |
| `Pow(value, power)` | `number` | Returns `value` raised to `power`. |
| `Sqrt(value)` | `number` | Returns the square root; negative values throw. |
| `Sum(values)` | `number` | Sums an array of numbers; an empty array sums to 0. |
| `Average(values)` | `number` | Averages a non-empty array of numbers. |

`Sum` and `Average` throw when an element is not a number.

Number-returning math functions return `decimal`. `Pow` and `Sqrt` compute with `double` internally, so their results have about 15 significant digits, and results outside the number range throw. `Round` rounds halves to the nearest even number, so `Round(2.5)` is `2`.

## Dates

Dates are ISO 8601 strings. They print, serialize to JSON, and pass to and from the host without a separate value type.

| Form | Example | Meaning |
|---|---|---|
| No offset | `2026-10-22T10:30:00` | Host local time |
| `Z` | `2026-10-22T02:30:00Z` | UTC |
| Offset | `2026-10-22T10:30:00+08:00` | Explicit offset |

Date-only (`2026-10-22`) and minute-precision (`2026-10-22T10:30`) input is also accepted. Results keep the input's form, use millisecond precision, and include milliseconds only when they are not zero. Other text, such as `10/22/2026`, throws; read it with `ParseDate(value, format)`.

| Function | Return | Description |
|---|---|---|
| `Now()` | `string` | Host local date and time, without an offset. |
| `UtcNow()` | `string` | Current UTC date and time, ending in `Z`. |
| `Today()` | `string` | Host local date, such as `2026-10-22`. |
| `DateAdd(date, amount, unit)` | `string` | Adds `year`, `month`, `day`, `hour`, `minute`, `second`, or `millisecond`. `year` and `month` need whole amounts. |
| `DateDiff(start, end, unit)` | `number` | Returns `end - start` in `day`, `hour`, `minute`, `second`, or `millisecond`, including fractions. |
| `DatePart(date, part)` | `number` | Returns `year`, `month`, `day`, `hour`, `minute`, `second`, `millisecond`, `dayOfWeek` (0 is Sunday), or `dayOfYear`. |
| `FormatDate(date, format)` | `string` | Formats with a .NET date format string, using invariant culture. |
| `ParseDate(value)` | `string` | Validates an ISO 8601 date and returns it normalized. |
| `ParseDate(value, format)` | `string` | Parses text in a .NET date format and returns ISO 8601 text. |

```rulescript
var due = DateAdd(lot.arrivedAt, 2, "hour");
if DateDiff(Now(), due, "minute") < 30 then:
    Print(`Lot ${lot.id} is due at ${FormatDate(due, "HH:mm")}`);
endif

var shipped = ParseDate("2026/10/22 09:05", "yyyy/MM/dd HH:mm");   // "2026-10-22T09:05:00"
var weekday = DatePart(shipped, "dayOfWeek");                       // 4 (Thursday)
```

- Compare dates with `DateDiff`; `<` and `>` do not compare date strings.
- Two dates without an offset are compared by wall clock. When either date has `Z` or an offset, a date without one is read in the host's time zone.
- `DateAdd("2026-01-31", 1, "month")` returns `2026-02-28T00:00:00`: month and year arithmetic stops at the last day of the month.
- Date functions also accept `DateTime` and `DateTimeOffset` values passed in by the host.

## JSON

| Function | Return | Description |
|---|---|---|
| `JsonParse(json)` | `object` | Parses JSON text into RuleScript objects, arrays, and primitive values. |
| `JsonStringify(value)` | `string` | Serializes a supported value to JSON text. |
| `JsonGet(value, path)` | `any` | Reads a dot-separated path, including array indexes such as `items.0.name`. |
| `JsonSet(value, path, newValue)` | `any` | Sets an existing path and returns the updated root. |
| `JsonExists(value, path)` | `bool` | Tests whether a path exists. |

```rulescript
var payload = JsonParse("{ \"items\": [{ \"name\": \"A\" }] }");
var name = JsonGet(payload, "items.0.name");
JsonSet(payload, "items.0.name", "B");
var json = JsonStringify(payload);
```

`JsonSet` mutates dictionaries and lists in place.
