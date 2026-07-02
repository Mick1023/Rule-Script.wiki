# Built-in Function Reference

Function names are case-sensitive. Wrong argument counts, invalid conversions, and invalid ranges throw `RuntimeException`.

## General

| Function | Description |
|---|---|
| `Print(value)` | Reports a host-observable Print event and returns `value`. |
| `ToString(value)` | Converts a value to text; null becomes an empty string. |
| `TypeOf(value)` | Returns `null`, `string`, `bool`, `number`, `array`, or `object`. |
| `IsNull(value)` | Returns whether the value is null. |
| `Coalesce(a, b)` | Returns `a` unless it is null; otherwise returns `b`. |

## Conversion

| Function | Description |
|---|---|
| `ParseInt(value)` | Converts a string or whole number to `int`. |
| `ParseDecimal(value)` | Converts a string or number to `decimal`. |
| `ParseBool(value)` | Converts a boolean or boolean string to `bool`. |

## Strings

| Function | Description |
|---|---|
| `Trim(value)` | Converts to text and trims whitespace. |
| `ToUpper(value)` | Converts to text and uppercases using invariant culture. |
| `ToLower(value)` | Converts to text and lowercases using invariant culture. |
| `StartsWith(text, value)` | Tests whether text starts with a value. |
| `EndsWith(text, value)` | Tests whether text ends with a value. |
| `Contains(text, value)` | Tests whether text contains a value. |
| `Split(text, separator)` | Splits text into an array. |
| `Join(separator, values)` | Joins array items into text. |
| `Replace(value, oldValue, newValue)` | Replaces exact text matches. |
| `Substring(value, start, length)` | Extracts a range; indexes must be whole numbers. |
| `Length(value)` | Returns array count or converted text length. |

## Arrays

Array helper functions mutate the supplied array when applicable.

| Function | Description |
|---|---|
| `ArrayAdd(array, value)` | Appends a value and returns the array. |
| `ArrayRemove(array, value)` | Removes the first matching value and reports success. |
| `ArrayContains(array, value)` | Tests whether the array contains a value. |
| `ArrayClear(array)` | Removes all items and returns the array. |
| `ArrayInsert(array, index, value)` | **Since v1.4.0.** Inserts a value and returns the same array. |
| `ArrayRemoveAt(array, index)` | **Since v1.4.0.** Removes and returns the indexed value. |
| `ArraySort(array)` | **Since v1.4.0.** Sorts a homogeneous number or string array in place and returns it. |

```rulescript
var values = [1, 2];
ArrayAdd(values, 3);
var hasTwo = ArrayContains(values, 2);
ArrayRemove(values, 1);
```

## Mathematics

| Function | Description |
|---|---|
| `Abs(number)` | Returns the absolute value. |
| `Min(a, b)` | Returns the smaller number. |
| `Max(a, b)` | Returns the larger number. |
| `Clamp(value, min, max)` | Restricts a number to a range. |
| `Round(value)` | Rounds a number. |
| `Floor(value)` | Rounds down. |
| `Ceiling(value)` | Rounds up. |

## JSON

| Function | Description |
|---|---|
| `JsonParse(value)` | Parses JSON text into RuleScript dictionaries, arrays, and values. |
| `JsonStringify(value)` | Serializes supported values to compact JSON. |
| `JsonGet(value, path)` | Reads a dot-separated path, including list indexes such as `items.0.name`. |
| `JsonSet(value, path, newValue)` | Updates an existing path and returns the original root value. |
| `JsonExists(value, path)` | Tests whether a path exists. |

```rulescript
var payload = JsonParse("{ \"items\": [{ \"name\": \"A\" }] }");
var name = JsonGet(payload, "items.0.name");
JsonSet(payload, "items.0.name", "B");
var json = JsonStringify(payload);
```

`JsonSet` mutates dictionaries and lists in place. Since v1.4.0, scripts may also create structured values with object literals.

## Objects

| Function | Description |
|---|---|
| `ObjectKeys(object)` | **Since v1.4.0.** Returns property names in ordinal sort order. |
| `ObjectContainsKey(object, key)` | **Since v1.4.0.** Tests whether a property exists. |
