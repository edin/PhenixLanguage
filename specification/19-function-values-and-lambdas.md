# 19. Function values and lambdas

```text
fn apply(value: int, transform: fn(int): int): int {
  return transform(value);
}

let twice: fn(int): int = (value) => value * 2;
let result = apply(21, (value) => value * 2);
var total = 0;
let add = fn (amount: int) => {
  total += amount;
};
```

Function values are managed references to a target/environment. Function types
are identical only for matching ordered types/return after alias normalization;
no variance/multicast or general function equality.

Invoke with positional arguments in full: function types carry no names/defaults.
A nullable function needs a check. Non-generic free/static function or bound class
method groups convert to an exactly expected signature; overload groups require
an exact unique match. Bound class targets remain alive. Standalone/generic method-
group inference and bound struct method values are excluded.

Contextual lambdas use (parameters) => expression/block. Parameter parentheses
are required; types infer from an expected function type or match exact annotations.
Without context, use fn (typedParameters) [: ReturnType] => expression/block.

Standalone expression returns infer their independently known type. A block with
no value returns infers void; otherwise value returns require one exact type and
complete return paths. An explicit return annotation permits normal conversions
and target-dependent returns. No speculative lambda checking under multiple
overload targets or common-return-type search.

Expression-bodied void lambdas initially contain a void invocation; use blocks
for assignments/increments. Return exits the lambda. Bare rethrow requires its
own catch, and loop transfers cannot target the outer function's loops.

## Captures

Capture initialized locals/parameters and class self. Mutable bindings use shared
captured cells, surviving after the creating scope exits. Let captures cannot
rebind; referenced objects remain shared. For value snapshots copy into a fresh
let local before capture.

Each foreach iteration has fresh captured bindings. A for header has one binding;
use a body-local snapshot for per-iteration values. Do not trust captured mutable
null-flow facts inside closures/across calls that can mutate their cells.

Reject struct self/receiver-alias capture; explicitly copy self to a local first.
Class self capture follows constructor non-escape rules. Retained callbacks root
their targets and environments; unreachable cycles are collectable. They may allocate.
Native retention requires a session lifetime contract and never permits invocation
after reset. Exceptions propagate through calls normally.

---

[Specification](00-language-design.md) · Previous [18. Functions and calls](18-functions-and-calls.md) · Next [20. Operators](20-operators.md)
