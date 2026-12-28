# 12. Classes

Class members are [private by default](03-modules-imports-and-visibility.md#visibility).
Use `public` on the class itself to expose it to other modules. Construct
instances with `new`. Assignment copies a reference to the same instance.

## Primary constructors

A parameter list after the class name and any type parameters declares
a primary constructor.

```text
class Player(public let name: string, var health: int = 100) {
    public fn damage(amount: int) {
        health -= amount;
    }
}

let player = new Player("Edin");
let other = new Player(name: "Ada", health: 80);
```

The constructor is public within the visibility of the class. A visibility
modifier on a parameter applies only to the field it declares.

| Parameter | Effect |
| --- | --- |
| `name: string` | Initialization parameter only |
| `let name: string` | Private read-only field |
| `var health: int` | Private mutable field |
| `public let id: int` | Public read-only field |

A `let` or `var` parameter declares an ordinary instance field with the same
name and type. It follows the usual field visibility and naming rules.
Declaring the same field again is an error. A plain parameter cannot have
a visibility modifier and never creates hidden instance storage.

Primary constructor parameters are in scope in base arguments and
[instance initializers](15-initialization.md#access-during-initialization). In those expressions a parameter name denotes
the supplied value. After initialization, only declared members are
available to instance methods.

```text
class Label(text: string) {
    public let caption: string = text;
}

class Box<T>(public var value: T) {
}

let box = new Box(42);  // Box<int>
```

Primary constructors support [named and default arguments](18-functions-and-calls.md#named-and-default-arguments)
and [generic inference](10-generics.md#calls-and-construction). A class
with a primary constructor cannot also declare a `constructor` in its body.
Use the traditional form for overloads, restricted constructor visibility
or initialization that needs statements.

## Inheritance and interfaces

```text
class Entity(public let id: int) {
}

interface Named {
    fn displayName(): string;
}

class Character(id: int, public let name: string)
    extends Entity(id) implements Named {

    public fn displayName(): string {
        return name;
    }
}

let hero = new Character(7, "Ada");
let number = hero.id;  // 7, inherited from Entity
```

A class may name one base class with `extends` and implement multiple
comma-separated interfaces using `implements`. When both appear, `extends`
comes first. Inheritance cycles are invalid.

With a primary constructor, supply base arguments in `extends Base(arguments)`.
The example forwards `id` without declaring a second field. Omitting the
argument list calls the base constructor with no supplied arguments.
Normal access, overload, named argument and default argument rules apply.
Base arguments cannot access `self` or members of the instance under construction. Interfaces never
take constructor arguments.

## Methods and dispatch

```text
interface Debitable {
  property balance: int { get; }
  fn debit(amount: int): void;
}

abstract class RecordBase {
  public virtual fn update(rate: float): void {
  }
  public abstract fn reset(): void;
}

class Account extends RecordBase implements Debitable {
  public property balance: int { get; private set; } = 100;

  public fn debit(amount: int): void {
    self.balance -= amount;
  }
  public override fn update(rate: float): void {
    base.update(rate);
  }
  public override fn reset(): void {
    self.balance = 100;
  }
}
```

Ordinary methods are non-virtual. Virtual methods admit exact-signature overrides
marked override; no return covariance or implicit hiding. Abstract methods have
semicolon signatures, require an abstract class, and are implicitly virtual.
Concrete classes satisfy every inherited abstract method and interface
requirement. A class may use an [interface default](13-interfaces.md#required-and-default-methods)
or replace it with `public override fn`. A matching class method can satisfy
a bodyless requirement without `override` unless it also overrides a base
class method. [Conflicts](13-interfaces.md#conflict-resolution) require an
explicit resolution.

Self denotes the current object. `base.method(...)` selects the accessible base class body
without redispatch; base is not a value. Derived-to-base/interface upcasts preserve
identity. Static type determines visible members; runtime class determines virtual/
interface dispatch.

[Virtual and abstract properties](14-properties.md#virtual-and-abstract-properties)
use the same runtime dispatch rules. A property override must preserve the
inherited accessor contract.

## Class constructors

```text
class NamedItem {
  public property name: string { get; }
  public constructor(name: string) {
    self.name = name;
  }
}

class NamedAccount extends NamedItem {
  public constructor(name: string): base(name) {
  }
}
```

A class without a primary constructor may declare overloaded constructors
in its body. They have no name or return type. Supply base arguments with
`: base(arguments)` on each constructor. An argument list in `extends`
requires a primary constructor. Omitting the base initializer calls `base()`.
The same restrictions on base arguments apply to both forms.
A root class cannot specify a base initializer.

Constructors are never inherited or virtual. Delegation to another
constructor of the same class is deferred. If neither form is declared,
the compiler supplies a public parameterless constructor only when base
access and all [initialization obligations](15-initialization.md#constructor-obligations)
permit it.

## Initialization order

After argument evaluation and type initialization, perform these steps
for each class in the construction chain.

1. Evaluate base arguments in source order and complete base construction.
2. Initialize fields declared by primary constructor parameters in parameter order.
3. Run this class's field and property initializers in source order.
4. Run the traditional constructor body, if present.

The [compiler-generated initializer](15-initialization.md#compiler-generated-initializers)
performs steps 2 and 3. Each argument is evaluated once. If a step throws, construction stops and
produces no usable result. No implicit destructor or finalizer runs.

---

[Specification](00-language-design.md) · Previous [11. Conversions and type checks](11-conversions-and-type-checks.md) · Next [13. Interfaces](13-interfaces.md)
