# 25. Using and defer

Use `using` to dispose a resource and `defer` to schedule a call or block
for scope exit. Both are local statements. Cleanup runs in reverse order
of registration within each scope.

## Resource scopes

```text
using input = openInput() {
    process(input);
}

using output: Writer = openOutput();
output.write("Ready");

using connection {
    query(connection);
}
```

| Form | Lifetime |
| --- | --- |
| `using name = expression { ... }` | Bind the resource inside the block and dispose on block exit |
| `using name = expression;` | Bind for the rest of the enclosing block and dispose on its exit |
| `using expression { ... }` | Save the result for disposal on block exit without introducing a name |

Declarations infer the resource type or accept `name: Type`. The binding
is read-only and follows ordinary [scope rules](04-variables-and-scope.md#scope).
The existing-expression form requires a block. Reassigning an outer variable
inside that block cannot redirect cleanup.

Evaluate the expression once. Register disposal only after successful
acquisition. A failed acquisition still unwinds earlier registrations.
A nullable resource is allowed. For null, skip disposal and execute the
body normally. Ordinary null checks still apply inside the body.

## Disposal pattern

Resolve disposal at compile time using the binding's static type, or the
expression type for an existing resource. Use the underlying type for
nullable resources. Check generic code for each concrete specialization.

- A type implementing Core [`Disposable`](24-iteration-and-cleanup-protocols.md#core-interfaces)
  uses that contract, including normal virtual dispatch.
- Otherwise require a unique public, non-generic instance method
  `fn dispose(): void` with zero declared parameters. An omitted return
  annotation is valid when the result is `void`. Inherited methods qualify.
- Missing or ambiguous support is a compile-time error. Matching a method
  creates no conversion to `Disposable` and requires no runtime lookup by name.

Native adapters must expose a qualifying contract in Phenix. The host
language's resource conventions alone do not qualify.

### Disposable structs

```text
struct BufferLease(let handle: int) {
    public mutating fn dispose() {
        releaseBuffer(handle);
    }
}

using buffer = BufferLease(acquireBuffer());
processBuffer(buffer.handle);
```

Store the acquired struct in one writable local. The binding presents a
read-only view during the body. Generated cleanup may call
`mutating fn dispose()` directly on that storage, without boxing or a defensive copy.

An existing struct expression is copied into the resource local. Disposing
that copy cannot write back to the original struct's fields. Copies may
still share an underlying handle. Releasing it can invalidate every copy.
Copying a value never registers another cleanup. Each separate `using`
does, even if two registrations refer to the same handle.

## Deferred calls and blocks

```text
fn draw() {
    graphics.pushState();
    defer graphics.popState();

    let previous = renderer.color;
    defer {
        renderer.color = previous;
    }

    renderer.color = Color.Red;
    renderScene();
}
```

`defer call();` is shorthand for `defer { call(); }`. The single-statement
form requires a call and discards any result. Use a block for assignments
or multiple statements. Registration occurs only when execution reaches
the declaration. Both forms evaluate the code at scope exit, including
the call receiver and arguments.

```text
fn example() {
    var count = 1;
    let snapshot = count;
    defer log(snapshot);
    defer log(count);
    count = 2;
}
// Logs 2, then 1.
```

Names resolve where the action is registered. Reads observe the bindings
at cleanup time. Save a value in a `let` local to keep a snapshot. The
usual definite assignment and null checks must hold on every exit that
can run the action. A deferred block introduces its own scope.

As in `finally`, a `return`, `break` or `continue` cannot transfer control
out of a deferred block. A loop inside the block can use its own transfers.
A deferred action may throw.

## Cleanup order

```text
fn copyData() {
    using input = openInput();
    defer log("Leaving copyData");
    using output = openOutput();
    copy(input, output);
}
```

After both acquisitions succeed, dispose `output`, log the message, then
dispose `input`. If `openOutput()` throws, the log and input disposal still
run. An inner block finishes its cleanup before its enclosing block exits.
A loop body gets fresh registrations on every iteration.

Treat each registration as a nested [`try` / `finally`](23-exceptions.md#unwinding-and-finally)
around the rest of its scope. Run each registered action once on normal
completion, guest exception, `return`, or a `break` or `continue` leaving
the scope. Save a return value before cleanup. If an action throws, its
exception replaces the pending transfer or exception. Earlier registrations
still run. [Host termination](23-exceptions.md#guest-exceptions-and-host-controls)
may skip guest cleanup.

Manual disposal does not cancel a registration. Disposal releases resources
without freeing managed storage. Escaped references may outlive disposal.
Libraries define valid operations on disposed values. Ordinary locals and
static resources have no implicit disposal or ownership tracking.

---

[Specification](00-language-design.md) · Previous [24. Iteration and cleanup protocols](24-iteration-and-cleanup-protocols.md) · Next [26. Library boundary](26-library-boundary.md)
