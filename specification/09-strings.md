# 09. Strings

A `string` is an immutable sequence of UTF-16 code units. Each unit is a
`char`. Assigning a string copies the reference. Reassigning a variable
leaves the original text unchanged.

```text
var text = "Pen";
let original = text;
text += "cil";  // text is "Pencil", original is "Pen"
```

All [string literal forms](02-lexical-rules.md#string-forms) produce the
same type. Use `string?` when a reference may be `null`.

## Length and indexing

The read-only `length` property is an `int`. A zero-based `int` index
returns one `char`. An index below zero or at least `length` raises
`IndexOutOfRangeException`.

```text
let name = "Phenix";
let first = name[0];       // 'P'
let last = name[name.length - 1];  // 'x'
let smile = "\U0001F600";
let size = smile.length;   // 2
```

A surrogate pair occupies two positions. An embedded NUL counts as one
unit. [Constant strings](17-constants.md#strings) support compile-time
length and indexing. Reading and iterating work like a `char[]`. A string exposes no
writable elements, so `name[0] = 'p';` is a compile-time error even if
`name` is a `var`. There is no implicit conversion to or from mutable `char[]`.

## Concatenation

`+` requires two non-null strings and produces their combined contents.
`+=` assigns the result back to a writable string variable or location.
Neither operator formats numbers or characters or treats `null` as empty.

```text
let language = "Phenix";
let version = 1;
let title = language + " guide";
let label = "${language} ${version}";
let invalid = language + version;  // Compile-time error
```

Use [interpolation](21-interpolation-and-formatting.md) for formatting.
Use `??` to supply a fallback for nullable text before concatenation.

## Equality

`==` and `!=` accept any combination of `string` and `string?`. Two nulls
are equal. If exactly one operand is null, they are unequal. Otherwise,
compare UTF-16 code units in order, with case sensitivity and no Unicode
normalization. Sharing or interning a string cannot affect this comparison.

```text
let missing: string? = null;
let other: string? = null;
let empty: string? = "";
let a = missing == other;          // true
let b = missing == empty;          // false
let c = empty == "";               // true
let d = "Pen" + "cil" == "Pencil"; // true
let e = "A" == "a";                // false
```

## Iteration

[`for ... in`](22-control-flow.md#collection-iteration) evaluates the string once and
visits its code units in increasing index order. The value is a `char`.
Both the ordinal and the key are the zero-based `int` index.

```text
let text = "abc";
let units = new char[text.length];
for i, unit in text {
    units[i] = unit;
}
```

The loop copies each unit into an independent array. An empty string
produces no iterations. Iterating `"\U0001F600"` produces two iterations,
one for each surrogate.

See the [proposed string methods](../proposals/standard-library-design.md#strings).

---

[Specification](00-language-design.md) · Previous [08a. Map literals](08a-map-literals.md) · Next [10. Generics](10-generics.md)
