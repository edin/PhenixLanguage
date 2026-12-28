# 20. Operators

Operator symbols and precedence are fixed. Structs can supply
[operator methods](#struct-operators) for selected symbols. Assignments and increments are statements, not
expressions yielding values.

| Operator | Meaning |
| --- | --- |
| Unary +, - | Numeric; byte promotes to int |
| +, -, *, / | Numeric, or string/string + |
| % | Numeric remainder |
| <, <=, >, >= | Numeric promotion or same-type char code-unit ordering |
| ==, != | Numeric, bool, char, string, same enum, compatible reference identity, struct equality, nullable equality |
| ! | Bool negation |
| &&, \|\| | Short-circuit bool |
| &, \|, ^ | Integer bitwise or eager bool |
| ~ | Integer complement |
| <<, >> | Integer shifts; right operand int |
| is, as | [Type tests, bindings and safe extraction](11-conversions-and-type-checks.md#type-tests-and-safe-extraction) for references and `variant` |
| `?.`, `?[]`, `?.()` | Conditional access, indexing and invocation |
| `??` | Null coalescing |
| `? :` | Conditional expression |

## Numeric and bitwise operations

For binary numeric arithmetic/comparison, choose double, else float, else long,
else int. Byte arithmetic produces int. Built-in comparisons yield `bool`. Destination
types do not change a completed expression:

```text
let result: double = 5 / 2; // Integer 2, then converted to double
```

Use a floating operand to obtain 2.5.

Integer arithmetic +, -, *, negation, and division are checked; overflow raises
OverflowException. Integer division/remainder by zero raises DivideByZeroException.
Minimum signed divided by -1 overflows; its remainder by -1 is zero. Division
truncates toward zero; nonzero remainder has the dividend's sign.

Floating arithmetic follows IEEE 754. NaN is unequal to every value and ordered
comparisons with NaN are false. Signed zeros compare equal.

Floating `%` uses the promoted floating type. For finite operands and a
nonzero divisor, compute the remainder using the exact quotient truncated
toward zero. The result has the dividend's sign, including zero. A zero
divisor, infinite dividend or NaN operand produces NaN. A finite dividend
with an infinite divisor returns the dividend.

```text
let a = 7.5 % 3;    // 1.5
let b = -7.5 % 3;   // -1.5
let c = 7.5 % 0.0;  // NaN
```

Integer bitwise promotion chooses long if present, otherwise int. Shifts promote
left byte to int, mask int counts to five bits/long counts to six, use signed
right shift, and discard left-shifted-out bits without arithmetic overflow.
Bool bitwise forms evaluate both operands; they never mix bool with numbers.

## Equality

Classes, interfaces and same-type arrays compare by reference identity.
[Strings](09-strings.md#equality) compare by content. Struct value equality requires an
accessible same-type `operator ==` returning `bool`. Function values allow only null tests.

For boolean equality, either or both operands may be nullable when their
underlying types support the comparison. Evaluate both operands once,
left to right. Two nulls compare equal and exactly one null compares
unequal. Otherwise compare the underlying values using ordinary rules,
including numeric promotion. Null tests never invoke a struct operator.
`!=` negates the equality result. [`variant`](05a-variant.md)
still requires extraction before payload comparison. Nullable arithmetic remains unsupported.

```text
let a: int? = 10;
let b: int? = null;
let same = a == 10;    // true
let different = a != b; // true
```

## Struct operators

Operators are read-only instance methods on the left operand. They follow
ordinary struct visibility rules. A declaration ending in `;` requests
derivation. A method body supplies the implementation.

```text
struct Vector2(let x: double, let y: double) {
    public operator +;
    public operator -;
    public operator *(double);
    public operator /(double);
    public operator ==;

    public operator *(other: Vector2): double {
        return x * other.x + y * other.y;
    }

    public operator -() => Vector2(-x, -y);
}

let a = Vector2(2.0, 3.0);
let b = Vector2(4.0, 5.0);
let scaled = (a + b) * 2.0;  // Vector2(12.0, 16.0)
let dot = a * b;             // 23.0
let different = a != b;      // true
```

### Derived operators

Only these declarations can omit the body. Here `S` is the declaring
struct and `N` is the shared numeric field type.

| Declaration | Right operand | Result | Operation |
| --- | --- | --- | --- |
| `operator +;` | `S` | `S` | Add matching fields |
| `operator -;` | `S` | `S` | Subtract matching fields |
| `operator *(N);` | `N` | `S` | Multiply each field by the scalar |
| `operator /(N);` | `N` | `S` | Divide each field by the scalar |
| `operator ==;` | `S` | `bool` | All matching fields compare equal |

Derivation requires at least one instance field. Include all instance
fields, including private and primary-constructor fields. Ignore static
members and computed properties. Reject derivation if a property has
backing storage, so hidden state cannot be skipped.

Arithmetic requires every field to have the same type, one of `int`,
`long`, `float` or `double`. The scalar type must match it exactly.
Evaluate the scalar once. Apply the built-in operation in declaration
order with ordinary overflow and division rules. Construct a fresh value
from the results without running constructors or initializers. Use a
custom body when construction must enforce an invariant.

Equality allows mixed field types. Each field must support boolean equality
against its own type. Compare in declaration order and stop at the first
unequal pair. Reference fields use their usual equality rules. Deriving
equality supplies no hashing operation. Invalid derivations are compile
errors, checked for each concrete generic instantiation.

### Custom operators

Use `operator symbol(parameters)` with a block or expression body and
the usual [result rules](18-functions-and-calls.md#function-bodies-and-return-types).
Unary `+`, `-` and `~` take no parameters. Binary `+`, `-`, `*`,
`/`, `%`, `&`, `|`, `^`, `<<`, `>>`, `<`, `<=`, `>`, `>=`, `==` and `!=` take
one required, explicitly typed parameter. Every operator must return
a value. Custom comparisons may return a non-boolean result.

A boolean `==` takes the declaring struct as its right operand and
automatically supplies `!=` by negation. For a non-boolean `==`, the
right operand may have another type. Declare a matching `!=` explicitly
with the same parameter and result types. Neither qualifies as value
equality for derivation, nullable lifting or hashing. Return type alone
cannot distinguish operators. No other symbols or generic operator
methods can be declared.

Evaluate operands once in source order. Select among accessible methods
on the left struct by symbol, arity and ordinary
[overload resolution](18-functions-and-calls.md#overloads). Derived and
custom methods participate equally. Duplicate signatures are errors.
The compiler never swaps operands, so `a * 2.0` does not enable `2.0 * a`.
Compound assignments reuse the binary operation and require a result
that can be stored back. For example, `a * b` above returns `double`,
so even a writable `Vector2` cannot use `*= b`.

## Expression building

A comparison can construct a value describing an operation. For example,
a user-defined struct can supply `public operator >(limit: int): Filter`
with a body that returns a `Filter`. Ordinary overload resolution selects
the implementation before considering how its result is used.

[Property references](19a-member-references.md#fields-and-properties)
provide Core comparison operators with the following behavior.

```text
let adult = User::age >= 18;             // Condition<User>
let younger = User::age < 65;
let eligible = adult & younger;
let matches = eligible.test(user);       // bool
let isAdult = User::adult == true;       // Condition<User>
// if adult { }                          // Error: expected bool
```

Here `User` is the [example class](19a-member-references.md) and
`Condition<T>` is an immutable Core struct with no default value.
For `Property<T, V>` on the left, `==`, `!=`, `<`, `<=`, `>` and `>=`
accept a right operand assignable to `V` when the corresponding value
comparison on `V` yields `bool`. Apply the normal conversion to `V`.
A nullable `V` supports equality under the ordinary nullable rules,
including a comparison with `null`. On a non-null property descriptor,
`User::nickname == null` describes a test when `User` declares a
nullable `nickname`. A null
test on a nullable descriptor itself remains a boolean null check.

Each operation builds an immutable binary comparison node of type
`Condition<T>`. Capture the member and the evaluated right operand once
using normal value copies and reference sharing. No getter runs during
construction. The operators `&` and `|` on two conditions with the same
owner type build conjunction and disjunction nodes. Both operands are
evaluated left to right when building the node. Mixed owners are invalid.

`condition.test(instance)` reads each visited member from that instance
and performs the recorded comparison. Test combined nodes left to right,
skipping the right test if the left determines the answer. Conditions
have no implicit conversion to `bool`. `&&`, `||` and control flow still
require booleans. The compiler never converts arbitrary lambda bodies
into expression trees.

## Conditional expression

```text
fn max(a: int, b: int) => a > b ? a : b;
let label = ready ? "Ready" : "Waiting";
let amount: int? = available ? 10 : null;
```

Evaluate the `bool` condition once and evaluate only the selected branch.
Both branches must type-check. A [throw expression](23-exceptions.md#throw-expressions)
can replace either value and contributes no result type. An expected result
type supplies the target for both. Otherwise use identical types, then
numeric promotion, then a unique one-way implicit conversion between
the branch types. If no type follows, supply a target or an explicit cast.

## Conditional access

```text
let first = items?[0] ?? 0;
let score = callback?.(player) ?? 0;
onClick?.();
```

Evaluate the nullable receiver once. If null, skip member access,
index expressions, arguments and invocation. A value result becomes
nullable without double wrapping. A `void` call is a statement and
does nothing for null. Otherwise apply ordinary access rules, including
bounds checks. `?[]` works wherever the underlying type supports indexing, including
[user-defined indexers](14a-indexers.md).
`?.()` uses [function value calls](19-function-values-and-lambdas.md#function-types).
Each additional nullable receiver needs its own conditional access.
Conditional access never produces a writable target.

## Precedence

Highest to lowest:

| Level | Forms | Association |
| --- | --- | --- |
| Primary/postfix | Grouping, literals, names, new, cast, calls, indexing, ., `::`, ?., ?[], ?.(), explicit generic calls | Chaining left-to-right |
| Unary | + - ! ~ | Right-to-left |
| Multiplicative | * / % | Left-to-right |
| Additive | + - | Left-to-right |
| Shift | << >> | Left-to-right |
| Relational/type | < <= > >= is as | No unparenthesized chaining |
| Equality | == != | No unparenthesized chaining |
| Bitwise AND | & | Left-to-right |
| XOR | ^ | Left-to-right |
| Bitwise OR | \| | Left-to-right |
| Conditional AND | && | Left-to-right |
| Conditional OR | \|\| | Left-to-right |
| Coalescing | ?? | Right-to-left |
| Conditional | `? :` | Right-to-left |

Evaluate operands left-to-right except skipped short-circuit operands. Association
does not reorder side effects. Is/as parse type syntax on their right side.

## Assignment, compound assignment, and increment

Support `??=`, =, +=, -=, *=, /=, %=, &=, |=, ^=, <<=, >>= and standalone prefix/postfix ++/--.
They require writable targets; properties also need accessible getters for read-modify-write.
`let` and `for ... in` bindings, getter-only properties and conditional-access
targets cannot be reassigned. A `let` field permits only its
[initial assignment](15-initialization.md#read-only-fields). Referenced
contents may remain writable through `let`.

For built-in compound operations, use the conversion rules below.
For a struct operator, its result must be implicitly assignable to the target.

Plain assignment evaluates receiver/index components once, then the right side,
then stores without reading the old value. Compound assignment reads once before
the right side, performs normal promotion/operator behavior, then converts a numeric result back
using explicit numeric conversion rules and stores once. Byte += int is legal but
checked to byte range. Operator failure skips the store; earlier side effects remain.
Custom setter failure does not promise rollback.

`target ??= fallback;` requires readable, writable nullable storage.
Evaluate the location once and read once. Only if the value is null,
evaluate the fallback, which must be assignable to the underlying
non-null type, and store it once. A property getter runs once and the
setter runs only on that store. Like other assignments this is a statement.

```text
var label: string? = null;
label ??= "Unknown";
label ??= loadLabel(); // Already set, so loadLabel is skipped
```

Increment/decrement adds/subtracts one with the same conversion-back behavior.
Prefix/postfix are equivalent because no result is exposed. They are legal as
standalone statements and for steps, not in expressions or call arguments.
`string` concatenation with `+` or `+=` requires two non-null strings. Boolean compound assignments evaluate both operands. No enum compound forms.

---

[Specification](00-language-design.md) · Previous [19a. Member references](19a-member-references.md) · Next [21. Interpolation and formatting](21-interpolation-and-formatting.md)
