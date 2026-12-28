# 08a. Map literals

A map literal creates a fresh map from key and value expressions.
Use braces around the entries, a colon between each key and value and
commas between entries. A trailing comma is allowed.

```text
let prices: Map<string, int> = {
    "sword": 100,
    "shield": 200,
};

let empty: Map<string, int> = {};
let player: Map<string, variant> = {
    "name": "Ada",
    "health": 100,
    "active": true,
};
```

## Expected type

For now, the surrounding expression must supply a concrete `Map<K, V>`
target from [`Std.Collections`](26-library-boundary.md#optional-standard-modules).
A typed declaration, assignment, parameter, return or element
can supply it. This also applies to `{}`. An empty block in statement
position remains a block.

Each key uses `K` as its expected type and each value uses `V`. Apply
ordinary assignment conversions and the map's key restrictions.
Nested literals receive context from the enclosing map.

```text
let scores: Map<string, Map<string, int>> = {
    "red": { "Ada": 10 },
    "blue": { "Lin": 12 },
};
```

A map literal supplies no independent candidate for generic inference
or overload selection. The [default collection type](28-open-decisions.md)
for an unannotated literal remains open. The current rule does not infer
`variant` for mixed values.

## Evaluation

1. Create an empty map of the expected type.
2. For each entry in source order, evaluate the key once, then the value
   once, and insert the pair before evaluating the next entry.
3. Return the completed map.

Insertion uses the [proposed map API](../proposals/standard-library-design.md#map-api)
for `add`. A duplicate key raises `ArgumentException` under the map's
equality rules. If evaluation or insertion fails, stop immediately.
Earlier side effects remain and the literal produces no partial result.

Each evaluation creates independent mutable storage. A module-level
literal runs once per [execution instance](16-static-members.md).
A `let` binding prevents reassignment while still allowing map mutation.
Literal construction does not require a general-purpose indexer.

---

[Specification](00-language-design.md) | Previous [08. Arrays](08-arrays.md) | Next [09. Strings](09-strings.md)
