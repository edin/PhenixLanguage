# 13. Interfaces

An interface declares a contract and can provide shared behavior. A class
adopts it with `implements` or inherits it from a base class. Matching
members alone do not make a class an implementation.

```text
public interface Logger {
    const defaultLevel = "INFO";

    static fn console(): Logger {
        return new ConsoleLogger();
    }

    fn write(message: string);

    fn info(message: string) {
        write(format(Logger.defaultLevel, message));
    }

    private fn format(level: string, message: string): string {
        return "[${level}] ${message}";
    }
}

class ConsoleLogger implements Logger {
    public fn write(message: string) {
        print(message);
    }
}

let logger = Logger.console();
logger.info("Ready");              // Prints [INFO] Ready
new ConsoleLogger().info("Ready"); // Same behavior
```

## Members

Members are public by default. Explicit `public` is optional. Only functions
with bodies may be `private`. Interfaces have no fields, constructors,
instance initializers or static storage.

| Declaration | Meaning |
| --- | --- |
| `fn write(message: string);` | Required instance method |
| `fn info(message: string) { ... }` | Default instance method |
| `property name: string { get; }` | Required readable property |
| `property isEmpty: bool => count == 0;` | Computed default property |
| `const defaultLevel = "INFO";` | Compile-time constant |
| `static fn console(): Logger { ... }` | Function on the interface itself |
| `private fn format(...) { ... }` | Instance helper local to the interface |
| `private static fn normalize(...) { ... }` | Static helper local to the interface |

Access [constants](17-constants.md) and [static functions](16-static-members.md)
through the declaring interface, as in `Logger.defaultLevel` and
`Logger.console()`. Implementing classes and derived interfaces do not
inherit them. Static functions require bodies and have no `self`.

A private helper is accessible only inside its declaring interface. An
instance helper can use `self` and call public instance members. Helpers
cannot be overridden and never participate in interface conflicts.

## Required and default methods

An instance signature ending in a semicolon requires an implementation.
A public instance method with a body supplies a default. Neither needs
`abstract`, `virtual` or a separate default keyword.

A public class method can satisfy a required method directly or through
inheritance. Use `public fn` to implement a requirement and `public override fn`
to replace a default. When a class introduces an interface default that
conflicts with an inherited class method, it must override the method explicitly. If the
base class method is non-virtual, the conflict cannot be resolved by hiding
it.

A default is callable through both the interface and the implementing
class. Calls on `self` inside a default use the actual object's implementation.
For example, `Logger.info` calls `ConsoleLogger.write` for a console logger.
A class override applies through either reference. Interface conversion
preserves the object's identity.

A concrete class must satisfy every requirement. An abstract class may
leave requirements for its subclasses. Ordinary [visibility](03-modules-imports-and-visibility.md#visibility) and
[argument and overload rules](18-functions-and-calls.md#overloads) apply.

## Properties and fields

[Indexed properties](14a-indexers.md) require matching index parameters.
Only named property requirements can be satisfied by fields.

A bodyless interface property specifies the required accessors.
A public instance field or property of the same name and exact type can
satisfy it. This includes inherited members and fields declared by
[primary constructors](12-classes.md#primary-constructors).

```text
interface Named {
    property name: string { get; }

    fn greeting(): string {
        return "Hello ${name}";
    }
}

class Player(public let name: string) implements Named {
}

let player = new Player("Ada");
let message = player.greeting();  // "Hello Ada"
```

| Public implementation | `{ get; }` | `{ get; set; }` |
| --- | --- | --- |
| `let` field | Yes | No |
| `var` field | Yes | Yes |
| Property with public getter only | Yes | No |
| Property with public getter and restricted setter | Yes | No |
| Property with public getter and setter | Yes | Yes |

A reference typed as the interface exposes only the declared accessors.
A setter on the class does not make a getter-only interface writable.
Access through an interface property follows [property rules](14-properties.md),
even when a field supplies the storage.

A [computed interface property](14-properties.md#interface-properties)
supplies a default body without storage. It can use the interface's
required members. Classes inherit the default or replace it with
`public override property`. A field satisfies only a bodyless requirement.

## Inheritance and generics

An interface can extend multiple interfaces with `extends`. Inheritance
cycles are errors. Implementing a derived interface also implements each
of its ancestors. Generic interfaces follow the [generic rules](10-generics.md)
and are invariant.

```text
interface Readable<T> {
    fn read(): T;
}

interface Source<T> extends Readable<T>, Named {
}
```

A `Source<string>` can be used as a `Readable<string>` or a `Named`.
Struct conformance and [borrowed interface references](../proposals/borrowed-interfaces.md)
are proposed separately. The current draft permits only classes to
implement interfaces.

A derived interface may supply a default body for an inherited bodyless
method with the exact same signature and result. This fulfills the inherited
requirement through both interfaces. For example, [`Iterator<T>`](24-iteration-and-cleanup-protocols.md#core-interfaces)
supplies `Disposable.dispose()`. Independent declarations still follow the
conflict rules below.

## Conflict resolution

Apply the same conflict rules to [interface properties](14-properties.md#interface-properties).
Combine compatible bodyless requirements of the same name and type.
If any requires a setter, the implementation must provide one. Independent
matching declarations involving a computed default require an explicit
class property override. Different property types are incompatible.

Compare public instance methods after substituting generic arguments.
Methods with different parameter signatures follow ordinary overload rules.
Count the same declaration inherited through multiple paths only once.
For independent declarations with matching signatures and compatible
return types, apply these rules.

| Declarations | Class requirement |
| --- | --- |
| All methods are bodyless | One public implementation, declared or inherited |
| One default and one or more bodyless methods | Explicit `public override fn` in the class |
| Two or more defaults | Explicit `public override fn` in the class |

### Shared requirements

```text
interface Reader {
    fn close();
}

interface Writer {
    fn close();
}

interface Stream extends Reader, Writer {
}

class Resource {
    public fn close() {
        releaseResources();
    }
}

class Channel extends Resource implements Stream {
}
```

`Stream` inherits one `close` requirement. `Resource.close` satisfies it
for both interfaces. Without an inherited implementation, a concrete
`Channel` must supply one `public fn close()`.

### Conflicting defaults

A derived interface can carry a conflict forward. The class combining
the contracts must explicitly implement the method, even when only one
of the independent declarations supplies a body. The compiler never
selects a default by interface order. An override resolves the conflict
for all affected interfaces and is inherited by subclasses.

```text
interface Cached {
    fn refresh() {
        reloadCache();
    }
}

interface Remote {
    fn refresh() {
        fetchLatest();
    }
}

// Error without an explicit refresh implementation.
class Store implements Cached, Remote {
    public override fn refresh() {
        base<Remote>.refresh();
        base<Cached>.refresh();
    }
}
```

- Inside a resolving or overriding body, `base<Interface>.method(arguments)`
  invokes the named interface's accessible default directly on `self`.
  The interface must be an implemented or inherited interface that declares
  that default. A required method has no body to call. The programmer can
  call one default, combine several in a chosen order, or write a new body.
  Ordinary `base.method()` still refers to the base class.
- Different return types for the same signature are incompatible. A single
  implementation must meet all parameter, return and visibility requirements.
  A conflict diagnostic identifies the signature and the declaring interfaces.
- Reaching the same declaration through two inheritance paths counts once.
  For example, if two parents inherit `Named.greeting` unchanged, there is
  only one body. Two independently declared bodies conflict even if their
  source text is identical.

---

[Specification](00-language-design.md) · Previous [12. Classes](12-classes.md) · Next [14. Properties](14-properties.md)
