# 17. Constants

A `const` declaration requires an initializer that the compiler can evaluate
without executing user code. Omit the type when the expression determines it.

```text
const ticksPerSecond = 60;
const secondsPerMinute = 60;
const ticksPerMinute: int = ticksPerSecond * secondsPerMinute;
```

Constants can belong to a module, class, struct, interface or local scope.
Type members are implicitly static. Writing `static const` is an error.
[Interface constants](13-interfaces.md#members) are public and accessed
through their declaring interface.

## Constant expressions

A constant can hold a number, `bool`, `char`, a string, an enum member,
a typed null or an eligible struct. A bare `null` needs a nullable target.
Array and map literals, class instances, function values, type and member references and `variant`
payloads are excluded. Use `let` for values computed at runtime.

Allowed expressions include literals, references to constants and enum
members, grouping, built-in unary and binary operators on constant operands,
[conditional expressions](20-operators.md#conditional-expression) with a
constant condition and two constant branches,
and the string, enum and struct operations below. Numeric, character and
enum casts support [both cast forms](11-conversions-and-type-checks.md#explicit-casts).

Use ordinary typing, evaluation order, short-circuiting and checked arithmetic.
A named constant keeps its type. For example, `const n = 10;` makes `n` an
`int`. Assigning `n` to a `byte` requires a cast even though the literal
`10` fits directly.

A required constant expression that fails evaluation is a compile-time
error. Examples include integer division by zero, `cast<byte>(256)` and
an invalid enum ordinal. Only the selected conditional branch is evaluated.
Calls to functions, accessors or struct operators (including derived ones), assignments and
reads of runtime bindings are excluded, even when their result looks
predictable.

## Strings

```text
const major = 1;
const minor = 5;
const version = "${major}.${minor:D2}";  // "1.05"
const title = "Phenix " + version;      // "Phenix 1.05"
const size = title.length;             // 11
const first = title[0];                // 'P'
```

[Interpolation](21-interpolation-and-formatting.md) is constant when every
embedded expression is constant and its type and format are supported by
the built-in formatter. Apply the same alignment, formatting and null
rules as at runtime, including inside nested interpolated literals.
Custom formatting and explicit `toString` calls are excluded.

For a constant string, `length` and indexing with a constant `int` use
[UTF-16 code units](09-strings.md#length-and-indexing). An out-of-range
index in a required constant expression is a compile-time error.

## Enum metadata

For a constant enum value, `name`, `ordinal` and declared
[metadata](07-enums.md#constructor-style-metadata) are constant expressions.
The declared metadata type determines the result type.

```text
enum HttpStatus(code: int, description: string) {
    Ok(200, "Success");
    NotFound(404, "Not found");
}

const status = HttpStatus.NotFound;
const index = status.ordinal;                     // 1
const memberName = status.name;                   // "NotFound"
const message = "${status.code} ${status.description}";  // "404 Not found"
```

## Constant structs

```text
struct Vector2(var x: float, var y: float) {
    public const zero = Vector2(0, 0);
    public const up = Vector2(0, 1);
}

const vertical = Vector2.up.y;  // 1
var position = Vector2.zero;
position.x = 10;                // Vector2.zero.x remains 0
```

A struct construction is constant when all of the following hold.

- The selected constructor is a [primary](06-structs.md#primary-constructors)
  or [automatic memberwise](06-structs.md#automatic-memberwise-constructors)
  constructor. Both `T(...)` and `new T(...)` follow the same rule.
- All arguments, including omitted defaults, are constant expressions.
- Every stored field, including implicit property storage, receives an
  eligible constant value from an argument or a valid type default.
  Apply this rule recursively to nested structs. Static members do not
  contribute to the stored value.

A constructor with a user-written body is ineligible. Reading an accessible
field of a constant struct is allowed. Property access would invoke an
accessor and is excluded. The constant itself cannot be mutated or used
as a receiver for a mutating method. Copying it to a `var` produces an
ordinary writable value, subject to the field's own mutability.

## Forward references and dependencies

```text
const secondsPerDay = hoursPerDay * secondsPerHour;
const secondsPerHour = 60 * 60;
const hoursPerDay = 24;
```

Resolve module and type constants in dependency order, including across
files in the same module. A reference may precede the declaration it uses.
Normal imports and visibility still apply. Local constants follow ordinary
[lexical scope](04-variables-and-scope.md#scope) and become visible after
their declaration.

Reject direct and indirect dependency cycles, including those through
interpolation, enum metadata and struct construction. Report the dependency
chain, for example `a -> b -> a`.

Constants require no [module initializer](16-static-members.md#compiler-generated-module-initializers).
Exported values are compiled into their consumers. When a value changes,
re-evaluate dependent constants and recompile affected callers.

---

[Specification](00-language-design.md) · Previous [16. Static members](16-static-members.md) · Next [18. Functions and calls](18-functions-and-calls.md)
