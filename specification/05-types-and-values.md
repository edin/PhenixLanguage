# 05. Types and values

## Built-in types

| Type | Meaning |
| --- | --- |
| `byte` | Unsigned 8-bit integer |
| `int` | Signed 32-bit integer |
| `long` | Signed 64-bit integer |
| `float` | IEEE 754 binary32 |
| `double` | IEEE 754 binary64 |
| `bool` | True or false |
| `char` | UTF-16 code unit, 0 through 65535 |
| `string` | Immutable text reference |
| `object` | Any non-null reference |
| [`variant`](05a-variant.md) | A tagged value or null |
| `void` | No return value |

Each built-in type has one lowercase name. Numeric widths are fixed across
platforms. Width-based spellings have no special meaning in Phenix source.

Numbers, booleans, characters, enums, structs and `variant` are value types.
Classes, interfaces, arrays, strings, function types and `object` are
reference types. `void` cannot be stored.

## The object type

Use `object` to accept any reference while preserving its identity. Use
`object?` when null is also allowed. There is no conversion that wraps a
value type in a reference.

```text
var item: object = "Hello";
item = [1, 2, 3];
let optional: object? = null;

var invalid: object = 100;  // Compile-time error
var number: variant = 100;  // Valid
```

`object` is a reference type with no members of its own. Classes do not
inherit from it. Use a [type check or cast](11-conversions-and-type-checks.md#reference-conversions)
to access the underlying type's members.

[Type expressions](05b-type-expressions.md) produce Core type descriptors.
[Member references](19a-member-references.md) preserve static member types
and convert to matching callbacks.

## Copying values and references

A `variant` preserves the type of its contents. Copying one that holds a
reference shares the referenced object. See [`variant`](05a-variant.md) for
storage, type tests and checked extraction.

| Operation | Value type | Reference type |
| --- | --- | --- |
| Assignment/ordinary argument/return | Copies the value | Copies the reference |
| Parameter rebinding | Changes the local parameter | Changes the local reference |
| Member mutation | Changes the particular stored value | Changes the shared object |

Copying a struct copies its fields by their normal semantics. Reference fields
still share objects; copying is not deep cloning. No explicit ref/out/in parameter
mode is in this subset.

Managed objects, arrays, strings, and closure environments are garbage-collected,
including unreachable cycles. GC does not replace explicit release of native
resources. No collection timing or pause-free execution guarantee is made.

## Type notation and nullability

- `T[]` is an array; `T?` allows null.
- Types are non-null by default. The built-in `variant` can already hold
  `null`, so writing `variant?` is an error. Nullability violations are compile errors.
- Nullable values contain either a copied value or no value; nullable references
  contain a reference or null. Nullable value types do not become classes.
- `Account?[]` is an array of nullable accounts; `Account[]?` is a nullable array of
  non-null accounts. `Account?[]?` combines both.
- [Function types](19-function-values-and-lambdas.md#function-types) use
  `fn(ParameterTypes): ReturnType`. An omitted result means `void`. Group type syntax when
  needed: `(fn(int): int)?` is a nullable function, whereas `fn(int): int?`
  returns nullable int. `(fn(int): int)[]` is an array of function values.
- Named generic types use `Box<int>`. Generic arguments are invariant.
- Reject void variables/elements/arguments, void?, and repeated source nullable
  suffixes. Substituting an already nullable T into T? retains one nullable layer.

A non-nullable `T` converts to `T?`. Null converts to nullable types and `variant` but has no independently
inferable type. [Numeric widening](11-conversions-and-type-checks.md#nullable-numeric-widening)
also permits a nullable destination and preserves a missing value.

```text
var target: Account? = null;
let invalid = null; // Error: no inferred type
```

## Null flow and operators

The compiler tracks direct null/type checks on locals and parameters across branches,
early returns, and short-circuit logic. Reassignment or captured mutable storage
invalidates facts as appropriate. Repeated property/field/element reads are not
assumed stable; save a local snapshot before checking.

```text
fn debitIfPresent(account: Account?): void {
  if account == null {
    return;
  }
  account.debit(10);
}
```

`left ?? fallback` evaluates left once, evaluates fallback only for null, and
initially requires T? on the left and a value assignable to non-null T on the right.
It yields `T` and associates right-to-left. A
[throw expression](23-exceptions.md#throw-expressions) can replace the
fallback and leaves the result type `T`.

`receiver?.member` and `receiver?.method(...)` skip the access and call arguments
for null. A non-void result is nullable without double-wrapping; a void call is
a statement. [Conditional indexing and invocation](20-operators.md#conditional-access)
use `items?[index]` and `callback?.(args)`. Each nullable receiver needs
its own guard. Conditional access cannot be an assignment target.

[Nullable equality](20-operators.md#equality) follows the underlying
comparison when both values are present. Check or coalesce before
arithmetic or ordering. Use [`??=`](20-operators.md#assignment-compound-assignment-and-increment)
to fill an empty nullable location. There is no null-forgiving escape.

---

[Specification](00-language-design.md) · Previous [04. Variables and scope](04-variables-and-scope.md) · Next [05a. `variant`](05a-variant.md)
