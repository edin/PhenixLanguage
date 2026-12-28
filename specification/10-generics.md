# 10. Generics

Classes, structs, interfaces, functions and methods can declare type
parameters. Put them in angle brackets after the name. Each parameter
stands for a type. `void` cannot be a type argument.

```text
struct Pair<K, V> {
    let key: K;
    let value: V;
}

class Box<T> {
    public property value: T { get; set; }

    public constructor(value: T) {
        self.value = value;
    }
}

fn identity<T>(value: T): T {
    return value;
}
```

## Calls and construction

Supply all type arguments in declaration order or omit the entire list
and let the compiler infer them. A type annotation always needs the full
list, as in `let score: Box<int> = new Box(42);`.

```text
let a = identity(42);                   // int
let b = identity<int>(value: 42);       // int
let entry = Pair("score", 42);          // Pair<string, int>
let label = Pair<string, int>("id", 1);
let box = new Box(entry);               // Box<Pair<string, int>>
let copy = new Box<Pair<string, int>>(label);
```

Classes require `new`. For structs, `Pair("id", 1)` and `new Pair("id", 1)`
select the same constructor. Inference applies to primary constructors
on [classes](12-classes.md#primary-constructors) and [structs](06-structs.md#primary-constructors),
constructors declared in the type body and
[automatic memberwise constructors](06-structs.md#automatic-memberwise-constructors).

In an expression, parse a name or member followed by `<...>` as a generic
call when the brackets contain a complete, nonempty list of types and
the next token is `(`. Recognize the same type argument list before
`.` or `::` for qualified access and before `;`, `,`, `)`, `]`, `}`
or end of input for standalone references. Resolve the name to distinguish
a [type expression](05b-type-expressions.md), a specialized
[function reference](19-function-values-and-lambdas.md#function-references)
or a [method reference](19a-member-references.md#resolution). For other expression
positions, group the reference as `(identity<int>)`. Otherwise parse
the operators normally. Recognition of the angle brackets
uses syntax alone and ignores whitespace. Nested type arguments may close
with `>>`. In an ambiguous expression, parenthesize the comparison to make
it explicit.

## Type inference

Apply these rules separately to each candidate during
[overload resolution](18-functions-and-calls.md).

1. Match supplied arguments to parameters, including named arguments.
2. When type arguments are omitted, match independently typed arguments
   against parameter types. A parameter `T` takes the argument's static
   type. Match `T[]` against an array element type and `Box<T>` against
   the corresponding argument of the same generic type. Recurse for
   nested types. When the parameter is a function signature, match
   [callable member references](19a-member-references.md) using their
   callback signatures. For example, `User::age` supplies `int` for `V`
   in `fn(User): V`. For a bare type parameter, retain the descriptor type.
3. Every occurrence that supplies a candidate for the same type parameter
   must agree exactly. Inference never searches for a common base class
   or promotes numeric types. Discard candidates with conflicting or
   missing type arguments.
4. Substitute the inferred or explicit types. Check constraints, then apply
   the usual argument conversions and check expressions needing context.

The expected result, omitted defaults and constraints supply no inference
candidates. Neither do `null`, empty array literals, [map literals](08a-map-literals.md) or lambdas that need
a target type. Other arguments can supply the missing context.

```text
fn choose<T>(items: T[], fallback: T): T {
    if (items.length == 0) { return fallback; }
    return items[0];
}

let n = choose([], 42);                   // T is int, so [] is int[]
let p = Pair(value: 42, key: "score");    // Pair<string, int>
let bad = new Box(null);                  // Cannot infer T
let ok = new Box<string?>(null);
```

A parameterless constructor supplies no type information. For example,
write `new Map<string, int>()` even when the destination has a declared type.

For a [variadic parameter](18-functions-and-calls.md#variadic-parameters-and-spread-arguments),
match each individual argument against the element type. For a spread,
match the source array's static element type, even if the array is empty.
An omitted variadic part supplies no inference candidate.

```text
fn collect<T>(...values: T): T[] => values;
let items = [1, 2];
let more = collect(...items, 3); // int[]
let empty = collect<int>();      // collect() alone cannot infer T
```

## Optional constraints

Write a constraint after the type parameter and a colon. Join requirements
on one parameter with `&`. All must hold. A comma starts another parameter.

```text
fn save<T: Serializable>(value: T): string {
    return value.serialize();
}

fn create<T: class & new()>(): T {
    return new T();
}

struct Entry<K: notnull, V> {
    let key: K;
    let value: V;
}
```

Only `K` is constrained in `Entry`. The same syntax applies to generic
types, functions and methods.

| Constraint | Requirement |
| --- | --- |
| class | Non-null reference type, including interface/array/string/function references |
| struct | Non-nullable value type |
| notnull | Non-nullable storable type |
| Base class | Non-null type assignable to that class |
| Interface | Non-null implementing class/interface type |
| new() | Concrete class with an accessible public parameterless constructor |

When present, a category or base class comes first, followed by interfaces,
then `new()`. Duplicate, conflicting and redundant constraints are errors.
Use `new()` with `class` or a base class. It requires an actual public
zero-parameter constructor. Optional arguments do not satisfy it. Abstract
classes, interfaces, arrays, strings and value types cannot satisfy `new()`.

## Checking concrete operations

Check errors independent of type parameters at declaration time. For each
required instantiation, substitute the concrete types and check dependent
operations at compile time. Ordinary rules for member access, operators,
conversions, nullability and initialization apply.

```text
fn add<T>(a: T, b: T): T {
    return a + b;
}

let total = add(10, 20);        // int
let title = add("Pen", "cil");  // string
let mixed = add(1, "a");        // Inference fails
let flags = add(true, false);   // T is bool, which has no + operator
```

An unconstrained `value.reset()` is valid when the concrete type has an
accessible method matching the call. An explicit interface constraint also
requires the type to implement that interface. A matching method alone
cannot satisfy a declared interface constraint.

Similarly, `new T()` without a constraint uses the concrete type's normal
construction rules, including defaultable values. A `struct` constraint
alone does not guarantee that every field has a default.

A failed constraint removes a candidate during overload resolution. An
invalid operation in the selected body is a compile-time error. The compiler
does not retry another overload or defer checking until runtime.

## Type identity and sharing

The declaration and ordered type arguments identify a generic type.
Import aliases preserve that identity. Type arguments are invariant.
Even when `Player` extends `Actor`, `Box<Player>` cannot be assigned to
`Box<Actor>`.

Implementations may share layouts and code and emit only required operations.
Sharing must preserve type checks, overload selection, diagnostics, reference
tracking and [separate static storage](16-static-members.md) for each
distinct constructed type.

Ordinary recursion can reuse an existing instantiation. The compiler must
diagnose unbounded growth of type arguments and may impose instantiation
limits. Cross-module ownership and deduplication remain
[open decisions](28-open-decisions.md).

---

[Specification](00-language-design.md) · Previous [09. Strings](09-strings.md) · Next [11. Conversions and type checks](11-conversions-and-type-checks.md)
