# 22. Control flow

Conditions require bool; integers are not truthy. Blocks contain statements and
never yield their last expression.

## If, while, and for

```text
if ready {
  start();
} else {
  waitForInput();
}

while active {
  update();
}

for (var i = 0; i < values.length; i++) {
  values[i] += 10;
}
```

An `if`, `else if` or `while` condition can introduce a
[type binding](11-conversions-and-type-checks.md#type-bindings).

If/else/while require braces; else if is allowed. For requires parentheses, two
semicolons, and braces. Initializer is one declaration/assignment/call; step is
one assignment/call/increment statement without an extra terminal semicolon.
Any header part may be omitted; an omitted condition means true.

Initialize once, test, execute body, step, repeat. Continue runs the step before
testing; break skips it. While continue retests its condition.

Break exits the nearest loop or switch; continue targets the nearest loop even
through a switch. Neither crosses a function/lambda boundary. Exiting protected
regions runs finally.

## Foreach

```text
foreach (account in accounts) { ... }
foreach (i, account in accounts) { ... }
foreach (key => account in accounts) { ... }
foreach (i, key => account in accounts) { ... }
```

The shapes above are grammar sketches. Names introduce fresh per-iteration
read-only bindings without let. Optional annotations attach to each name, such
as i: int or account: Account, and must match inferred types exactly initially.
Annotations never filter null/incompatible elements.

Evaluate the collection once. The i binding is a zero-based int ordinal, independent of keys.
Increment only when advancing; overflow is checked. Arrays and [strings](09-strings.md#iteration) use
increasing `int` indices for both key and ordinal. A string yields one `char`
per UTF-16 code unit. Library enumeration uses the [iteration protocols](24-iteration-and-cleanup-protocols.md).
Missing/ambiguous keyed support is a compile error based on static type.

Struct iteration values copy; reference values share objects. Mutating a class
object is allowed; a struct iteration binding rejects both field writes and
[mutating calls](06-structs.md#read-only-and-mutating-methods). Array slot changes
before that slot is visited are observable. Interface collection order/mutation
policies belong to its implementation.

## Switch

```text
switch (state) {
  case TaskState.Idle:
    start();
    break;
  case TaskState.Running:
  case TaskState.Paused:
    update();
    break;
  default:
    throw new ArgumentOutOfRangeException("Unknown state.");
}
```

Selector evaluated once; parentheses/braces required. Support byte/int/long/bool/
char/string/enums and nullable forms, not floating values or arbitrary objects.
Labels are compatible compile-time constants, including null only for nullable
selectors. Reject duplicate values after conversion to the selector type.
String matching is ordinal.

Consecutive labels share a section/scope; sections do not share locals. Every
reachable section end must exit with break/return/throw/outer-loop continue or
be unreachable. No implicit fallthrough. A final label cannot have an empty body.
Default is optional and unique; it handles null without a matching null case.
With no matching case or default, execution continues after the switch.
An enum switch may omit members. Empty switches are allowed.

---

[Specification](00-language-design.md) · Previous [21. Interpolation and formatting](21-interpolation-and-formatting.md) · Next [23. Exceptions](23-exceptions.md)
