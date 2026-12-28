# 28. Open decisions

- **Function keyword.** Consider `function` for declarations and function
  types. The draft uses `fn` for both. Compare readability in nested
  callback signatures and decide whether to reserve `function`. Lambdas
  need neither keyword.

- **Collection literals.** Decide whether unannotated sequence literals should
  produce `T[]`, `Array<T>` or `List<T>`, and when key-value literals should
  infer `Map<K, V>`. Revisit empty, mixed and nested literals before finalizing
  the defaults. See [arrays](08-arrays.md#literals-and-inference) and
  [map literals](08a-map-literals.md#expected-type).
- **Construction.** Define how to prove initialization and prevent `self`
  from escaping too early. Keep the [initialization rules](15-initialization.md)
  until these checks are precise.
- **Nullability.** Complete the conversion rules for nested annotations,
  reference upcasts and invariant generic types.
- **Overloads.** Resolve ties and incomparable conversions deterministically
  without using the function body or expected return type.
- **Modules.** Define package versions, resolution, output formats, native
  bindings, export metadata, handling of program results and source diagnostics.
- **Generics.** Decide which module owns each specialization and how to
  identify and deduplicate it across a build.
- **Immutable character arrays.** Could `const char[]` be another spelling
  for `string`? This would require immutable contents through every alias.
  A read-only view of a mutable array alone cannot provide that guarantee.
- **Text.** Preserve UTF-16 code units in source constants and storage.
  Define how to encode isolated surrogates and when to use exponential notation.
- **Runtime.** Specify how to track live references, copy values, preserve
  receiver aliases, unwind exceptions, retain callbacks, and validate native results.
- **Library.** Settle additional exception types, equality, hashing and
  formatting adapters before finalizing collections.

- **Struct references.** Evaluate the [staged borrowing proposal](../proposals/borrowed-interfaces.md).
  Can constrained generic calls cover most uses? Measure whether synchronous
  borrowed dispatch and local views justify their additional lifetime checks.

---

[Specification](00-language-design.md) · Previous [27. Deferred features](27-deferred-features.md)
