# 19a. Member references

`Owner::member` captures a declaration together with its metadata.
Resolve it at compile time using the same visibility rules as direct
access. Capturing a member never runs its getter or method.

```text
class User {
    public var age: int = 0;
    public property adult: bool => age >= 18;

    public static fn create(): User => new User();
    public fn isAdult(): bool => adult;
}

fn example(): bool {
    let factory = User::create;
    let user = factory();
    let age = User::age;
    age.set(user, 25);
    let years = age(user);             // 25
    let check = User::isAdult;
    return check(user);                // true
}
```

Core `Property<T, V>` is an immutable struct with no default value.
Core `Function<S>` is an immutable reference type. Only member capture
creates these descriptors. Copies retain the same target and metadata.
Access checks occur at capture. No raw field offsets or procedure indices
are part of the contract.

## Fields and properties

A readable instance field or named property of type `V` selected through
`T` gives `Property<T, V>`. The callable form `p(instance)` is exactly
`p.get(instance)`. It also converts implicitly to `fn(T): V`.

| Member | Contract |
| --- | --- |
| `name: string` | Declared member name |
| `owner: Type<T>` | Static owner selected on the left of `::` |
| `valueType: Type<V>` | Exact type including nullability |
| `canWrite: bool` | Whether this reference permits assignment |
| `get(instance: T): V` | Read the field or invoke the getter |
| `set(instance: T, value: V)` | Assign the field or invoke the setter |

Metadata properties are read-only. Capture write access only for a
writable field or accessible setter on a reference receiver. Read-only
fields, getter-only properties and inaccessible setters yield readable
references with `canWrite == false`. Calling `set` on such a reference
raises `InvalidOperationException`. Access is fixed at capture, so
passing a reference also passes its capabilities.

Struct receivers are copied. Their member references are read-only.
A getter returning a struct returns a copy. An ordinary reference result
still shares its object. Use normal virtual dispatch for accessors.

```text
fn read<T, V>(item: T, member: Property<T, V>): V => member(item);

let user = User::create();
let storedAge = read(user, User::age);     // int
let adult = User::adult;               // Property<User, bool>
let canEdit = adult.canWrite;          // false
```

## Static, bound and unbound methods

Core `Function<S>` holds method metadata and a callable of the exact
function type `S`. It exposes read-only `name: string`, `owner: Type`
and `returnType: Type`. The owner is the static lookup type. A `void`
method reports the Core `void` descriptor. Only function signatures
are valid arguments to `Function<S>`.

| Expression | Type or behavior |
| --- | --- |
| `User.create` | Ordinary `fn(): User` |
| `User::create` | `Function<fn(): User>` |
| `User.create()` | Direct static call |
| `User::create()` | Invoke `(User::create)()` |
| `user.isAdult` | Ordinary bound `fn(): bool` |
| `user::isAdult` | Bound `Function<fn(): bool>` |
| `User::isAdult` | Unbound `Function<fn(User): bool>` |
| `User::isAdult(user)` | Invoke with an explicit receiver |

A type qualifier selects a static or unbound method. An instance qualifier
selects a bound instance method. Evaluate the bound receiver once at capture
and retain it. Reassigning the original variable cannot redirect calls.
Unbound calls take the receiver first, followed by the declared parameters.
Both forms dispatch virtual calls using the actual receiver. Require a
non-null receiver. Bound struct methods and unbound mutating struct methods
are excluded. Unbound read-only struct methods take a copy.

```text
let build: fn(): User = User::create;
let predicate: fn(User): bool = User::isAdult;
let bound = user::isAdult;
let same = bound() == predicate(user);
```

`Function<S>` converts implicitly to `S`. Invocation follows
[function value rules](19-function-values-and-lambdas.md#function-types).
Supply all arguments positionally, including a variadic array as one
argument. Use a direct call for named arguments or defaults. Converting
to a plain callback drops metadata access through that binding.

## Resolution

Resolve `::` at postfix precedence before a following call. A type qualifier
can be module-qualified, fully specialized or a concrete type parameter.
A variable holding `Type<T>` is an ordinary value and does not redirect
lookup to `T`. Supply explicit method type arguments for generic methods.
An overloaded reference requires a unique exact expected signature, either
`Function<S>` or `S`. For immediate invocation of an overloaded group,
apply [call overload resolution](18-functions-and-calls.md#overloads) to the
positional callable signatures, including any explicit receiver. The
expected call result never selects the method.

The compiler rejects inaccessible members, unresolved overloads and
unsupported targets. Constructors, indexers, enum members, static data
and bound data references are excluded. Ordinary `.` access retains its
existing meaning. Only the owner type and signature determine generic
compatibility. Property comparisons can [build expressions](20-operators.md#expression-building)
without reading an instance.

---

[Specification](00-language-design.md) | Previous [19. Function values and lambdas](19-function-values-and-lambdas.md) | Next [20. Operators](20-operators.md)
