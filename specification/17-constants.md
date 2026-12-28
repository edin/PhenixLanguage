# 17. Constants

```text
const ticksPerSecond = 60;
const greeting: string = "Hello";
```

Constants can be declared in modules, classes, structs, interfaces and local
scopes. [Interface constants](13-interfaces.md#members) are public and
accessed through the declaring interface. Type-member constants
are implicitly type-owned; redundant static const is rejected. Initializer required;
type annotation optional when independently inferable.

Constant values are numeric/bool/char/enum/string values or typed null for nullable
types. No non-null objects/arrays/functions or arbitrary constructed structs.
Constant expressions can use literals, constants/enum members, grouping, supported
pure unary/binary operators, and numeric, character or enum casts in either
[cast form](11-conversions-and-type-checks.md#explicit-casts). Calls, properties,
indexing, new, interpolation, assignment, and runtime reads are not constant expressions.
Reject dependency cycles and invalid checked operations at compile time.

Constants retain their types: a named int constant is not a direct byte literal.
Reading a constant does not initialize its declaring type. Exported constants are
compiled into callers; changed values require caller recompilation.

---

[Specification](00-language-design.md) · Previous [16. Static members](16-static-members.md) · Next [18. Functions and calls](18-functions-and-calls.md)
