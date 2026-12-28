# 05b. Type expressions

A type name in a value position denotes the type itself. The expression
`User` has type `Type<User>`. Use `Type` when the represented type can vary.

```text
let controller = UserController;              // Type<UserController>
let exact: Type<UserController> = controller;
let any: Type = controller;
let number = int;                             // Type<int>
let box = Box<User>;                          // Type<Box<User>>
```

Reading a type expression creates no instance and calls no constructor.
`User.create()` remains a static call, `new User()` constructs an instance
and `User::create` captures a [member reference](19a-member-references.md).
Access metadata through a value binding such as `controller.name`.
`User.name` always looks for a static member on `User`.

## Identity and metadata

Core supplies immutable, non-constructible reference types `Type` and
`Type<T>`. These two Core declarations share a name by special rule.
`Type<T>` converts implicitly to `Type` and is invariant in `T`.
The conversion preserves the represented type. It does not convert an
instance of `T` into metadata. A plain `Type` cannot stand in for a type
argument, a declaration type or a constructor name.

| Read-only member on `Type` | Meaning |
| --- | --- |
| `name: string` | Unqualified declaration name for a named type |
| `moduleName: string` | Declaring module, independent of import aliases |
| `isClass: bool` | True for a class declaration |

For built-ins use their language spelling and module `Core`. Constructed
generic types use their declaration name without arguments. For array,
nullable and function types use the corresponding source type spelling
with qualified named components and an empty module name. Display text
never determines identity.

Within one execution instance, two descriptors compare equal exactly when
they represent the same Phenix type. Compare different `Type<T>` specializations
through `Type`. Module aliases preserve identity. Generic arguments, element
types, nullability and function signatures participate in identity even
when storage layouts or executable code are shared.

## Generic use

```text
fn typeOf<T>(): Type<T> => T;
fn typeName<T>(descriptor: Type<T>) => descriptor.name;

let name = typeName(User);             // T is User
let scores = typeOf<int[]>();
let optional = typeOf<User?>();
let callback = typeOf<fn(int): bool>();
```

A type parameter in a value position denotes its concrete type after
specialization. Ordinary [generic inference](10-generics.md#type-inference)
matches `Type<T>` against the descriptor's static type. An argument already
widened to `Type` supplies no candidate for `T`.

Bare type expressions accept visible named types, fully applied generic
names and type parameters. Use a generic helper as above for compound
type syntax. Open generic names, module names and `void` are invalid as
standalone values. A method returning `void` can still describe its result
through the untyped `Type` metadata API.

Type expressions and member references require no runtime name search.
They are outside the [constant expression](17-constants.md) subset.
No public layout, numeric type ID or identity across reloads is implied.

---

[Specification](00-language-design.md) | Previous [05a. `variant`](05a-variant.md) | Next [06. Structs](06-structs.md)
