# 25. Using

```text
using (let resource = acquire()) {
  useResource(resource);
}

using let first = acquireFirst();
using let second = acquireSecond();
```

Scoped form requires parentheses/braces; using let declarations last to the end of
the enclosing block. Both initialize once, infer or accept an annotated type, and
create non-reassignable bindings under ordinary scope rules. An existing expression
form, using (resource) { ... }, captures the original result in a hidden local.
Rebinding an outer variable cannot change the disposed object.

The non-null resource type must implement Disposable; nullable resources are
accepted and skip cleanup for null, but still execute the body. The body needs its
own ordinary null checks. Unconstrained templates specialize against this same
nominal contract.

Acquire before entering the protected region; acquisition failure has no new
resource to dispose. Wrap the body/remainder of the block in try/finally, disposing
successful acquisitions in reverse order. Exceptions during later acquisition still
dispose earlier resources. A loop-body declaration disposes each iteration.

Automatic disposal occurs on all normal/exceptional/control-flow exits. Dispose
failure replaces a pending exception/return under existing finally rules.
Exactly once describes the generated call, not user manual calls. Escaping references
can refer to an already disposed object; no ownership/borrow checker is implied.
Libraries define valid post-disposal operations and appropriate failure types.

No automatic disposal of arbitrary locals or direct managed-memory freeing.
Host resource adapters must explicitly expose the Phenix interface. Static resources
have no implicit session-disposal rule in this specification.

---

[Specification](00-language-design.md) · Previous [24. Iteration and cleanup protocols](24-iteration-and-cleanup-protocols.md) · Next [26. Library boundary](26-library-boundary.md)
