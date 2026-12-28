# 23. Exceptions

Throw/catch operates on non-null objects derived from the core Exception class.
A thrown type need not appear in a function signature.

```text
try {
  let small: byte = cast(value);
} catch (error: OverflowException) {
  recover();
} catch (error: Exception) {
  throw;
} finally {
  cleanup();
}
```

Try requires catches, finally, or both. Catches are typed, examined in order,
and bind a handler-local name. Earlier catches may not subsume later ones.
Sibling catches do not handle failures from another catch or this finally.
Throw; is allowed only inside the current function/lambda's catch and preserves
the original trace. Throw expression; starts a new throw-site trace.
Nullable exception expressions require a flow check first.

Select the nearest matching handler, unwind exited evaluation/call state, and
execute inner cleanup on the path to it. Finally executes once on normal completion,
exception propagation, return, or break/continue leaving its region. A transfer
staying inside the region does not run it early.

Return evaluates/saves its value first, then cleanup, then returns. Saved struct
values copy; saved references still observe shared-object mutation. Reject return/
break/continue that exit finally; loops wholly within finally can use their own
transfers. If finally throws, that exception replaces the pending exception/transfer
and outer cleanup still runs. No automatic aggregation.

Uncaught exceptions reach the host with original throw-site frames. Fatal runtime or host
failures, termination, and exhausted host memory/stack have no guaranteed catchability
or finally execution. Compile errors and malformed modules are diagnostics, not
Phenix exceptions. Native failures require deliberate translation.

Required failure categories retain these core names:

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
| InvalidOperationException | Invalid object/iterator state, initialization reentry |
| ObjectDisposedException | Resource contract prohibits use after disposal |
| FormatException | Invalid runtime format/text parsing syntax |

Source nullability errors are rejected before execution; defensive runtime
checks do not weaken that rule. The detailed Exception API and additional library
failure types remain separate library proposals.

---

[Specification](00-language-design.md) · Previous [22. Control flow](22-control-flow.md) · Next [24. Iteration and cleanup protocols](24-iteration-and-cleanup-protocols.md)
