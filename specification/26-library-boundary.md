# 26. Library boundary

A Phenix implementation provides the language built-ins and a minimal
`Core`. A host chooses which additional modules it makes available.
A module's availability and the names in scope in a source file are
separate decisions.

## Minimal Core

The fixed [prelude](03-modules-imports-and-visibility.md) makes these
names available without an import and protects them from shadowing.

- The [built-in types](05-types-and-values.md#built-in-types).
- [`Type` and `Type<T>`](05b-type-expressions.md),
  [`Property<T, V>` and `Function<S>`](19a-member-references.md) and
  [`Condition<T>`](20-operators.md#expression-building).
- [`Exception`](23-exceptions.md#exception-details) and the
  [required guest failure types](23-exceptions.md#required-guest-failures).
- [`Disposable`, `Iterable<T>`, `Iterator<T>`, `KeyedIterable<K, V>` and
  `KeyedIterator<K, V>`](24-iteration-and-cleanup-protocols.md#core-interfaces).

`Core` is reserved. `import Core;` permits qualified access to the same
declarations. The compiler recognizes their identities across aliases.
Implementations must also provide the specified built-in behavior, including
array and string indexing, nullable operations and [built-in formatting](21-interpolation-and-formatting.md#built-in-formats).
They may use runtime operations, library code or both.

## Optional standard modules

`Std.*` denotes the standard module family in this document. Import a
specific module by its full name. There is no wildcard import. Each
module is optional and independent of its siblings.

```text
module Scores;

import Std.Collections as C;

let points: C.Map<string, int> = { "Ada": 10 };
```

The [standard library proposal](../proposals/standard-library-design.md)
describes collection APIs and candidate modules. `List<T>` and `Map<K, V>`
are outside the prelude. [Map literals](08a-map-literals.md) require the
standard `Std.Collections.Map<K, V>` declaration as their target. An alias
preserves that identity. A different type named `Map` cannot substitute for it.
Programs using only arrays need no collections module.

A missing imported module, unresolved required declaration or incompatible
binding is a compile or link error before initialization. Identify the
module and, where applicable, the expected declaration and actual signature.

## Automatic imports

By default a file sees only the fixed prelude, its own module and its
explicit imports. A host or project can configure a set of plain module
imports for selected source modules before compilation. For example,
adding `Std.Collections` and `Game` to scripts makes their public names
available in each script file. The setting does not propagate to dependencies.

Build the effective imports separately for each file.

1. Keep all explicit imports and their [ordinary duplicate checks](03-modules-imports-and-visibility.md#aliases).
2. For each configured module, omit the automatic import if that file
   explicitly imports the same module, including through an alias.
   Skip the file's own module.
3. Treat each remaining entry as a plain import. Apply the same visibility,
   [ambiguity rules](03-modules-imports-and-visibility.md#name-lookup-and-conflicts),
   cycle checks and [initialization dependencies](16-static-members.md#ordering-and-access)
   as for source imports, even if no imported name is used.

For example, with automatic `Std.Collections`, the explicit alias in
`Scores` above still requires `C.Map`. Imports from different modules
have equal priority. Report configured imports by module name in diagnostics.
Changing this configuration requires resolving the affected source again.

## Compiler-recognized members

| Source operation | Contract |
| --- | --- |
| `"${item}"`, `"${item:hex}"` | [`toString()` and `toString(format: string)`](21-interpolation-and-formatting.md#custom-formatting) |
| `for ... in` | [Factories, advancement, current value, optional key and cleanup](24-iteration-and-cleanup-protocols.md#protocol-selection) |
| `using` | [`Disposable` or a qualifying `dispose()`](25-using.md#disposal-pattern) |
| `a + b` and other struct operations | [Declared operator methods](20-operators.md#struct-operators) |
| `items[index]` on a user type | [Declared indexed properties](14a-indexers.md) |

Resolve these contracts from static types and visible declarations, including
concrete generic specializations. Each feature defines its own signature
and fallback rules. A method pattern creates no interface conversion.
Ordinary virtual dispatch still applies after selection. The compiler never
searches a `variant` payload for a matching method at runtime.

## Native modules

A host can publish typed Phenix declarations backed by native code.
Source and native modules share one module namespace. Both follow the
same imports, aliases, visibility, type identity, overload resolution,
argument conversions and initialization rules. Named arguments require
published parameter names. Validate required bindings against the declared
signatures before running any initializer.

The host defines registration, calling conventions, marshaling and storage.
Bindings must preserve observable Phenix behavior, including value copies,
reference identity and declared cleanup obligations. Document ownership
and lifetimes for borrowed resources. Translate recoverable native failures
explicitly under the [guest exception rules](23-exceptions.md#guest-exceptions-and-host-controls).

---

[Specification](00-language-design.md) · Previous [25. Using and defer](25-using.md) · Next [27. Deferred features](27-deferred-features.md)
