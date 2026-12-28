# 16. Static members

```text
class Settings {
  public const maxRetries: int = 8;
  public static let retryDelays: int[] = [1, 2, 4];
  public static var retryCount: int = 1;
  public static property title: string { get; set; } = "Arena";

  public static fn reset(): void {
    Settings.retryCount = 1;
  }
}
```

Classes and structs can declare static fields, methods and properties.
[Interfaces](13-interfaces.md#members) can declare static functions with
bodies and constants. They have no static fields or properties. Static
functions belong to their declaring interface and cannot be overridden.
A `static var` field can be reassigned. A `static let` field requires an
initializer and is read-only after initialization. For example, `retryDelays`
keeps the same array reference while its elements remain mutable.

Access static members through the declaring
type, not an instance or derived-name alias. Static methods/accessors have no self/
base and cannot be virtual/abstract/override or implement instance interfaces.
Ordinary visibility, overloads, defaults, names, and property restrictions apply.
Static [property backing fields](14-properties.md#backing-storage) need
an initializer or a valid default. Instance constructors cannot initialize
them. Computed static properties without storage need neither.

Each canonical generic specialization has separate static storage. Before first
non-constant static access, static method-group acquisition, or class construction,
initialize the base type, then declared static storage in source order. Struct user
constructor calls also trigger initialization; implicit value defaulting alone does not.

Non-defaultable static storage requires declaration initializers. Initializers may
allocate/call other code but cannot access self. Reentry to an initializing type,
including same-type helper/member access, raises InvalidOperationException.
Use constants or external helpers instead of observing partial static state.

Initialization completes once per type per session. Failure marks that type failed;
later access retains the failure/initialization trace instead of retrying side effects.
Reset discards session static state. Static references are GC roots. No static
constructor, thread-safety promise, or automatic resource disposal is introduced.

---

[Specification](00-language-design.md) · Previous [15. Initialization](15-initialization.md) · Next [17. Constants](17-constants.md)
