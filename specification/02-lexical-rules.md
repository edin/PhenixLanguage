# 02. Lexical rules

- Source is UTF-8, optionally with a leading BOM. Malformed source encoding is an error.
- Identifiers match `[A-Za-z_][A-Za-z0-9_]*` and are case-sensitive.
- Whitespace and newlines separate tokens but do not terminate statements.
- Simple declarations/statements end with semicolons. Control-flow bodies require braces.
- Keywords are reserved. Phenix has no escaped identifiers. Choose another
  name, such as `className` instead of `class`.
- There are no contextual keywords or preprocessing directives.
- `field` and `value` are identifiers. [Property accessors](14-properties.md#backing-storage)
  give them local meanings.
- In [range loops](22-control-flow.md#integer-ranges), `..` and `..=` are
  distinct tokens. Scan `0..10` as `0`, `..`, `10`. A decimal point
  requires a following digit.
- Read `::` as one [member reference](19a-member-references.md) token,
  including inside interpolation. A single `:` retains its usual meanings.
- Read `...` as one token for [variadic parameters and spread arguments](18-functions-and-calls.md#variadic-parameters-and-spread-arguments).
- `??=` is one token. Conditional invocation uses `?.` followed by `(`.
  In an expression, an adjacent `?[` after a receiver starts conditional
  indexing. Write `flag ? [1] : [2]` with a space before the array literal.
  In a type, `T?[]` remains an array of nullable elements.
- Choose the longest matching operator token. A type parser can consume a shift
  token as closing generic brackets in a type-argument context, including
  [explicit generic calls](10-generics.md#calls-and-construction).

## Comments

```text
// A line comment ends at the next line break or the end of the file.

/* A block comment
   may span several lines. */

/// Returns the square of a number.
fn square(value: int): int {
    return value * value;
}
```

Comments separate tokens like whitespace. In `a/* note */b`, `a` and `b`
stay separate. Inside character and string text, comment markers are literal.

- `//` starts a line comment. Line breaks are LF, CR, CRLF, NEL, Unicode
  line separator and Unicode paragraph separator. CRLF counts as one break.
- `/*` starts a block comment. The first `*/` ends it. Block comments do
  not nest. Reaching the end of the file before `*/` is an error.
- `///` at the start of a line after optional indentation introduces
  documentation. Consecutive documentation lines describe the declaration
  on the immediately following line. A blank line breaks the association.
  Unattached documentation is an ordinary comment. Documentation has no
  effect on program execution.

## Keywords and reserved symbols

The following words are reserved.

```text
module import as public internal private protected
class struct enum interface extends implements abstract virtual override static
fn operator mutating constructor property get set self base let var const
if else while for in switch case default break continue return
try catch throw finally using defer new cast is where notnull
true false null
```

`where` is reserved for possible future constraint clauses.
`true`, `false` and `null` are literal keywords. The context determines
whether `as` introduces an import alias or a safe reference conversion.

Built-in type names, including `string` and `void`, are identifiers.
Name resolution protects them and core prelude names from redeclaration and
shadowing.

`@` is reserved for attributes. It cannot escape an identifier. Attribute
syntax and behavior remain open.

## Numeric literals

### Integers

| Base | Prefix | Digits | Example |
| --- | --- | --- | --- |
| Decimal | None | `0` through `9` | `255` |
| Hexadecimal | `0x` or `0X` | `0` through `9`, `a` through `f`, `A` through `F` | `0xFF` |
| Binary | `0b` or `0B` | `0` and `1` | `0b1111_1111` |

All three examples represent 255. Leading zeros alone leave the base decimal.
A prefix requires at least one digit. Reject missing or invalid digits,
such as `0x`, `0xG` and `0b102`. Hexadecimal and binary literals represent
integer magnitudes. They have no implicit signed bit width.

### Floating-point numbers

Decimal literals may include a fraction, an exponent or both. A decimal
point requires digits on both sides. An exponent starts with `e` or `E`,
followed by an optional sign and at least one decimal digit.

```text
1.5
1e3
1.0e-3
```

`.5`, `1.` and `1e+` are invalid. A leading `+` or `-` is a unary operator.
A sign following the exponent marker belongs to the literal.

### Digit separators

A single underscore may separate adjacent digits of the same part of a
number. Separators do not affect the value. Each pair of surrounding digits
must be valid for that base.

```text
let population = 1_000_000;
let mask = 0xFF_00;
let flags = 0b1010_1100;
let fraction = 0.000_001;
let scale = 1.5e1_0;
```

Reject `1_`, `1__0`, `0x_FF`, `1_.5`, `1._5` and `1e_3` in numeric
literals. `_42` is an identifier.

### Literal types

Integers default to `int` and floating-point literals to `double`.
An integer outside the `int` range needs an explicit type context.
The same range rules apply in every base.

```text
let alpha: byte = 0xFF;
let minimum: int = -0x8000_0000;
let mask: long = 0xFFFF_FFFF;
let rate: float = 1.5;
```

A numeric annotation can directly type a representable literal, including
its unary sign. This permits the minimum signed integer. Fractional and
exponent literals cannot directly initialize integers. Floating-point
literals may round but must remain finite. These literal rules do not
extend to named constants or completed arithmetic expressions.
Numeric type suffixes remain deferred.

## Character and string literals

Characters use single quotes; strings use double quotes. A char literal must
decode to exactly one UTF-16 code unit. A string may contain any number of units.

```text
let initial = 'A';
let newline = '\n';
let omega = '\u03A9';
let greeting = "Hello, 世界";
let smile = "\U0001F600"; // Two UTF-16 code units
```

Character literals and strings without the `r` prefix recognize these escapes.

| Escape | Value |
| --- | --- |
| `\\` | Backslash |
| `\'` | Single quote |
| `\"` | Double quote |
| `\0` | U+0000 / embedded NUL |
| `\a`, `\b`, `\f` | Alert, backspace, form feed |
| `\n`, `\r`, `\t`, `\v` | Line feed, carriage return, tab, vertical tab |
| `\uHHHH` | Exactly four hex digits: one UTF-16 code unit |
| `\UHHHHHHHH` | Exactly eight hex digits: one Unicode scalar |

Hex digits are case-insensitive; u/U are distinct introducers. A U escape must
be within U+0000..U+10FFFF and outside the surrogate range. Above U+FFFF it produces
two units and therefore cannot form a single char literal. A u escape may represent
an isolated surrogate. Equivalent scalar/pair spellings yield equal string contents.

Direct Unicode text is allowed where the resulting literal length permits it.
`'😀'` is invalid; `"😀"` has length 2. No normalization is performed. Isolated
surrogates are preserved in memory; external encoding policy is a separate issue.

Character literals cannot contain physical line breaks. Invalid character
lengths, unknown or incomplete escapes where escapes are enabled, and
unterminated literals are errors. Embedded NUL contributes to string length.

## String forms

All four forms produce a `string`, allow multiple lines and support `${expression}`.

| Form | Backslash escapes | Unescaped double quotes in text |
| --- | --- | --- |
| `"..."` | Yes | None |
| `"""..."""` | Yes | One or two in a row |
| `r"..."` | No | None |
| `r"""..."""` | No | One or two in a row |

```text
let greeting = "Hello ${name},
Welcome back.";

let html = """<span class="count">${count}</span>""";
let path = r"C:\Users\${name}\Documents";
let json = r"""{
    "count": ${count},
    "pattern": "\\d+"
}""";
```

- At the start of a token, a lowercase `r` immediately followed by a string
  delimiter disables backslash escapes in that string's text. For example,
  `r"\n"` contains a backslash and the letter `n`. Elsewhere `r` remains
  available as an identifier.
- Prefer the three-quote opener when present. In string text, the first
  unescaped matching delimiter ends the literal. With `r`, a backslash never
  protects a quote.
- Delimiters may appear anywhere on a line. Preserve indentation and all
  line breaks inside the delimiters, including the first and last. Each
  source line break, including CRLF, contributes one LF.

## Interpolation

In string text, `${` starts an expression. The matching `}` resumes the text.
Braces alone and dollar signs outside this sequence are ordinary text.
Write `$${` to include a literal `${` in any form. This rule applies even
with `r` because it belongs to interpolation. Decoded escapes and inserted
values are never scanned again for interpolation. A string literal written
inside an interpolation expression can contain its own interpolations.
Each literal uses its own raw prefix and delimiters.

```text
let price = "$100";
let example = r"$${name}";  // Produces the literal text ${name}
```

An empty expression or missing closing brace is an error. See
[Interpolation and formatting](21-interpolation-and-formatting.md) for
evaluation, alignment and format rules.

---

[Specification](00-language-design.md) · Previous [01. Notation and naming](01-notation-and-naming.md) · Next [03. Modules, imports, and visibility](03-modules-imports-and-visibility.md)
