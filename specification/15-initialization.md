# 15. Initialization

## Initializer expressions

Class instance fields and properties with backing storage can have
declaration initializers. Each expression runs once per new instance in
declaration order. Expressions can use literals, arithmetic, constants,
function calls, object construction and primary constructor parameters.

```text
class Users(prefix: string) {
    public let id = new Column<int>();
    public let name = new Column<string>();
    public var tableName = prefix + "users";
    public property created: DateTime { get; } = DateTime.now();
}
```

Each `Users` instance creates its own columns. A property initializer
writes directly to [backing storage](14-properties.md#backing-storage)
without invoking a setter. A computed getter runs when the property is
read and follows the ordinary accessor rules.

Struct instance fields and properties cannot declare initializers.
[Module and static initializers](16-static-members.md#compiler-generated-module-initializers)
run during execution instance startup. They cannot access `self` or
instance constructor parameters.

## Field type inference

A `let` or `var` field may omit its type when its declaration initializer
has an independently inferable type. This also applies to static fields and module variables.
The inferred type is fixed and follows the same visibility and assignment
rules as an explicit type.

```text
class Settings {
    var retries = 3;                       // int
    let delays = [1, 2, 4];                // int[]
    var timeout: int? = null;
    let names: string[] = [];
}
```

An untyped `null`, an empty array literal, a [map literal](08a-map-literals.md) or a contextual `cast(value)`
cannot supply a field type. A field without a declaration initializer
requires an explicit type, even when a constructor assigns it. Property
types and primary constructor parameter types remain explicit.

## Access during initialization

An initializer cannot read, call, pass or capture `self`, explicitly or
implicitly. This includes `base` and access to any instance member of the
object under construction, even one initialized earlier. A lambda in an
initializer cannot capture the instance for later use.

```text
class User(public let name: string) {
    let label = name.trim();             // Reads the parameter
    let count = 10;
    let doubled = count * 2;             // Error: implicit instance access
    let copy = self.name;                // Error: explicit instance access
    let column = new Column<int>(self);  // Error: passes the instance
}
```

A primary constructor parameter denotes the argument in these expressions,
even when it also declares a field. Calling a method on a supplied argument
or another independently available object is allowed. Parameters of a
traditional constructor are local to that constructor and unavailable in
declaration initializers.

## Compiler-generated initializers

The compiler generates initialization code for each class's own declared
storage. It runs once for each construction of that class, including when
the class is a base of the requested type.

1. Complete base construction, if applicable.
2. Store primary constructor field arguments in parameter order.
3. Evaluate each explicit field and property initializer in source order
   and store its result before evaluating the next expression.
4. Execute the selected traditional constructor body, if present.

Steps 2 and 3 form the generated instance initializer. The compiler may
inline these steps or place them in a hidden procedure. Source code cannot
name, call or override it. Only the generated stores have direct access to
the destination instance during these steps. The expressions obey the same
access restrictions in either implementation.

An exception stops construction immediately. Later initializers and the
remaining constructor body do not run. Earlier side effects remain and
the caller receives no instance. See [class construction](12-classes.md#initialization-order).

## Defaults

| Type | Implicit field/array-element default |
| --- | --- |
| Numeric | Zero |
| bool | false |
| char | U+0000 |
| Enum | First declared [member](07-enums.md) (ordinal zero) |
| T? | null |
| [`variant`](05a-variant.md) | null |
| Struct | Recursive defaults only when every field is defaultable |
| Core `Property<T, V>` and `Condition<T>` | No default |
| Non-null reference, including `object` | No default |

Zeroed storage alone is not a valid source-level non-null reference.
Struct defaultability includes every [property backing field](14-properties.md#backing-storage).
Computed properties without storage add no initialization obligations. Neither explicit nor [memberwise constructors](06-structs.md#automatic-memberwise-constructors)
affect defaultability.

## Primary constructor fields

A primary constructor initializes each `let` or `var` field parameter
exactly once from its argument. This satisfies the field's initialization
obligation. A parameter default applies only to a constructor call.
Class initializers may read primary constructor parameters.
See [class initialization order](12-classes.md#initialization-order) and
[struct primary constructors](06-structs.md#primary-constructors).

## Read-only fields

A class can initialize an instance `let` field at its declaration. Otherwise,
every constructor of the declaring class or struct must initialize the field
exactly once on each normally completing path, even when its type has a default.
In a constructor body, use a direct assignment to the field on `self`. Reading it before initialization
or assigning it again is an error. Derived constructors cannot initialize inherited
`let` fields.

Struct instance fields have no declaration initializers. When a struct is
implicitly default-initialized without running a constructor, its `let` fields
receive their type defaults and are then read-only. This requires a defaultable
struct. A `static let` always requires a declaration initializer.

## Constructor obligations

Mutable fields and property storage without initializers receive a valid
type default when available. Otherwise every normally completing constructor
path, including an early `return;`, must establish a value. The base class
must satisfy its own obligations before derived initialization begins.

Direct field initialization, property initializers, automatic setter writes
and permitted constructor writes to automatic getter-only properties count.
Custom setters and helper calls cannot establish definite initialization.

In a constructor body, direct assignments such as `self.name = name;` are
allowed. Before required initialization completes, reject reads of uninitialized
members, calls to instance methods or custom accessors on `self`, and any
publication of `self`. Virtual and interface dispatch on `self` remains
forbidden throughout construction.

---

[Specification](00-language-design.md) · Previous [14a. Indexers](14a-indexers.md) · Next [16. Static members](16-static-members.md)
