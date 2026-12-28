# 06. Structs

Struct members are [public by default](03-modules-imports-and-visibility.md#visibility).
The struct itself is module-only unless declared `public`.

```text
public struct Vector2(var x: float, var y: float) {
    fn lengthSquared(): float {
        return x * x + y * y;
    }

    mutating fn translate(dx: float, dy: float) {
        self.x += dx;
        self.y += dy;
    }
}

var position = Vector2(10, 20);
position.translate(5, 2);  // position is now (15, 22)
```

Structs are [value types](05-types-and-values.md). Assignment, ordinary
arguments and returns copy the fields. Reference fields still refer to the
same objects. Structs support fields, properties, methods, constructors and
generic parameters. They cannot inherit, implement interfaces or declare
protected, abstract or virtual members.

## Construction

Call a struct by its type name. `Vector2(10, 20)` and `new Vector2(10, 20)`
select the same constructor. Both support [named arguments](18-functions-and-calls.md#named-and-default-arguments).

```text
let a = Vector2(10, 20);
let b = Vector2(y: 20, x: 10);
let c = new Vector2(10, 20);
```

Apply ordinary name lookup first. When the target names a struct, consider
only its constructors. Qualify ambiguous names with a module or alias.
Classes still require `new`. Generic structs can infer type arguments from
[constructor arguments](10-generics.md#calls-and-construction).

## Primary constructors

A parameter list after the struct name and any type parameters declares
a public primary constructor, bounded by the struct's visibility.

```text
struct Pair<K, V>(let key: K, let value: V) {
}

struct Counter(var count: int = 1) {
    mutating fn increment() {
        count += 1;
    }
}

let score = Pair("score", 42);  // Pair<string, int>
var counter = Counter();        // count starts at 1
counter.increment();            // count is now 2
```

As in [classes](12-classes.md#primary-constructors), `let` declares a
read-only instance field and `var` declares a mutable one. Struct fields
default to public. An explicit field visibility modifier leaves the
constructor public. A plain parameter creates no field and cannot be
read by methods. Structs have no base call or instance initializers, so
use a traditional constructor when a parameter needs processing.

Initialize the declared fields in parameter order. A parameter default
supplies an omitted argument. It does not change the field's type default.
For example, each element of `new Counter[2]` starts with `count` equal to
zero because array default initialization skips constructors.

A struct primary constructor requires at least one parameter. It suppresses
the automatic memberwise constructor and cannot coexist with constructors
declared in the body. Additional instance storage must be defaultable and
cannot include an uninitialized `let` field. Structs still cannot use
`extends` or `implements`.

## Automatic memberwise constructors

When a struct declares no constructor, the compiler supplies one parameter
per declared instance field in declaration order. Each parameter has the
field's name and type. All are required, including `let` fields. The
constructor initializes each field directly from its argument.

```text
struct Size {
    let width: int;
    let height: int;
}

let page = Size(width: 800, height: 600);
```

- Static fields, constants, properties and hidden backing fields contribute
  no parameters. All implicit property storage must have a valid default.
- The constructor is as accessible as its least accessible field, bounded
  by the struct's visibility. A private field makes it private.
- With no instance fields, only the ordinary default construction rule
  applies. If a property requires explicit initialization, declare
  a constructor to initialize it.
- Declaring any instance constructor suppresses the generated constructor.

Field names and order form part of the generated signature. Declare an
explicit constructor to keep a public API independent of storage changes.

## Explicit constructors and defaults

Constructors declared in the struct body may overload and must have at least one parameter.
Parameters may have defaults. Mutable fields with valid defaults start
initialized. Each constructor must initialize [read-only fields](15-initialization.md#read-only-fields)
and any remaining required storage. Struct instance fields and properties
cannot declare initializers.

For `T()` and `new T()`, first resolve accessible constructors that accept
zero arguments, including those with all parameters optional. Ambiguity is
an error. If none applies, use recursive field defaults only when the struct
is defaultable. Default initialization of array elements never calls a
constructor. `new int()`, `new bool()` and corresponding primitive and enum
forms retain their ordinary defaults.

Primary and automatic memberwise construction can also produce
[constant structs](17-constants.md#constant-structs) when every stored
value is constant.

## Operators

Structs opt into [operator methods](20-operators.md#struct-operators).
A body defines a custom operation. A declaration such as `public operator ==;`
requests field-by-field equality. No equality is generated by default.

## Read-only and mutating methods

A struct instance method sees a read-only `self` by default. It may read
fields, call getters and invoke other read-only methods. Declare `mutating fn`
to write a field, invoke a setter or call another mutating method on `self`.
The same rules apply through nested value fields and implicit `self`.
A `let` field remains read-only even in a mutating method.

```text
let origin = Vector2(0, 0);
let distance = origin.lengthSquared();  // Valid
// origin.translate(1, 2);              // Error: read-only receiver

var moved = origin;
moved.translate(1, 2);                  // Only moved changes
```

A mutating call requires writable storage. Evaluate the receiver and any
index once. The method updates that location directly for the duration
of the call. If the receiver is read-only or temporary, reject the call
at compile time. Never silently mutate a copy.

| Receiver | Read-only method | Mutating method |
| --- | --- | --- |
| `var` local or ordinary parameter | Allowed | Allowed |
| Writable field or array element | Allowed | Allowed |
| `let` field, `let` local or `for ... in` binding | Allowed | Error |
| Struct returned by a property, constructor or function | Allowed | Error |

An ordinary parameter holds a local copy. Mutating it leaves the caller's
struct unchanged. A read-only receiver can still change objects reached
through reference fields. Read-only access does not guarantee purity.

Only struct instance methods accept `mutating`. It cannot distinguish
overloads. Constructors initialize fields directly. Struct property getters
are read-only and setters are implicitly mutating.

---

[Specification](00-language-design.md) · Previous [05b. Type expressions](05b-type-expressions.md) · Next [07. Enums](07-enums.md)
