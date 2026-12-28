# 22. Control flow

Control-flow bodies require braces. Ordinary conditions require `bool`.
Blocks contain statements and never yield their last expression.

## If and while

```text
if ready {
    start();
} else if pending {
    waitForInput();
} else {
    stop();
}

while active {
    update();
}
```

An `if`, `else if` or `while` condition can introduce an
[`is` binding](11-conversions-and-type-checks.md#type-bindings).
A `while` tests before each iteration. `continue` repeats the test.

### Nullable bindings

```text
if let user = findUser(id) {
    log(user.name);
} else {
    log("Unknown user");
}

while let line = reader.readLine() {
    process(line);
}
```

Use `let name = expression` as the entire condition of `if`, `else if`
or `while`. The expression must have nullable type `T?`. Evaluate it
once per test. Null means failure. Success introduces a fresh read-only
local of type `T` in the body only. Zero, `false` and empty strings all
succeed. A loop stops on the first null. Use `is` to extract a particular
type from `variant`.

## Three-part for

```text
for (var i = 0; i < values.length; i++) {
    values[i] += 10;
}
```

Parentheses and both semicolons are required. The initializer is one
declaration, assignment or call. The step is one assignment, call or
increment/decrement without a trailing semicolon. Any part may be omitted.
An omitted condition means `true`.

Initialize once, test before each iteration and run the step after the
body. `continue` runs the step before testing again. `break` skips it.

## Collection iteration

```text
for account in accounts {
    update(account);
}

for i, account in accounts {
    log("${i}: ${account.name}");
}

for key => account in directory {
    log("${key}: ${account.name}");
}

for i, key => account in directory {
    log("${i}. ${key}: ${account.name}");
}
```

Evaluate the collection once. Each name introduces a fresh read-only
binding per iteration. Optional annotations such as `for i: int, item: T in items`
must match the inferred types exactly. They never filter elements.
`continue` advances to the next element.

The leading index is a zero-based `int` ordinal independent of keys.
Increment it only when advancing to another element, with checked overflow.
Arrays and [strings](09-strings.md#iteration) use increasing `int` indices
for both key and ordinal. Strings yield one `char` per UTF-16 code unit.
Other sources use [concrete patterns or Core interfaces](24-iteration-and-cleanup-protocols.md#protocol-selection).
Missing or ambiguous keyed support is a compile-time error.

Struct elements are copied. A binding rejects field writes and
[mutating calls](06-structs.md#read-only-and-mutating-methods) on that copy.
Reference elements share objects, which may still be modified. Changes
to array slots before they are visited are observable. Library collections
define their own order and mutation policies.

## Integer ranges

```text
for i in 0..items.length {
    process(items[i]);
}

for day in 1..=7 {
    schedule(day);
}
```

In a `for` source, `start..end` excludes the upper bound and
`start..=end` includes it. Both include the lower bound. Ranges accept
one iteration binding and two required bounds. They are loop syntax only.

Evaluate the bounds once, left to right, before the first iteration.
Use integer promotion to obtain `int` or `long` for both bounds and the
fresh read-only binding. Reject floating-point and nullable bounds.
Advance by one on normal completion or `continue`. A descending range is
empty. Equal bounds give zero iterations for `..` and one for `..=`.
Stop after the final included value without incrementing past it, even
when it is the maximum representable integer. Ranges require no iterator.

## Switch

Evaluate the selector once and try cases in source order. The first match
wins. An optional `default` must occur last and handles any remaining value,
including null. Parentheses around the selector are optional.

### Switch statements

```text
switch state {
    case TaskState.Idle {
        start();
    }
    case TaskState.Running, TaskState.Paused {
        update();
    }
    default {
        stop();
    }
}
```

Each `case` or `default` owns a block scope. Completing a block exits
the switch automatically. Use `break` for an early exit. Cases never
fall through. A statement can cover a subset of values. If none match,
execution continues after the switch.

### Switch expressions

```text
fn describe(state: TaskState) => switch state {
    TaskState.Idle => "Idle",
    TaskState.Running => "Running",
    TaskState.Paused => "Paused",
};

fn isBusy(state: TaskState) => switch state {
    TaskState.Running, TaskState.Paused => true,
    default => false,
};
```

Each arm has a pattern or `default`, then `=>` and one value expression.
A [throw expression](23-exceptions.md#throw-expressions) may replace any
result and contributes no type to inference. Its pattern still counts
toward exhaustiveness. Separate arms with commas. A trailing comma is allowed. Check every arm
and evaluate only the selected result. An expected type applies to all
results. Otherwise use the common identical type, numeric promotion for
numeric results, or a unique result type to which all others implicitly
convert. If no type follows, supply an explicit target.

Every switch expression must be exhaustive. Cover all members of a
[closed enum](07-enums.md) or both `bool` values. Also cover `null` for
nullable forms. A `default` covers all missing cases and is required
for other selector types. Adding an enum member makes a previously
complete expression without `default` fail when recompiled until the
new member is covered.

### Constants and type bindings

```text
fn describeValue(value: variant) => switch value {
    int number => "Integer ${number}",
    string text => text,
    null => "Empty",
    default => "Other",
};

switch entity {
    case Player player {
        player.update();
    }
    case null {
        log("Missing entity");
    }
}
```

Both switch forms use the same patterns.

- For `byte`, `int`, `long`, `bool`, `char`, `string`, enums and their
  nullable forms, use compatible compile-time constants. Comma-separated
  constants are alternatives. Reject duplicate values after conversion to
  the underlying selector type. Strings match ordinally and enums by member.
- `null` matches a nullable selector or an empty `variant`.
- For reference or `variant` selectors, `Type name` follows the
  [`is` rules](11-conversions-and-type-checks.md#type-bindings). A match
  creates a fresh read-only local of the tested type scoped to that case
  block or arm result. Null never matches. A type binding must stand alone.
  Reject duplicate type patterns and bindings wholly covered by an earlier
  type pattern. Test specific classes before their base classes.

## Break, continue and cleanup

`break` exits the nearest loop or switch statement. `continue` targets
the nearest loop even through a switch. Neither crosses a function or
lambda boundary. Leaving protected regions runs [finally](23-exceptions.md)
and [registered cleanup](25-using.md#cleanup-order), including any
required [iterator disposal](24-iteration-and-cleanup-protocols.md#traversal-and-cleanup).
Continuing the same traversal keeps its iterator alive.

---

[Specification](00-language-design.md) · Previous [21. Interpolation and formatting](21-interpolation-and-formatting.md) · Next [23. Exceptions](23-exceptions.md)
