# 27. Deferred features

- [Automatic owner binding](../proposals/automatic-owner-binding.md) for fields.
- Language-level events/signals; use callbacks or future library subscription APIs.
- Const parameters/receivers, const ref, explicit ref/out/in, reference returns/captures.
- Struct interfaces, generated structural equality, user operators/conversions.
- Explicit interface implementations, indexer declarations, `init` accessors,
  object initializers.
- Combining primary and traditional constructors, same-class constructor delegation and `init` blocks.
- Multiple class inheritance, sealed/reabstracted overrides, static abstract interface methods,
  generic virtual methods, extension methods, reflection.
- Trailing `where` clauses. Use [inline constraints](10-generics.md#optional-constraints).
- Generic defaults/non-type/variadic arguments, user specializations, partial inference,
  constraints between parameters, operator constraints, runtime open generics.
- Raw pointers, unions as source types, C ABI declarations, extra primitive widths.
- Jagged/multidimensional array surface, slices, List-targeted literals, resizing arrays.
- Switch expressions/patterns/guards, goto/labels, ternary, assignment expressions,
  unsigned-right-shift, general nullable lifted operators, null-forgiving syntax.
- Local named functions, recursive lambda initialization, unparenthesized general
  lambdas, method-group inference, async/await, expression trees, function pointers.
- Nested interpolated literals, variable-length hex escapes,
  numeric type suffixes, culture-specific and custom formatting, Unicode identifiers.
- Attribute syntax and semantics. The [lexical rules](02-lexical-rules.md) reserve `@`.
- Static constructors/classes/imports/local storage, mutable module
  globals, top-level execution, namespaces, partial/nested types, wildcard imports.
- Variadic/spread/named-only arguments, positional-after-named calls, relaxed overload
  lookup, return-context overload inference, checked/unchecked mode switches.

---

[Specification](00-language-design.md) · Previous [26. Library boundary](26-library-boundary.md) · Next [28. Open decisions](28-open-decisions.md)
