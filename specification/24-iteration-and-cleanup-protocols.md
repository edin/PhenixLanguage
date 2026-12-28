# 24. Iteration and cleanup protocols

These five public Core interfaces have fixed identities recognized by foreach/
using. They are ordinary nominal generic interfaces, not structural method patterns.

```text
public interface Disposable {
  fn dispose(): void;
}

public interface Enumerator<T> extends Disposable {
  fn moveNext(): bool;
  property current: T { get; }
}

public interface Enumerable<T> {
  fn getEnumerator(): Enumerator<T>;
}

public interface KeyedEnumerator<K, V> extends Enumerator<V> {
  property key: K { get; }
}

public interface KeyedEnumerable<K, V> extends Enumerable<V> {
  fn getKeyedEnumerator(): KeyedEnumerator<K, V>;
}
```

Factories return independent non-null cursors before the first element. The method `moveNext`
advances and returns availability; exhausted undisposed cursors keep returning false.
Reading current/key before successful advance or after exhaustion raises
InvalidOperationException. Accessors describe one position and do not advance it.
Dispose releases cursor-owned resources; using a disposed cursor raises
ObjectDisposedException. Idempotent dispose is recommended.

Value/index-value foreach forms use getEnumerator. Keyed forms use the distinct
getKeyedEnumerator factory, avoiding covariant-return/return-only overloads.
Read key then current once after successful advance. Generate fresh bindings;
T may itself be nullable.

After successful acquisition, wrap traversal in try/finally and call dispose once
on loop exit, including exhaustion, return, break, and exceptions. Failed acquisition
has nothing to dispose. Continue does not dispose early. Cleanup failure follows
finally replacement semantics.

Require a unique applicable protocol from the static collection type; no runtime
guessing of key support. User cursors are classes because struct interfaces remain
excluded. Arrays and [strings](09-strings.md#iteration) use indexed `foreach`
without allocating or disposing a cursor. Neither converts automatically to
an enumerable interface.

---

[Specification](00-language-design.md) · Previous [23. Exceptions](23-exceptions.md) · Next [25. Using](25-using.md)
