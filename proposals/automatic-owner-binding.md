# Automatic owner binding

**Future proposal.** No binding protocol or implicit callback is part of
the current language.

An ORM could declare columns without passing a partially initialized table
to their constructors.

```text
class Users extends Table {
    public let id = new Column<int>();
    public let name = new Column<string>();
}
```

A future compiler-recognized interface could let each column receive the
completed owner and its declared field name. One possible design emits
binding calls after the most-derived constructor succeeds. The existing
[instance initializer](../specification/15-initialization.md#compiler-generated-initializers)
runs too early to expose the owner.

Before adopting this feature, define which fields participate, how inherited
fields are ordered, whether callbacks may publish the owner, and what happens
if binding fails after earlier callbacks have run. A failed constructor must
never trigger binding. Compare the design with explicit library registration
before adding a compiler protocol.
