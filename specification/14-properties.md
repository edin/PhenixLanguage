# 14. Properties

A property exposes a value through a getter and an optional setter. Read
and assign it using member syntax. Accessors can run code, allocate or throw.
A getter-only property can still return a reference to a mutable object.

See [indexers](14a-indexers.md) for properties with index parameters.

## Automatic properties

```text
class Account(public let id: int) {
    public property balance: int { get; private set; } = 100;
    public property active: bool { get; set; } = true;

    public fn debit(amount: int) {
        balance -= amount;
    }
}
```

In a concrete class or struct property, `get;` reads the backing field and
`set;` assigns the incoming value to it. Declare exactly one getter first,
then at most one setter. Write-only properties are invalid.

The getter has the property's visibility. The setter inherits it unless
explicitly restricted.

| Property visibility | Allowed narrower setter visibility |
| --- | --- |
| `public` | `internal`, `protected` or `private` |
| `internal` or `protected` | `private` |
| `private` | None |

The declaring type must permit the modifier. For example, structs cannot
declare a `protected` setter.

## Expression-bodied properties and getters

```text
struct Rectangle(var width: double, var height: double) {
    property area: double => width * height;
}
```

`property area: double => width * height;` is shorthand for a getter-only
property with `get => width * height;`. Both evaluate the expression on
every read. The result must be assignable to the property type.

```text
class Timer {
    var seconds: double = 0.0;

    public property minutes: double {
        get => seconds / 60.0;
        set {
            seconds = value * 60.0;
        }
    }
}
```

A getter may also use `get { return expression; }`. A custom setter uses
a block, returns `void` and receives an implicit parameter `value` of the
property type. It cannot redeclare `value`. Use a semicolon after an
expression body or initializer. A closing accessor block needs none.

## Backing storage

A concrete property has one implicit backing field of its declared type
if either accessor is automatic or a custom accessor uses `field`.
Both accessors share that storage. A computed property using only other
members needs no additional storage.

```text
class Player {
    public property health: int {
        get;
        private set {
            field = clamp(value, 0, 100);
        }
    } = 100;

    public property isAlive: bool => health > 0;

    public fn damage(amount: int) {
        health -= amount;
    }
}
```

An automatic getter can accompany a custom setter and vice versa.
Two custom accessors can also share `field`.

```text
public property label: string {
    get => field.trim();
    set;
} = "";
```

Inside an accessor, including an expression body, bare `field` denotes
the current property's storage. It is readable from either accessor and
writable in a setter. An accessor cannot redeclare it. Outside accessors,
`field` is an ordinary identifier. Use `self.field` for an instance member
literally named `field`. Reading the property by its own name invokes its getter.
Assigning it by name invokes its setter. Either can cause recursion.

Storage belongs to each instance, or to the declaring type for a
[static property](16-static-members.md). No other member can directly
access the implicit field.

## Initialization and assignment

A property initializer requires backing storage. It initializes the field
directly without calling the setter. Class instance and static properties
may have initializers. Struct instance properties cannot. The property type
is explicit. The [initializer expression](15-initialization.md#initializer-expressions)
cannot access `self` or refer implicitly to the current instance.

A getter-only automatic instance property may be initialized directly in
a constructor of the declaring type. This writes storage without dispatch. A custom getter alone never makes the property
assignable. Assigning a property with a setter invokes that setter.
A custom setter does not prove that required storage has been initialized.
If a field has no valid default and no permitted direct initialization,
the declaration is invalid. See [initialization](15-initialization.md#constructor-obligations).

For `item.count += 1`, evaluate `item` once, read the getter once and
call the setter once if the operation succeeds. A simple assignment skips
the getter. See [assignment rules](20-operators.md#assignment-compound-assignment-and-increment).

## Struct properties

Struct getters have read-only access to `self`. Setters are implicitly
[mutating](06-structs.md#read-only-and-mutating-methods) and require a writable
receiver. Neither accessor takes an explicit `mutating` modifier.

A property returning a struct produces a value. Both `item.position.x = 1`
and `item.position.translate(1, 2)` are errors. If the property has an
accessible setter, update a local copy and assign it back.

```text
var point = item.position;
point.translate(1, 2);
item.position = point;
```

## Virtual and abstract properties

```text
abstract class Shape {
    public abstract property area: double { get; }
    public virtual property description: string => "Shape";
}

class Rectangle(public let width: double, public let height: double)
    extends Shape {

    public override property area: double => width * height;
    public override property description: string => "Rectangle";
}
```

Class instance properties are non-virtual by default. A `virtual` property
supplies an implementation. An `abstract` property requires an abstract
class and declares accessors with semicolons only. It has no storage,
initializer or accessor bodies. Concrete subclasses must implement it.

Use `override property` to replace an inherited virtual property or implement
an abstract one. Match the name, exact type, visibility, accessors and
accessor visibility. A private property or private accessor cannot be
virtual or abstract. Struct and static properties cannot participate in
class overrides. A field cannot override a class property.

The runtime class selects the overriding accessors even through a base
reference. An override remains virtual. `base.description` directly reads
the accessible base implementation. A base setter works the same way.
An abstract accessor has no base body to call. Each concrete declaration
owns any backing field it introduces. An override cannot access another
declaration's backing field through `field`.

## Interface properties

```text
interface Named {
    property firstName: string { get; }
    property lastName: string { get; }

    property fullName: string => "${firstName} ${lastName}";
}

class User(public let firstName: string, public let lastName: string)
    implements Named {
}

let user = new User("Ada", "Lovelace");
let name = user.fullName;  // "Ada Lovelace"
```

A bodyless interface property declares required accessors. A public instance
field or property can satisfy it under the [field matching rules](13-interfaces.md#properties-and-fields).

A computed interface property provides a default implementation. It can
read interface members and call helpers. A computed setter can delegate
writes to other writable members. Supply a body for every accessor of a
computed interface property. An interface has no automatic storage, so
`field`, property initializers and mixed automatic/custom accessors are
invalid there.

Defaults are accessible through both the class and the interface. To replace
one, declare `public override property` with the matching type and accessors.
A field cannot replace a default body. Apply the [interface conflict
rules](13-interfaces.md#conflict-resolution) to matching properties.
Compatible bodyless requirements can share an implementation. Independent
declarations involving a default require an explicit class override.
Use `base<Named>.fullName` inside an override to read that interface's
default directly. The same syntax supports an implemented setter.

---

[Specification](00-language-design.md) · Previous [13. Interfaces](13-interfaces.md) · Next [14a. Indexers](14a-indexers.md)
