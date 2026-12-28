# 19. Function values and lambdas

```text
fn apply(value: int, transform: fn(int): int) => transform(value);

let twice = (x: int) => x * 2;
let result = apply(21, twice);         // 42
let next = apply(21, x => x + 1);      // 22
```

## Function types

A function value is a managed reference to a callable target and any
environment it needs. Write `fn(int, int): int` for two integer parameters
and an integer result. Omitting the result means `void`, so `fn()` and
`fn(): void` are identical. After alias expansion, ordered parameter types
and result type must match exactly. There is no variance, multicast or
general function equality. Check a nullable function before calling it or
use [conditional invocation](20-operators.md#conditional-access) as in `onClick?.();`.

Invoke with all arguments in positional order. Function types carry no
parameter names, defaults or variadic marker. Given [`sum`](18-functions-and-calls.md#variadic-parameters-and-spread-arguments),
`let f: fn(int[]): int = sum;` accepts `f([1, 2])`. The array passes
directly under ordinary parameter rules. Neither `f(1, 2)` nor `f(...items)`
is valid.

## Function references

Use [`::`](19a-member-references.md) to retain member metadata or
capture an unbound instance method. Ordinary `.` references below yield
plain function values.

```text
fn square(x: int) => x * x;
fn identity<T>(value: T) => value;

let operation = square;               // fn(int): int
let copyInt = identity<int>;          // fn(int): int
let update = player.update;           // binds the current player
let root = Math.sqrt;                 // if there is one accessible signature
```

A free function, static method or bound class method supplies its own
function type when lookup yields one accessible declaration with all type
arguments known. A generic function reference requires explicit
[type arguments](10-generics.md#calls-and-construction). Referencing a
function does not call it.

For an overload group, supply an expected function type. Exactly one
declaration must match it, including its result. This selects a reference
only. [Direct calls](18-functions-and-calls.md#overloads) still resolve
without using the expected result.

```text
fn scale(x: int) => x * 2;
fn scale(x: double) => x * 2.0;

let scaleInt: fn(int): int = scale;
let ambiguous = scale;                // Error: two signatures
```

Binding an instance method evaluates the receiver once and retains that
object. Reassigning the original variable cannot redirect the callback.
Virtual dispatch uses the bound object's runtime type. Bound struct
methods are excluded.

## Lambda syntax

```text
let answer = () => 42;
let add = (a: int, b: int) => a + b;
let positive: fn(int): bool = x => x > 0;
let subtract: fn(int, int): int = (a, b) => a - b;
let empty = (): int[] => [];
```

Write the parameters followed by `=>` and an expression or block. A single
untyped parameter can omit parentheses. Use parentheses for zero or multiple
parameters, typed parameters and explicit result annotations. Write an
explicit result after the closing parenthesis.

An expected function type supplies missing parameter types. Explicit
annotations must match it exactly. Without context, declare every parameter
type. For example, `let twice = x => x * 2;` lacks a type for `x`.
Resolve competing [overloads](18-functions-and-calls.md#overloads) before
checking a lambda that needs context.

The expression body extends to the end of the expression, so `x => x + 1`
returns the sum. A brace immediately after `=>` starts a block. Parenthesize
a [map literal](08a-map-literals.md) used as an expression body.

## Return types

An explicit result or the expected function type supplies the result
type. Apply ordinary implicit conversions to returned values. Otherwise
follow the [named function rules](18-functions-and-calls.md#function-bodies-and-return-types).
An expression infers its own type and a block defaults to `void`.

```text
let increment = (x: int) => x + 1;
let first = (x: int): int => { return x + 1; };
let second: fn(int): int = x => { return x + 1; };
let invalid = (x: int) => { return x + 1; }; // Error: void block
```

Every normally completing path of a value-returning block must return
a value. A `void` expression body requires a `void` expression
or a [throw expression](23-exceptions.md#throw-expressions). Use blocks
for assignments and increments. `return` exits the lambda. Bare rethrow
requires a catch inside the lambda. Loop transfers cannot target outer loops.

## Static lambdas

```text
const factor = 2;
let multiply = static (x: int) => x * factor;
let result = apply(21, static x => x * 2);
```

A `static` lambda cannot capture enclosing locals, parameters or `self`,
even indirectly through a nested lambda. It can use compile-time constants,
module declarations and static members. It may still read or change shared
state. The modifier adds no distinction to the function type and gives no
allocation guarantee.

## Captures

```text
fn createCounter(): fn(): int {
    var count = 0;
    return () => {
        count++;
        return count;
    };
}

let counter = createCounter();
counter(); // 1
counter(); // 2
```

Capture initialized locals/parameters and class self. Mutable bindings use shared
captured cells, surviving after the creating scope exits. Let captures cannot
rebind; referenced objects remain shared. For value snapshots copy into a fresh
let local before capture.

Each `for ... in` iteration and each successful `while let` test creates
fresh captured bindings. A three-part `for` initializer creates one binding so
use a body-local snapshot for per-iteration values. Do not trust captured mutable
null-flow facts inside closures/across calls that can mutate their cells.

Reject struct self/receiver-alias capture; explicitly copy self to a local first.
Class self capture follows constructor non-escape rules. Retained callbacks root
their targets and environments; unreachable cycles are collectable. They may allocate.
Native retention requires a session lifetime contract and never permits invocation
after reset. Exceptions propagate through calls normally.

---

[Specification](00-language-design.md) · Previous [18. Functions and calls](18-functions-and-calls.md) · Next [19a. Member references](19a-member-references.md)
