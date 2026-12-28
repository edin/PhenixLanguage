# 24. Iteration and cleanup protocols

A [collection loop](22-control-flow.md#collection-iteration) can traverse
a built-in source, a concrete type with matching members or a Core interface.
The compiler selects the protocol from the static type before execution.

## Core interfaces

```text
public interface Disposable {
    fn dispose();
}

public interface Iterator<T> extends Disposable {
    fn moveNext(): bool;
    property current: T { get; }

    fn dispose() {}
}

public interface Iterable<T> {
    fn iterator(): Iterator<T>;
}

public interface KeyedIterator<K, V> extends Iterator<V> {
    property key: K { get; }
}

public interface KeyedIterable<K, V> extends Iterable<V> {
    fn keyedIterator(): KeyedIterator<K, V>;

    fn iterator(): Iterator<V> => keyedIterator();
}
```

These five Core declarations have fixed identities. An API accepting
`Iterable<T>` requires an ordinary interface conversion. A collection
implementing `KeyedIterable<K, V>` only needs to provide `keyedIterator()`.
The inherited value loop calls the same factory through the default
`iterator()` and reads values without reading keys.

The empty `dispose()` default belongs to `Iterator<T>`. Resource-owning
classes replace it with `public override fn dispose()`. The base
`Disposable` interface still requires an implementation.

## Concrete iteration patterns

A public instance method `iterator()` can return a concrete iterator,
including a struct. The iterator needs the following public instance
members. Types `T` and `K` come from the declared member types.

| Member | Requirement |
| --- | --- |
| `fn moveNext(): bool` | Required for every traversal |
| `current: T` | Readable property or field |
| `key: K` | Readable property or field for keyed traversal |
| `fn dispose(): void` | Optional cleanup |

A single factory can support both value and keyed loops.

```text
struct Scores(let values: int[]) {
    fn iterator(): ScoreIterator => ScoreIterator(values, -1);
}

struct ScoreIterator(private let values: int[], private var index: int) {
    mutating fn moveNext(): bool {
        if index < values.length {
            index++;
        }
        return index < values.length;
    }

    property key: int =>
        index >= 0 && index < values.length
            ? index
            : throw new InvalidOperationException("No current score");

    property current: int => values[key];
}

let scores = Scores([12, 30]);
for score in scores {
    log("${score}");
}
for key => score in scores {
    log("${key}: ${score}");
}
```

Keep the factory result in one writable local for the entire loop.
A struct iterator can declare `mutating fn moveNext()` or `mutating fn dispose()`.
Advance, read and clean up the same local. No interface conversion, boxing
or heap allocation for the iterator is required. The collection factory
must be callable on a read-only receiver. Matching a pattern creates no
implicit conversion to `Iterable<T>`, `Iterator<T>` or `Disposable`.

## Protocol selection

Resolve each [generic specialization](10-generics.md#checking-concrete-operations)
using its concrete types. The optional ordinal never changes factory selection.

1. Use built-in traversal for arrays, strings and integer ranges. Arrays
   and strings provide indexed keys. Ranges accept one binding only.
   None acquires an iterator or gains an interface conversion.
2. For a concrete class or struct, try a matching public `iterator()`.
   For a keyed loop, prefer a matching `keyedIterator()`, then try
   `iterator()` with a readable `key`. Inspect the declared result type
   without executing either factory.
3. Otherwise require a unique applicable Core interface. Value loops call
   `Iterable<T>.iterator()`. Keyed loops call `KeyedIterable<K, V>.keyedIterator()`.
   A value-only interface cannot recover a hidden key at runtime.
4. Missing support or ambiguity at the selected priority is a compile-time
   error. A failing call never retries a different factory.

Pattern methods are public, non-generic instance methods with exactly
zero parameters. Factories must return a non-nullable iterator type.
Require the exact result types above for advancement and disposal.
If a public zero-parameter instance `dispose()` exists with an incompatible
result, report an error. No runtime member search occurs.

## Traversal and cleanup

Evaluate the source once and acquire one independent iterator per loop,
initially before its first element. After acquisition, protect the entire
traversal, including the first advance, with [finally](23-exceptions.md#unwinding-and-finally)
when cleanup is present.

- `moveNext()` advances once. On success, read `key` once if requested,
  then `current` once. Neither access advances. Create fresh read-only
  loop bindings. A null element is a value and does not end traversal.
- After exhaustion, further advances return `false` until disposal.
  Reading either member before the first success or after exhaustion is
  invalid. Core iterators raise `InvalidOperationException`. The generated
  loop never reads a concrete pattern member outside a successful step.
- `continue` advances the same iterator. Exhaustion, `break`, `return` and
  guest exceptions, including failures during advancement or member reads,
  trigger exactly one generated `dispose()` call when available. Failed
  acquisition leaves no iterator to dispose.
- Default disposal does nothing. An iterator owning resources releases
  them and rejects subsequent advancement or element access with
  `ObjectDisposedException`. Repeated disposal should be harmless.
  Cleanup failures follow ordinary exception replacement rules.
  [Host termination](23-exceptions.md#guest-exceptions-and-host-controls)
  may skip guest cleanup.

An iterator may omit cleanup. Explicit [`using`](25-using.md#disposal-pattern)
requires either `Disposable` or a matching `dispose()` method.

---

[Specification](00-language-design.md) · Previous [23. Exceptions](23-exceptions.md) · Next [25. Using and defer](25-using.md)
