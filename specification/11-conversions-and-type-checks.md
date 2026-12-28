# 11. Conversions and type checks

| Expression | Purpose | Result |
| --- | --- | --- |
| `cast<T>(value)` | Convert or extract using an explicit target | `T` |
| `cast(value)` | Use the target supplied by context | The expected type |
| `value is T` | Test compatibility | `bool` |
| `value is T name` | Test and bind a matching value in a condition | `bool` and a local of type `T` on success |
| `value as T` | Try to extract a compatible value | `T?`, with `null` on failure |

## Explicit casts

Both cast forms evaluate their operand once and use the same conversion
rules. An explicit target makes the result independently typed, so it can
participate in expressions and [generic inference](10-generics.md#type-inference).

```text
let a: int = cast(3.9);           // 3
let b = cast<int>(3.9);           // 3
let average = cast<double>(5) / 2;  // 2.5
let whole = cast<double>(5 / 2);    // 2.0
```

A typed declaration, assignment, parameter, return or array element can
supply the target for `cast(value)`. The target must be unambiguous.
Arithmetic and interpolation supply no target. For example,
`let x = cast(3.9);` is a compile-time error.

Type the operand independently of the destination. Neither form changes
the type of an operand literal or the arithmetic already performed inside
the cast. Both forms are built-in operations.

## Numeric conversions

A value can always be used as its own type. The following additional
numeric conversions are implicit.

| From | To |
| --- | --- |
| byte | int, long, float, double |
| int | long, float, double |
| long | float, double |
| float | double |
| double | None |

These conversions apply to assignments, arguments, returns and element
stores. Integer conversion to a floating-point type can lose precision.
Round to the nearest representable value, breaking ties toward the even
significand. [Literal typing](02-lexical-rules.md) is a separate rule.

Other numeric conversions require a cast. Converting a floating-point
value to an integer truncates toward zero before checking the range.
Converting `double` to `float` follows floating-point rounding and may
underflow to zero or overflow to infinity.

### Nullable numeric widening

For each implicit conversion from `S` to `T` above, also allow `S` to
`T?` and `S?` to `T?`. A present value undergoes the underlying conversion.
A missing value stays null.

```text
let count: int = 42;
let total: long? = count;       // 42
let amount: double? = total;    // 42.0
let missing: int? = null;
let absent: long? = missing;    // null
let fallback: long = missing ?? 0;
```

Widening never removes nullability. Before converting a nullable number
to a non-nullable one, establish that it is present or supply a fallback.
An explicit numeric cast to a nullable target preserves null and checks
each present value. For example, `cast<byte?>(count)` still checks the
byte range. These rules do not introduce nullable arithmetic.

### Characters and enums

`char` and `int` convert explicitly in either direction. Every UTF-16 code
unit, including a surrogate, fits in `int`. The reverse conversion accepts
0 through 65535 inclusive.

[Enum conversions](07-enums.md#conversions) use the declared ordinal.
`cast<int>(status)` returns its ordinal and `cast<HttpStatus>(index)`
requires an existing member. Other numeric conversions involving `char`
or an enum require an intermediate `int`. Direct cross-enum casts are invalid.

Numbers and `bool` cannot be cast to each other. Casts do not parse text,
reinterpret bits or convert pointers. Parsing belongs to the library.

## Reference conversions

A derived instance converts implicitly to a base class or implemented
interface. An interface reference converts implicitly to a parent interface.
Every non-null reference converts to [`object`](05-types-and-values.md#the-object-type).
Nullable references widen to nullable targets. All preserve identity.

Primitives, enums, structs and `variant` have no implicit conversion to
`object` or `object?`. An `object` can only be tested or cast to reference
types. Strings require a string reference. Arrays require the same element
type and functions require the same signature. Generic types are invariant.

Reject conversions between unrelated classes at compile time. Class-to-interface,
interface-to-class and interface-to-interface checks use runtime assignability.
A nullable reference must be known to be non-null before a cast to a
non-nullable reference type. A cast to a nullable reference type accepts
null and still checks every non-null reference.

## Type tests and safe extraction

Use `is` and `as` with a reference or a [`variant`](05a-variant.md).
The target must be a non-nullable type. A null or incompatible input
produces `false` for `is` and `null` for `as`. Neither operation performs
numeric conversion.

```text
fn playerName(entity: object?): string {
    let player = entity as Player;
    return player?.name ?? "Unknown";
}
```

A successful test can narrow a reference local or parameter under the
[flow rules](05-types-and-values.md#null-flow-and-operators). A repeated
field, property or element read may return a different value.

### Type bindings

In an `if`, `else if` or `while` condition, append a name to an `is` test
to capture the matching value. Evaluate the operand once. Each successful
test creates a fresh read-only local of the tested type.

```text
fn score(value: variant): int {
    if value is int points && points > 0 {
        return points;
    }
    return 0;
}
```

The name is available in subsequent `&&` operands and in the body reached
on success. It is unavailable in the `else` branch and after the statement.
Use a binding as the whole condition or as a term of an `&&` chain.
Bindings under `!` or `||` are rejected. Ordinary [scope and shadowing
rules](04-variables-and-scope.md#scope) apply.

[Switch type bindings](22-control-flow.md#constants-and-type-bindings)
use the same compatibility test and bind the value in the matching case.

## Variant conversions

A supported value converts implicitly to `variant` with its original type.
A successful binding extracts a typed copy of the stored value or reference.
The original expression still has type `variant`.

```text
let value: variant = 42;
let exact = value is int;                 // true
let other = value as long;                // null
let widened: long = cast<int>(value);     // 42
```

Extracting a value type requires an exact match. Reference extraction
uses runtime assignability. A checked extraction to `T?` accepts a stored
null. Extraction to `T` checks for a non-null payload at runtime. For
example, `cast<long>(value)` above fails because the payload is an `int`.

## Checked conversion failures

Reject unsupported conversions and missing or ambiguous targets at compile
time. A failed checked conversion of a [constant expression](17-constants.md)
is also a compile-time error. For a legal conversion whose result depends
on a runtime value, both cast forms use the following rules.

| Failure | Exception |
| --- | --- |
| Integer result outside the destination range, including `int` to `char` | `OverflowException` |
| NaN or infinity converted to an integer | `OverflowException` |
| Integer outside the declared enum ordinals | `InvalidCastException` |
| Incompatible non-null reference, even with a nullable target | `InvalidCastException` |
| Incompatible `variant` payload or a stored null extracted to a non-nullable type | `InvalidCastException` |

```text
let invalid = cast<byte>(256);  // Compile-time error

fn toByte(value: int): byte {
    return cast(value);         // Throws OverflowException for 256
}
```

---

[Specification](00-language-design.md) · Previous [10. Generics](10-generics.md) · Next [12. Classes](12-classes.md)
