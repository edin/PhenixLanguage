# 23. Exceptions

Phenix throws non-null instances of the core `Exception` class or its
subclasses. Functions do not list thrown types in their signatures.

## Try and catch

```text
try {
    let small: byte = cast(value);
    save(small);
} catch OverflowException {
    recover();
} catch Exception error {
    log("${error}");
    throw;
} finally {
    cleanup();
}
```

A `try` requires one or more catches, a `finally`, or both. Every body
is a block. Catch clauses use the following forms.

| Form | Behavior |
| --- | --- |
| `catch FormatException error { ... }` | Match the type or a subtype and bind the exception |
| `catch FormatException { ... }` | Match the same types without a binding |
| `catch { ... }` | Handle any guest exception without a binding |

Test handlers in source order. The first match wins. A binding is a
read-only local of the declared non-null exception type, scoped to its
handler. Reject a handler covered by an earlier one. A catch-all or a
handler for `Exception` must be last. Sibling handlers cannot catch a
failure from another handler or from the same statement's `finally`.

## Throw and rethrow

`throw error;` evaluates its operand once and starts a trace at that
throw site, even for a previously caught object. A nullable operand must
first be proven non-null. `throw;` rethrows the current exception with
its original trace, including in a handler without a binding. It is a
statement allowed only inside a catch of the current function or lambda.
In nested handlers it refers to the innermost active catch.

## Throw expressions

```text
fn requireName(name: string?): string =>
    name ?? throw new ArgumentNullException("Missing name");

fn requireCount(count: int) =>
    count >= 0 ? count : throw new ArgumentOutOfRangeException("Negative count");

fn parseFlag(text: string) => switch text {
    "yes" => true,
    "no" => false,
    default => throw new FormatException("Expected yes or no"),
};
```

Use `throw expression` as the right operand of `??`, either branch of
`?:`, a switch expression result or the expression body of a function,
method or lambda. Only the selected path evaluates the exception operand.
The same operand and trace rules apply as for a throw statement.

A throw expression never completes normally. Check its operand even on
an unselected path. It fits any expected result, including `void` in an
expression body, and contributes no type to result inference. Infer from
the remaining paths. For `T? ?? throw ...` the result is `T`. If every
path throws, supply a result annotation or an expected type.

## Exception details

The core `Exception` is concrete and inheritable. Its public contract is
shown below as signatures. The properties are read-only.

```text
public constructor(message: string, innerException: Exception? = null)
public property message: string { get; }
public property innerException: Exception? { get; }
public property stackTrace: string { get; }
public virtual fn toString(): string
```

The base `toString()` returns `message`. [Interpolation](21-interpolation-and-formatting.md#custom-formatting)
uses ordinary virtual dispatch. `stackTrace` is empty before the first
throw. Capture it at the throw site, including module, callable and source
locations when available. The diagnostic text layout may vary by host.

```text
class ConfigurationException(message: string, cause: Exception?)
    extends Exception(message, cause) {}

try {
    loadConfiguration(path);
} catch FormatException error {
    throw new ConfigurationException("Invalid configuration at ${path}", error);
}
```

Wrapping preserves the original object and its trace through
`innerException`. The wrapper gets its own trace. Catch matching examines
only the thrown object. Supplying a cause is explicit. See the
[standard library hierarchy](../proposals/standard-library-design.md#hierarchy).

## Unwinding and finally

Find the nearest matching handler and unwind exited calls and evaluation
state, running inner cleanup before entering that handler. The matching
`try` statement's own `finally` runs after its handler. A `finally` runs
once on normal completion, exception propagation, return or a `break` or
`continue` that leaves its region. A transfer within the region keeps it
active.

Evaluate and save a return value before cleanup. Saved structs are copies.
Saved references still observe mutations of the shared object. Reject
`return`, `break` or `continue` that would exit a `finally`. Loops wholly
inside it may use their own transfers.

A new exception escaping cleanup replaces the pending exception or
control transfer. Outer cleanup still runs. This also applies to
[resource disposal and deferred actions](25-using.md#cleanup-order) and [iterator disposal](24-iteration-and-cleanup-protocols.md#traversal-and-cleanup).
Replacement never sets `innerException` automatically.

## Guest exceptions and host controls

Uncaught guest exceptions reach the host with their throw-site frames.
Native bindings must explicitly translate recoverable native failures
into guest exceptions.

Instruction budget exhaustion, host cancellation, instance memory limit
exhaustion and forced termination are host execution controls. They bypass
all guest handlers, including `catch {}`. The host decides whether bounded
cleanup can run. Guest cleanup cannot cancel termination or resume the
interrupted execution. Hosts must be able to release their resources
independently of guest `finally` blocks.

Compiler diagnostics, malformed modules, internal VM failures and fatal
host failures such as host stack or memory exhaustion are outside guest
exception handling. They carry no guest cleanup guarantee.

## Required guest failures

| Type | Cause |
| --- | --- |
| OverflowException | Checked arithmetic or [numeric conversion failure](11-conversions-and-type-checks.md#checked-conversion-failures) |
| DivideByZeroException | Integer division/remainder by zero |
| NullReferenceException | Defensive executed null dereference/throw-null fault |
| IndexOutOfRangeException | Array/string index outside bounds |
| InvalidCastException | Invalid [enum ordinal](07-enums.md#conversions), incompatible reference cast or failed checked [`variant`](05a-variant.md) extraction |
| ArgumentException | Invalid API argument |
| ArgumentNullException | API explicitly rejects null |
| ArgumentOutOfRangeException | Numeric API argument/negative dynamic allocation size |
| InvalidOperationException | Invalid object/iterator state, [initialization reentry or access to unfinished storage](16-static-members.md#ordering-and-access) |
| ObjectDisposedException | Resource contract prohibits use after disposal |
| FormatException | Invalid runtime format/text parsing syntax |

Source nullability errors are rejected before execution; defensive runtime
checks do not weaken that rule. Additional library
failure types remain separate proposals.

---

[Specification](00-language-design.md) · Previous [22. Control flow](22-control-flow.md) · Next [24. Iteration and cleanup protocols](24-iteration-and-cleanup-protocols.md)
