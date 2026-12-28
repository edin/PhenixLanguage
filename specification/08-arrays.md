# 08. Arrays

An array `T[]` is a reference to a fixed-length sequence of elements of
type `T`. Elements are writable. The `length` property is a read-only `int`.

```text
let items = [1, 2, 3, 4];  // int[]
let alias = items;
alias[0] = 42;             // items[0] is now 42
let count = items.length;  // 4
```

A `let` binding prevents rebinding. It still allows writes through the
reference. Two arrays compare equal only when they refer to the same array.
Each literal creates a fresh array, including an empty literal.

## Literals and inference

This draft keeps `T[]` as the provisional result of a uniform array literal.
The [default collection type](28-open-decisions.md) remains open.

An expected array type supplies the element type. Each element must be
assignable to that type. Without an expected type, all elements must
independently infer the same type. Evaluate each element once, from left
to right. A trailing comma is allowed.

```text
let scores = [10, 20, 30];                 // int[]
let names: string[] = [];                  // Empty string array
let values: variant[] = [42, "ok", null];  // Explicitly mixed
let missing: Account?[] = [null, null];
```

An empty literal, a literal containing only `null`, or a mix of different
inferred types needs an explicit context. For example, `let data = [1, "a"];`
is an error. The compiler never chooses [`variant`](05a-variant.md)
automatically to reconcile different element types.

## Construction

```text
let scores = new int[3];                        // [0, 0, 0]
let slots = new Account?[3];                    // [null, null, null]
let squares = new int[4] { i => i * i };        // [0, 1, 4, 9]
let accounts = new Account[3] { i => new Account() };
```

- `new T[length]` requires a [default value](15-initialization.md) for `T`,
  even when the length is zero. It never calls an element constructor.
  For an empty array of non-null accounts, use `let accounts: Account[] = [];`.
- `new T[length] { i => expression }` initializes each element in increasing
  index order. The read-only `int` binding `i` is local to the initializer.
  The expression receives `T` as its expected type and runs once per element.
  A zero length skips it. This syntax is specific to array construction.
- Evaluate the length once. A negative constant length is a compile-time
  error. A negative length at runtime raises `ArgumentOutOfRangeException`.

If an element fails to initialize, stop and propagate the failure. No partial
array becomes available to the caller. Earlier side effects remain. Unreachable
objects follow the usual [lifetime rules](05-types-and-values.md#copying-values-and-references).
Native resources still require explicit cleanup.

## Indexing and iteration

An index is an `int`. Reads and writes require `0 <= index < array.length`.
An invalid index raises `IndexOutOfRangeException`.

```text
let scores = [10, 20, 30];
for i, score in scores {
    scores[i] = score + 1;
}
```

[`for ... in`](22-control-flow.md) visits indices in increasing order. The key
and ordinal both equal the index. Each iteration reads the current element,
so a write to a later index is visible when the loop reaches it.

## Copying elements

Reading a struct element into a variable copies its fields. Assigning a
struct to an element also copies it. A direct field write or a
[mutating method](06-structs.md#read-only-and-mutating-methods) on the
element updates the stored value.

```text
let points = [Vector2(1, 2)];
var copy = points[0];
copy.translate(10, 0);       // points[0].x is still 1
points[0].translate(3, 0);   // points[0].x is now 4
```

Reading a reference element copies the reference. Two elements can refer
to the same object. Replacing one element leaves the other unchanged.
A library operation that copies an array applies these same rules to each
element.

## Type identity

Arrays are invariant. Even if `Player` extends `Actor`, assigning `Player[]`
to `Actor[]` is an error. Otherwise a caller could store a different kind
of actor in the player array.

```text
let players: Player[] = [];
let saved: variant = players;
let match = saved is Player[];  // true
let other = saved is Actor[];   // false
```

An array stored in `object` or `variant` retains its identity and exact
element type. `Account?[]` allows null elements. `Account[]?` allows the
array reference itself to be null.

This specification covers one-dimensional arrays. Jagged arrays,
multidimensional arrays, slices and resizing remain
[deferred](27-deferred-features.md). Growable and keyed collections belong
to the [standard library proposal](../proposals/standard-library-design.md).

---

[Specification](00-language-design.md) · Previous [07. Enums](07-enums.md) · Next [08a. Map literals](08a-map-literals.md)
