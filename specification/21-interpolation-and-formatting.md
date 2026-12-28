# 21. Interpolation and formatting

[All four string forms](02-lexical-rules.md#string-forms) support interpolation.

```text
let message = "${name} has ${count} entries.";
let positionText = "Position: ${x:F2}, ${y:F2}";
let padded = "Count: ${count,6:D4}";
let braces = "{${name}}";
```

Use `${expression[,alignment][:format]}`. Evaluate each expression once,
from left to right, formatting each result before evaluating the next.
A failure stops evaluation. Null inserts empty text. Supported non-null
values are primitives, strings and enums. Classes and structs have no
automatic custom formatting.

Expressions may span lines. Match nested delimiters and ignore braces inside
quoted literals and comments. Only a top-level comma or colon introduces
alignment or formatting. Named argument colons inside calls belong to the call.
The outer string's `r` prefix does not affect literals inside the expression.
Nested interpolated literals are unsupported. Interpolation supplies no
target type for `cast(value)`.

Alignment is a signed decimal literal; positive right-aligns, negative left-aligns,
zero adds nothing. Count UTF-16 code units, pad spaces, never truncate; absolute
width is limited to 1024. Format is one static letter plus optional decimal precision
0..99, with no nested holes/escapes/whitespace.

| Format | Applies to | Meaning |
| --- | --- | --- |
| G | Numeric | General representation, no precision suffix |
| D / Dn | Integers/enums | Decimal, minimum digits excluding sign |
| X / Xn / x / xn | Integers/enums | Upper/lower hex, minimum digits |
| F / Fn | Numeric | Fixed fraction digits; F means F2 |

Default text is string contents, one char unit, lowercase bool, ungrouped decimal
integers, round-tripping general floats, and the declared enum member name.
Decimal and hexadecimal enum formats use the [ordinal](07-enums.md#built-in-properties). Enum G and string/char/bool nonempty formats are excluded.
Nullable applicability is checked against its underlying type.

Formatting is invariant: ASCII digits, period decimal point, minus sign, no group
separators. Floating specials are NaN, Infinity, -Infinity; default negative zero
is -0. Fixed formatting uses ties-to-even on the represented value. Hex negatives
use int/long two's-complement widths, with padding but no truncation.

Runtime string assembly may
allocate; no custom interpolation handler or purity contract.

Supported non-null values expose toString() and toString(formatString) through
core-library/intrinsic adapters. Constant invalid formats
are diagnostics; dynamic invalid formats raise FormatException. String no-format
conversion preserves its value. Exact shortest-float notation is an open formatter
detail; the behavioral contract above remains fixed.

---

[Specification](00-language-design.md) · Previous [20. Operators](20-operators.md) · Next [22. Control flow](22-control-flow.md)
