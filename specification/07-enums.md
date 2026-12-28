# 07. Enums

An enum is a distinct, closed value type. Every value must be one of its
declared members.

```text
enum TaskState {
    Idle;
    Running;
    Paused;
}

let state = TaskState.Running;  // Type: TaskState
```

Declare at least one member. Each member has a unique name and ends with
a semicolon. The first member is the [default value](15-initialization.md).
For example, `new TaskState()` produces `TaskState.Idle`.

## Built-in properties

Every enum value has two public, read-only properties.

| Property | Type | Meaning | Example for `TaskState.Running` |
| --- | --- | --- | --- |
| `name` | `string` | Exact spelling of the member name | `"Running"` |
| `ordinal` | `int` | Zero-based position in declaration order | `1` |

Ordinals must fit in a signed 32-bit integer. Explicit ordinal assignments
and numeric aliases are invalid. Reordering members changes their ordinals.
Use metadata for stable external codes.

## Constructor-style metadata

Declare typed, read-only properties in parentheses after the enum name.
Supply their values in parentheses after each member name.

```text
public enum HttpStatus(code: int, description: string) {
    Ok(200, "Success");
    Created(201, "Created");
    NotFound(404, "Not found");
}

let status = HttpStatus.Ok;
let name = status.name;                // "Ok"
let index = status.ordinal;            // 0
let code = status.code;                // 200
let description = status.description;  // "Success"
```

The arguments describe a fixed member at declaration time. They must be
[compile-time constants](17-constants.md) assignable to the declared types.
A [constant enum value](17-constants.md#enum-metadata) exposes its name,
ordinal and metadata at compile time.
Calling `HttpStatus(200, "Success")` cannot create another member.

Metadata follows the usual [named and default argument rules](18-functions-and-calls.md#named-and-default-arguments).
Required parameters precede optional ones. Positional arguments precede
named arguments. A bare member and an empty argument list both use defaults.

```text
enum TokenKind(precedence: int = 0, text: string? = null) {
    Identifier;
    Number();
    Plus(90, "+");
    Multiply(text: "*", precedence: 100);
}

let token = TokenKind.Multiply;
let spelling = token.text;        // "*"
let priority = token.precedence;  // 100
```

Metadata names must be unique. The built-in names `name` and `ordinal`
cannot be redeclared. Missing required arguments, unknown names, duplicate
arguments and extra arguments are compile-time errors.

## Conversions

There is no implicit conversion in either direction between an enum and
`int`. An explicit cast uses the ordinal. It never looks up a metadata value.

```text
let index: int = cast(HttpStatus.Ok);     // 0
let status: HttpStatus = cast(2);         // HttpStatus.NotFound
let code: int = HttpStatus.Ok.code;       // 200

// Compile-time errors
let a: int = HttpStatus.Ok;
let b: HttpStatus = 0;
let c: HttpStatus = cast(200);            // No member at ordinal 200
```

An integer must be at least zero and less than the number of members.
An invalid constant cast is a compile-time error. An invalid runtime cast
throws `InvalidCastException`. Direct casts between enum types are invalid.
A [`variant`](05a-variant.md) preserves the enum type and member.

## Equality and matching

`==` and `!=` compare members of the same enum type. Different members
remain distinct even when all metadata values match. Comparing an enum
with an integer or another enum type is a compile-time error.

A [switch](22-control-flow.md#switch) matches by member identity.
[Switch expressions](22-control-flow.md#switch-expressions) must cover
every member or provide a default.
Arithmetic, ordering and bitwise operations are unavailable on enum values.
[Interpolation](21-interpolation-and-formatting.md) uses the member name
by default and the ordinal for decimal, hexadecimal or binary formats.

---

[Specification](00-language-design.md) · Previous [06. Structs](06-structs.md) · Next [08. Arrays](08-arrays.md)
