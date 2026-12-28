# 04. Variables and scope

## Local variables

```text
let maximum = 100;
var count: int;
count = 0;
var target: Account? = null;
```

- `let name [: Type] = expression;` requires initialization and forbids rebinding.
- `var name [: Type] [= expression];` permits reassignment. Without an initializer
  it requires a type and assignment before use.
- One binding per declaration. Inferred types are fixed; assignment does not change them.
- [Constants](17-constants.md) require compile-time values. A `let` initializer may run at runtime.

## Module variables

At module scope, `let` and `var` follow [module storage rules](16-static-members.md#storage-and-defaults).
Their initializers run once per execution instance. Every file in the module
shares the same binding. A public `var` permits assignment by importing
modules. Use a public `let` or expose a function to restrict reassignment.
Unlike a local, a typed module `var` without an initializer receives its
type default when available.

## Parameters

The [borrowed parameter proposal](../proposals/borrowed-interfaces.md)
explores `name: &Interface` for synchronous, non-escaping calls.

Ordinary parameters, including lambda parameters, are mutable local copies.
The caller can pass either a `let` or a `var`. Reassigning a parameter only
changes the local copy.

```text
fn increment(value: int): int {
    value += 1;
    return value;
}

let start = 10;
let next = increment(start);  // next is 11, start is still 10
```

A struct parameter receives a copy of the struct. For a class or array,
the parameter receives a copy of the reference. Both references still
reach the same object.

```text
fn update(values: int[]) {
    values[0] = 42;  // Changes the shared array
    values = [0];    // Replaces only the local reference
}

let numbers = [1];
update(numbers);     // numbers[0] is 42
```

## Fields

Classes and structs use `var` for mutable fields and `let` for read-only
fields. [Visibility](03-modules-imports-and-visibility.md#visibility) controls
who can access a field. Mutability controls whether it can be reassigned.
A declaration initializer can [supply the field type](15-initialization.md#field-type-inference).

In a [class](12-classes.md#primary-constructors) or
[struct](06-structs.md#primary-constructors) primary constructor, `let`
and `var` also declare fields. A plain parameter creates no field.

```text
struct Item {
    let id: int;
    var count: int;

    constructor(id: int) {
        self.id = id;
        self.count = 0;
    }
}

class Account {
    public let name: string;
    var balance: int;

    public constructor(name: string) {
        self.name = name;
    }
}
```

An instance `let` field is initialized once under the
[initialization rules](15-initialization.md#read-only-fields).
The same distinction applies to [static fields](16-static-members.md).

## Read-only values

A `let` local or field keeps its value. For a reference, that value is
the reference itself. The referenced object's mutable fields and array
elements can still change.

For a struct held in `let`, direct field and property writes are errors.
Only [read-only methods](06-structs.md#read-only-and-mutating-methods) may
be called on it. To mutate a separate copy, assign it to a `var`. Reference fields still share their referenced objects.

## Scope

Each brace block introduces scope. A local is visible after its initializer or
uninitialized declaration, never in its own initializer. No hoisting. Reject
duplicate names and shadowing of enclosing locals/parameters, including lambda
parameters; disjoint sibling scopes can reuse names.

Parameters may share names with fields. Expression lookup prefers the local;
use self.member, DeclaringType.member, or CurrentModule.member to qualify another
declaration. Reject shadowing visible type/type-parameter names, import aliases,
and reserved core names.

A three-part `for` initializer local spans the header and body.
[Collection and range bindings](22-control-flow.md#collection-iteration)
span one iteration. [Nullable bindings](22-control-flow.md#nullable-bindings)
are visible only in the successful body.
[Type bindings](11-conversions-and-type-checks.md#type-bindings) introduce read-only
locals on the successful path of a condition.
Switch case blocks, expression arms and catch handlers have distinct scopes. Finally cannot see a
catch's locals. Closures can retain storage beyond lexical scope.

A variable may be read only if assigned on every reachable incoming normal path.
Locals have no automatic defaults, even nullable locals. Compound assignment first
reads its target. A possibly zero-iteration loop cannot prove a later assignment.
Initially track whole struct locals, not per-field initialization.

---

[Specification](00-language-design.md) · Previous [03. Modules, imports, and visibility](03-modules-imports-and-visibility.md) · Next [05. Types and values](05-types-and-values.md)
