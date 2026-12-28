# 00. Phenix Language Specification

Phenix is a statically typed programming language with automatic garbage
collection. The language leaves the file extension open. We suggest `.phx` for now.

This specification describes the intended language. Compiler support may vary.
See [open decisions](28-open-decisions.md) for unresolved rules and the
[standard library design](../proposals/standard-library-design.md) for proposed APIs.

## Language basics

- [01. Notation and naming](01-notation-and-naming.md)
- [02. Lexical rules](02-lexical-rules.md)
- [03. Modules, imports, and visibility](03-modules-imports-and-visibility.md)
- [04. Variables and scope](04-variables-and-scope.md)

## Types and values

- [05. Types and values](05-types-and-values.md)
- [05a. `variant`](05a-variant.md)
- [05b. Type expressions](05b-type-expressions.md)
- [06. Structs](06-structs.md)
- [07. Enums](07-enums.md)
- [08. Arrays](08-arrays.md)
- [08a. Map literals](08a-map-literals.md)
- [09. Strings](09-strings.md)
- [10. Generics](10-generics.md)
- [11. Conversions and type checks](11-conversions-and-type-checks.md)

## Classes and members

- [12. Classes](12-classes.md)
- [13. Interfaces](13-interfaces.md)
- [14. Properties](14-properties.md)
- [14a. Indexers](14a-indexers.md)
- [15. Initialization](15-initialization.md)
- [16. Static members](16-static-members.md)
- [17. Constants](17-constants.md)

## Functions and expressions

- [18. Functions and calls](18-functions-and-calls.md)
- [19. Function values and lambdas](19-function-values-and-lambdas.md)
- [19a. Member references](19a-member-references.md)
- [20. Operators](20-operators.md)
- [21. Interpolation and formatting](21-interpolation-and-formatting.md)

## Control flow and resources

- [22. Control flow](22-control-flow.md)
- [23. Exceptions](23-exceptions.md)
- [24. Iteration and cleanup protocols](24-iteration-and-cleanup-protocols.md)
- [25. Using and defer](25-using.md)

## Scope and open questions

- [26. Library boundary](26-library-boundary.md)
- [27. Deferred features](27-deferred-features.md)
- [28. Open decisions](28-open-decisions.md)
