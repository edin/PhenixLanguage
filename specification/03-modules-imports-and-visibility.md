# 03. Modules, imports, and visibility

## Module names

Every file starts with `module`, followed by imports and declarations.
A module name consists of one or more case-sensitive identifiers separated
by dots.

```text
module System.IO;

public const bufferSize: int = 4096;
```

`System.IO` and `System` are independent modules. Neither has special
access to the other's declarations. Importing one does not import the other.
File paths do not determine module names.

Files with the same module name share declarations regardless of file order.
Except for the Core [`Type` family](05b-type-expressions.md#identity-and-metadata),
reject duplicate type or binding names and duplicate callable signatures.
Source and native modules share one set of module names. A type's identity
includes its full module name.

Top-level declarations include types, free functions, constants and
[module variables](16-static-members.md#module-variables) declared with
`let` or `var`. Standalone executable statements at module scope, nested
types and partial types are excluded.

## Imports

A plain import makes all public top-level types, functions, constants and variables
available by their short names. You can also qualify them with the full
module name. For example, assume `Math` declares `public fn sqrt(value: double): double`.

```text
module Reports;

import Math;
import System.IO;

fn calculate(): double {
    let x = sqrt(42);
    let y = Math.sqrt(42);
    let size = bufferSize;
    let capacity = System.IO.bufferSize;
    return x + y;
}
```

Importing a type does not bring its members into scope. Use `Color.Red`
for an enum member, for example. `import System.IO;` does not create an
`IO` alias. Use the full name or declare an alias explicitly.

Source imports apply only to the file that declares them.
[Automatic imports](26-library-boundary.md#automatic-imports) can supply
additional plain imports per file. They are neither
transitive nor re-exported. If a public signature mentions another module's
public type, callers need their own import to name that type.

## Aliases

An aliased import makes the module available only through the alias.
It introduces no unqualified names. The alias leaves type identity unchanged.

```text
module Reports;

import Math as M;
import System.IO as IO;

fn calculate(): double {
    let size = IO.bufferSize;
    return M.sqrt(42);
}
```

Duplicate import bindings are errors, including repeated identical imports.
An alias cannot collide with a declaration in the current module, a reserved
core name or another module qualifier in the file.

## Name lookup and conflicts

1. Apply the usual [scope rules](04-variables-and-scope.md). Local names,
   accessible members and declarations in the current module take precedence
   over names from plain imports.
2. If no name was found, look for a public declaration in the directly
   imported modules. A single matching module supplies the name.
3. If multiple modules supply the name, report ambiguity at the unqualified
   use. List the matching modules. Import order never selects a winner.

For example, if both modules define `sqrt`, both imports are valid.

```text
module Reports;

import Math;
import Statistics;

fn calculate(): double {
    let x = Math.sqrt(42);
    let y = Statistics.sqrt(42);
    // let z = sqrt(42);   // Ambiguous
    return x + y;
}
```

Alternatively, write `import Statistics as Stats;` in place of
`import Statistics;`. Then `sqrt(42)` selects `Math` and `Stats.sqrt(42)`
selects `Statistics`.

Resolve the module before [overload selection](18-functions-and-calls.md#overloads).
Do not combine overloads from different modules or fall back to another
module when the selected group has no matching signature. For a qualified
name, use the longest matching complete module qualifier in scope. An alias
can disambiguate a module path from member access.

## Visibility

Top-level types, free functions, constants and variables belong to their module by
default. Every file in that module can use them. Write `public` to make
them available to importing modules. Explicit `internal` has the same
effect as omitting the modifier at the top level.

| Declaration | Default | Allowed modifiers |
| --- | --- | --- |
| Top-level type | `internal` | `public`, `internal` |
| Free function | `internal` | `public`, `internal` |
| Top-level constant | `internal` | `public`, `internal` |
| Module `let` or `var` | `internal` | `public`, `internal` |
| Struct member | `public` | `public`, `internal`, `private` |
| Class member | `private` | `public`, `internal`, `private`, `protected` |
| Interface requirement or constant | `public` | `public` |
| Interface function with a body | `public` | `public`, `private` |
| Local binding | Lexical scope | None |

```text
module Geometry;

public struct Point {
    var x: int;             // Public
    var y: int;             // Public
}

public class Cursor {
    var position: Point;    // Private

    public fn moveTo(point: Point): void {
        self.position = point;
    }
}

class Layout {
    public var origin: Point;  // Accessible only within Geometry
}
```

Member defaults apply to fields, methods, properties, constants and constructors
declared in the type body. [Class](12-classes.md#primary-constructors) and
[struct](06-structs.md#primary-constructors) primary constructors are public.
Their field parameters use the usual field visibility defaults.
A member can never be more accessible than its type.
For example, another module can import `Point` and `Cursor`, but it cannot
name `Layout` or access `Layout`'s members.

- `public` allows access wherever the containing type is accessible.
- `internal` limits access to the declaring module across all its files.
- `private` limits access to the declaring type.
- `protected` also allows derived classes to access the member through
  `self` or `base`.

Public signatures cannot expose less accessible types, including through
bases, interfaces, generic arguments and constraints.

Overrides preserve visibility and parameter names. Interface implementations must
be public. A template uses its definition's access rights, never privileges from
the instantiation site.

The fixed Core prelude supplies [built-in types](05-types-and-values.md), Exception and
required runtime failure types, the [Core metadata types](26-library-boundary.md#minimal-core),
and the five [iteration and cleanup interfaces](24-iteration-and-cleanup-protocols.md).
These identities cannot be shadowed. Core is a reserved module identity;
`import Core;` enables qualified access to the same API. Other library types,
including `List<T>` and `Map<K, V>`, require an explicit or configured
import of their module. See [optional standard modules](26-library-boundary.md#optional-standard-modules)
and [native modules](26-library-boundary.md#native-modules).

Imports establish initialization dependencies. Resolving an import executes
no user code. Import aliases always refer to the same module storage within
an execution instance.

## Program startup

After [module initialization](16-static-members.md#compiler-generated-module-initializers),
a standalone program calls `main` in its root module.

```text
module Application;

fn main() {}
```

The root module must declare exactly one non-generic, parameterless free
function named `main`. It can appear in any file in that module and needs
no `public` modifier. Methods, imports and overloads with parameters do
not participate in startup, even if every parameter has a default.

A variadic `main` also has a parameter and cannot serve as the entry point.
The usual [return type rules](18-functions-and-calls.md#function-bodies-and-return-types)
apply. A block with no annotation returns `void`. The expression form
`fn main() => 0;` infers `int` and is equivalent to the following declaration.

```text
fn main(): int {
    return 0;
}
```

Both `main` and `entry` are ordinary identifiers. Libraries and host-driven
modules need no `main`. Importing a module never calls its `main`.

## Initial build and loading model

1. Resolve the root module and its imports recursively. Report import cycles,
   including self-imports, at the import that closes the cycle.
2. Check declarations, visibility, signatures and types across the graph.
3. Compile the source modules and required generic specializations. Native
   modules supply registered declarations and bindings.
4. Link and validate the whole program without executing guest code.
5. For each execution instance, run the generated initializers
   [in dependency order](16-static-members.md#ordering-and-access).
   Only successful initialization permits entry or exported calls.

Modules retain their names, visibility and output boundaries. Building and
loading a program never runs user code.

---

[Specification](00-language-design.md) · Previous [02. Lexical rules](02-lexical-rules.md) · Next [04. Variables and scope](04-variables-and-scope.md)
