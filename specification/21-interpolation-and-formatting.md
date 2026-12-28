# 21. Interpolation and formatting

[All four string forms](02-lexical-rules.md#string-forms) support interpolation.

```text
let message = "${name} has ${count} entries.";
let positionText = "Position: ${x:F2}, ${y:F2}";
let padded = "Count: ${count,6:D4}";
let braces = "{${name}}";
```

## Expressions and evaluation

Write `${expression[,alignment][:format]}`. Evaluate each expression once
from left to right, format it and apply alignment before starting the next.
A failure stops evaluation. Null produces empty text before padding and
skips any formatter call. Check format applicability against the underlying
non-null type. Interpolation supplies no target type for `cast(value)`.

```text
let price = 12.5;
let sale = 9.0;
let active = true;
let label = "Price: ${active ? sale : price:F2}";              // "Price: 9.00"
let status = "Status: ${active ? "Sale at ${sale:F2}" : "Off"}";
```

Parse a complete expression first. A [conditional](20-operators.md#conditional-expression)
consumes its own colon, including in nested conditionals. Only a remaining
top-level comma or single colon starts alignment or formatting.
The [member reference](19a-member-references.md) token `::` remains
part of the expression, as in `"${User::age(user):D3}"`. In `label`, `F2`
applies to the selected price. Both branches must type-check and only the
selected branch executes. In `status`, the inner interpolation runs only
when `active` is true.

Expressions can span lines. Match nested delimiters and skip comments.
Parse string literals inside expressions recursively, each with its own
quotes, raw prefix, escapes and interpolation boundaries. Resume the
enclosing expression when the inner string ends. Named argument colons
and commas inside calls stay part of the call.

Alignment is a signed decimal literal with absolute value at most 1024.
Positive widths right-align, negative widths left-align and zero adds
nothing. Count UTF-16 code units, pad with spaces and never truncate.

## Built-in formats

Default text is string contents, one character code unit, lowercase
booleans, ungrouped decimal integers, round-tripping general floats
or the declared enum member name. A format after `:` must be nonempty.
Built-in formats use one case-sensitive letter with optional decimal
precision `n` from 0 through 99. Strings, characters and booleans accept
only default formatting.

| Format | Applies to | Meaning |
| --- | --- | --- |
| `G` | Numeric | General representation, no precision suffix |
| `D`, `Dn` | Integers and enums | Decimal, minimum digits excluding sign |
| `X`, `x` | Integers and enums | Uppercase or lowercase hexadecimal, optional minimum digits |
| `B`, `Bn` | Integers and enums | Binary, minimum digits |
| `F`, `Fn` | Numeric | Fixed fraction digits, default 2 |
| `E`, `e` | Numeric | Scientific, optional fraction digits, default 6 |
| `P`, `Pn` | Numeric | Percentage, fraction digits, default 2 |

```text
let flags = 5;
let count = 42;
let progress = 0.75;
let bits = "${flags:B8}";       // "00000101"
let scale = "${count:E2}";      // "4.20E+01"
let ratio = "${progress:P0}";   // "75%"
let padded = "${progress,8:P1}"; // "   75.0%"
```

`D`, `X`, `x` and `B` use the enum [ordinal](07-enums.md#built-in-properties).
Minimum widths add leading zeros without truncation. Binary and hex omit
base prefixes and use 32-bit or 64-bit two's complement for negative
`int` or `long` values respectively.

Scientific notation uses one digit before the decimal point, nonzero
except for zero, followed by `E` or `e` after the fractional part.
The exponent always has a sign and at least two digits. Zero has exponent
zero. Normalize again if rounding carries into the next power of ten.
Percentage formatting scales the represented value by 100 before rounding
and appends `%` without a space. Scaling introduces no intermediate
overflow or rounding.

Use ASCII digits, a period decimal point, a minus sign and no grouping.
Round fixed, scientific and percentage results to nearest with ties to
even. Omit the decimal point at zero fractional precision. Default negative
zero is `-0`. Floating specials render as `NaN`, `Infinity` and `-Infinity`
for all supported formats, without an exponent or percent sign.

Built-in values expose `toString()` and `toString(format: string)` through
library or intrinsic adapters. An empty format argument requests default
text. Invalid constant built-in formats are compile-time errors. Invalid
dynamic formats raise `FormatException`. Exact shortest-float notation
remains open.

## Custom formatting

```text
struct Point(let x: double, let y: double) {
    public fn toString(): string => "(${x}, ${y})";

    public fn toString(format: string): string {
        return "(${x.toString(format)}, ${y.toString(format)})";
    }
}

let point = Point(1.25, 3.5);
let plain = "${point}";       // "(1.25, 3.5)"
let fixed = "${point:F2}";    // "(1.25, 3.50)"
```

For a class or struct, look up an accessible, non-generic instance method
on the static receiver type. No special interface is required. Struct
methods must be read-only. Match the exact parameter and return types
below, ignoring the parameter name.

| Expression | Required method |
| --- | --- |
| `${item}` or `${item,12}` | `fn toString(): string` |
| `${item:hex}` | `fn toString(format: string): string` |

Each form requires only its own method. Missing or ambiguous matches are
compile-time errors. Use normal virtual dispatch and propagate exceptions.
Apply alignment to the returned string. No automatic conversion through
`object` or dynamic method lookup on `variant` occurs.

Pass the custom format verbatim, excluding the opening colon and closing
brace. It may contain text such as `hex` or `yyyy-MM-dd`. Braces, line
breaks, escapes and nested interpolation are excluded from format text.
The method interprets the text and may reject unsupported formats with
`FormatException`. Built-in format validation does not apply to custom text.

[Constant interpolation](17-constants.md#strings) follows the same rules
recursively using only built-in formatting. Custom formatter calls require
runtime evaluation. String assembly may allocate.

---

[Specification](00-language-design.md) · Previous [20. Operators](20-operators.md) · Next [22. Control flow](22-control-flow.md)
