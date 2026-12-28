# 05a. `variant`

Use `variant` when the type of a value can change at runtime. The variable
itself always has the static type `variant`. The lowercase spelling is the
only built-in name. `Variant` is an ordinary identifier.

```text
var value: variant = 42;
value = "Hello";
value = true;
value = null;
```

## Storing values

A `variant` holds either `null` or one value with its runtime type.
A `variant` stores the value or reference together with its type directly.
Assignments, arguments, return values and array elements accept supported
values implicitly.

```text
let values: variant[] = [42, "Hello", true, null];
let first = values[0];  // Inferred type is variant
```

- Numeric values, `bool`, `char` and enums keep their exact type. An `int`
  stays an `int` even when its value fits in a `byte`.
- References keep their identity and runtime type, including references
  passed through `object`. Copying a `variant` copies its value or reference.
- A nullable input contributes either `null` or its underlying value.
- User-defined structs and `void` cannot be stored.

The source expression determines the stored type. For example, `42` stores
an `int` and `42.0` a `double`. An overload accepting the source type directly
takes precedence over one requiring conversion to `variant`. Overload selection uses static
types, even when the argument is a `variant`.

## Inspecting and extracting values

| Expression | Result on a match | Result on a mismatch or null |
| --- | --- | --- |
| `value is T` | `true` | `false` |
| `value as T` | The value as `T?` | `null` |
| `cast<T>(value)` or `let x: T = cast(value);` | The value as `T` | Throws `InvalidCastException` |

Here `T` is a supported non-null payload type. A checked cast to `T?` also
accepts a stored `null`. An incompatible non-null value still throws.

```text
fn readCount(value: variant): int {
    return (value as int) ?? 0;
}

let value: variant = 42;
let exact = value is int;        // true
let count: int = cast(value);    // 42
let other = value as long;       // null
let widened: long = count;       // 42
```

Extraction never converts between numeric types or parses strings. Extract
the stored type first, then use ordinary [conversions](11-conversions-and-type-checks.md).
Enums must match by declared identity. Reference targets follow the usual
[reference conversions](11-conversions-and-type-checks.md#reference-conversions).

A `variant` is a value type. Extracting an `object` succeeds only when the
stored value is a non-null reference.

```text
let number: variant = 100;
let missing = number as object;   // null
let text: variant = "Hello";
let reference: object = cast(text);  // Same string reference
```

## Null and operations

Fields and array elements of type `variant` default to `null`. Locals follow
[definite assignment](04-variables-and-scope.md). Use `value == null` or
`value != null` to test for an empty value. Zero, `false` and `""` are present
values. Write `variant` instead of `variant?`. A generic `T?` becomes `variant`
when `T` is `variant`.

An `is` test reports compatibility and leaves the expression's static type
unchanged. Extract a typed value before accessing members, indexing, doing
arithmetic or comparing payloads. Phenix never looks up an operator or method
dynamically on a `variant`. A [type binding](11-conversions-and-type-checks.md#type-bindings)
combines the test and extraction.

```text
fn increment(value: variant): int {
    if value is int number {
        return number + 1;
    }
    return 0;
}
```

---

[Specification](00-language-design.md) · Previous [05. Types and values](05-types-and-values.md) · Next [05b. Type expressions](05b-type-expressions.md)
