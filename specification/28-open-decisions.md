# 28. Open decisions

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
  receiver aliases, unwind exceptions, retain callbacks, reset type state
  after failures and validate native results.
- **Library.** Settle the exception API, indexers, equality, hashing and
  formatting adapters before finalizing collections.

---

[Specification](00-language-design.md) · Previous [27. Deferred features](27-deferred-features.md)
