# 27. Deferred features

- [Automatic owner binding](../proposals/automatic-owner-binding.md) for fields.
- Generators and `yield`.
- Generalized collection literals for arbitrary library or user types.
- Conditional scope guards such as `defer success` and `defer failure`.
- Language-level events/signals; use callbacks or future library subscription APIs.
- Compile-time functions (`const fn`) and evaluation of user-written constructor bodies.
- [Struct interface conformance and borrowed parameters](../proposals/borrowed-interfaces.md).
- Const parameters/receivers, mutable references, output parameters and
  reference returns/captures.
- User conversions, class operators and derivations beyond
  the [supported struct operators](20-operators.md#derived-operators).
- Explicit interface implementations, `init` accessors,
  object initializers.
- Combining primary and traditional constructors, same-class constructor delegation and `init` blocks.
- Multiple class inheritance, sealed/reabstracted overrides, static abstract interface methods,
  generic virtual methods, extension methods, dynamic reflection and member enumeration.
- Trailing `where` clauses. Use [inline constraints](10-generics.md#optional-constraints).
- Generic defaults/non-type/variadic arguments, user specializations, partial inference,
  constraints between parameters, operator constraints, runtime open generics.
- Raw pointers, unions as source types, C ABI declarations, extra primitive widths.
- Jagged/multidimensional array surface, slices, List-targeted literals, resizing arrays.
- Exception filters and automatic aggregation of cleanup failures.
- Pattern guards, destructuring, labeled jumps, `goto`, assignment expressions,
  first-class range values,
  unsigned-right-shift, nullable arithmetic and ordering, null-forgiving syntax.
- Local named functions, recursive lambda initialization, bound struct methods,
  implicit generic specialization of function references, async/await,
  automatic lambda-to-expression-tree conversion and function pointers.
- Variable-length hex escapes, numeric type suffixes, culture-specific
  formatting and Unicode identifiers.
- Attribute syntax and semantics. The [lexical rules](02-lexical-rules.md) reserve `@`.
- Static constructors/classes/imports/local storage, user-written module
  initializer blocks, standalone top-level statements, namespaces, partial/nested types,
  wildcard imports.
- Runtime default expressions and return type inference for named block bodies.
- Named-only arguments, positional-after-named calls, relaxed overload
  lookup, return-context overload inference, checked/unchecked mode switches.

---

[Specification](00-language-design.md) · Previous [26. Library boundary](26-library-boundary.md) · Next [28. Open decisions](28-open-decisions.md)
