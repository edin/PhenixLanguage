# 14a. Indexers

An indexer is an instance [property](14-properties.md) with one or more
index parameters. Classes, structs and interfaces can declare indexers.
[Arrays](08-arrays.md) and [strings](09-strings.md) keep their built-in
indexing rules.

```text
interface ReadOnlyList<T> {
    property [index: int]: T { get; }
}

class Window<T>(private let storage: T[]) implements ReadOnlyList<T> {
    public property [index: int]: T {
        get => storage[index];
        set {
            storage[index] = value;
        }
    }
}

fn example(): int {
    let window = new Window<int>([10, 20]);
    window[1] += 5;
    let view: ReadOnlyList<int> = window;
    return view[1];  // 25
}
```

## Declaration

Write `property [parameters]: ResultType`. Each parameter has a distinct
name and explicit type. Use required positional parameters only. A getter
is required. An optional setter receives the implicit `value` of the result
type. Reserve `value` and `field` inside the declaration. Each accessor
receives its own copies of the evaluated index arguments.

```text
class Grid(private let cells: int[], private let width: int) {
    public property [row: int, column: int]: int =>
        cells[row * width + column];
}
```

An expression body declares a getter-only indexer. Concrete accessors
require bodies. Indexers have no automatic backing field, `field` access,
initializer or static form. The implementation supplies storage and defines
bounds, missing-key behavior and any validation.

Apply ordinary property visibility and setter restrictions. Class indexers
may be virtual, abstract or overridden. Abstract and required interface
accessors use semicolons. Interface defaults supply bodies. Overrides match
the ordered parameter types, result type, accessors and visibility.
A public indexer may satisfy a getter-only interface requirement even if
it also exposes a setter. Fields and named properties cannot implement
indexers. Apply [interface conflict rules](13-interfaces.md#conflict-resolution)
separately to each index signature.

## Selection and evaluation

Select by the receiver's static type and ordered index argument types
using [overload resolution](18-functions-and-calls.md#overloads). Parameter
names, result type, setter availability and the assigned value cannot
distinguish overloads. Reject missing or ambiguous matches. Check accessor
accessibility after selection. Normal virtual dispatch applies.

Evaluate the receiver once, then each index once from left to right.
Reuse those values throughout the operation.

| Operation | Accessor order |
| --- | --- |
| `a[i]` | Call the getter once |
| `a[i] = x` | Evaluate and convert `x`, then call the setter once |
| `a[i] += x` | Read once, evaluate `x`, combine and convert, then write once |
| `a[i]++` | Read once, increment and convert, then write once |
| `a[i] ??= x` | Read once and evaluate and store `x` only for null |
| `a?[i, j]` | Skip both indices and the getter when the receiver is null |

All writes require an accessible setter. Apply ordinary
[assignment](20-operators.md#assignment-compound-assignment-and-increment)
and [conditional access](20-operators.md#conditional-access) rules.
A failure skips remaining steps and preserves earlier side effects.
Conditional indexing is read-only.

Struct getters are read-only. Struct setters require a writable receiver.
An indexer returning a struct supplies a copy. To change a field, update
a local copy and assign it back through the setter. An indexer returning
a reference still shares the referenced object.

---

[Specification](00-language-design.md) | Previous [14. Properties](14-properties.md) | Next [15. Initialization](15-initialization.md)
