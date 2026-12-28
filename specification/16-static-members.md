# 16. Static members

Module variables and static fields belong to an execution instance. All
calls in that instance share their current values. Two instances of the
same linked program have independent storage and initialization state.

## Module variables

```text
module Game;

public let title = "Phenix";
public var score = 0;

let messages: Map<string, string> = {
    "en": "Hello",
    "bs": "Zdravo",
};

public fn addScore(points: int) {
    score += points;
}
```

The example assumes the standard library `Map` import. The map is created
once for each execution instance. The [map literal](08a-map-literals.md)
gets its key and value types from the declaration.

Use `let` for a binding that cannot be reassigned and `var` for a writable
binding. Both have instance lifetime without a `static` modifier. Use
[`const`](17-constants.md) for a compile-time value. A `let` binding can
refer to a mutable collection.

```text
module Application;

import Game;

fn main(): int {
    addScore(10);
    return Game.score;
}
```

## Type members

```text
class Settings {
    public const maxRetries = 8;
    public static let retryDelays = [1, 2, 4];
    public static var retryCount = 1;
    public static property title: string { get; set; } = "Arena";

    public static fn reset() {
        retryCount = 1;
    }
}
```

Classes and structs can declare static fields, functions and properties.
[Interfaces](13-interfaces.md#members) can declare constants and static
functions with bodies. They have no static storage.

Inside the declaring type, ordinary lookup can resolve a static member by
its short name. Elsewhere use the declaring type, such as `Settings.reset()`.
An instance or a derived type cannot qualify the name. Static functions
and accessors have no `self` or `base`. They cannot be virtual, abstract,
overrides or implementations of instance requirements.

## Storage and defaults

- A module `let` or `static let` requires an initializer. A module `var`
  or `static var` may omit it only with an explicit type that has a
  [default value](15-initialization.md#defaults).
- A declaration initializer can [supply the type](15-initialization.md#field-type-inference).
  Assignments after initialization cannot change it.
- Static [property backing fields](14-properties.md#backing-storage) require
  an initializer or a valid default. A declaration initializer writes the
  storage directly. Computed properties without storage need no initialization.
- Each distinct constructed generic type in the linked program has its own
  static storage. `Counter<int>` and `Counter<string>` remain independent
  even if they share executable code. Aliases of the same type share storage.
- Constants require no runtime storage initialization. Reading a constant,
  calling a function or constructing an object never initiates a second
  initialization pass.

## Compiler-generated module initializers

The compiler generates a hidden initializer for each module with runtime
initialization work. It covers both module variables and static storage
declared by types in the module. Source code cannot name, invoke or override
it. No user-written module body or static constructor is required.

Loading, linking and validating code run no guest initializers. An execution
instance starts as follows.

1. Allocate fresh instance storage and establish the host context and bindings.
2. Initialize every module in the linked import graph, dependencies first.
   Visit a shared dependency once, even when several modules import it.
3. Mark the instance ready only after all initializers have completed.
   A standalone program then calls the root `main`. A host can now invoke
   exports repeatedly without rerunning initialization.

Initializers may call ordinary functions, including same-type helpers and
registered host functions. A host cannot start another invocation on the
same instance while it is initializing. Importing a module never calls its
`main`.

## Ordering and access

Order modules by their import dependencies. When several modules are ready,
choose the ordinally smallest fully qualified module name. Within a module,
order files by ordinal logical source path, then declarations in source order.
A type contributes its static initializers at its declaration, in member
order. Complete base static initialization before derived static initialization.
If the base is declared later, process its static storage first and skip
it when encountered again. Independent constructed forms of one generic
type use ordinal order of fully qualified concrete type arguments.

Each binding becomes available only after its initializer completes or
its default is established at its place in this order. Evaluate each
initializer once. A helper may read earlier bindings. It cannot read or
write unfinished storage, including its own destination. The rule also
applies through properties and indirect calls. Constants are always available.

```text
module Settings;

let directory = "config";
let path = makePath();

fn makePath(): string {
    return directory + "/settings.json";
}
```

Here `directory` is ready when `makePath` runs. Moving `path` above
`directory` would make that read invalid. Reject direct forward accesses
and statically known initialization cycles at compile time. An indirect
access to unfinished storage or reentry into an initializer raises
`InvalidOperationException`. Do not expose zero-filled storage as a value.

## Failure and reset

An exception escaping an initializer stops startup. Report the original
failure and its initialization trace. Skip remaining initializers, `main`
and host calls into exports. The failed instance cannot retry initialization
on later access. Earlier external effects are not rolled back.

Reset discards the instance's module and static state, including failures.
Run startup again with fresh storage before accepting calls. References in
live module and static storage keep their targets reachable. Resource
disposal remains explicit. No thread-safety guarantee is implied.

---

[Specification](00-language-design.md) · Previous [15. Initialization](15-initialization.md) · Next [17. Constants](17-constants.md)
