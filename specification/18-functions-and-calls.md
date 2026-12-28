# 18. Functions and calls

```text
fn add(left: int, right: int): int {
  return left + right;
}
```

Parameter types are explicit. Omitting the return type on a named function
or method means `void`. For example, `fn reset() {}` and `fn reset(): void {}`
are equivalent. A `void` function can use `return;` or finish normally.

A function that returns a value must declare its result type and return a
value on every normally completing path.

Evaluate an instance receiver/function value first, then supplied arguments once
in source order. [Parameters](04-variables-and-scope.md#parameters) are mutable
local copies. Rebinding a parameter never replaces the caller's variable.

## Named and default arguments

```text
fn move(distance: float, speed: float = 1.0, smooth: bool = false): void {
}

move(10.0, smooth: true);
move(smooth: true, distance: 10.0);
```

Positional arguments precede named arguments. Names are exact, case-sensitive
parameter names. Reject unknown/duplicate names, positional-after-named arguments,
and supplying a parameter both ways. Trailing commas are allowed.

Defaults form a trailing declaration suffix. They are compatible compile-time
constants, never calls/new mutable objects. Defaults on parameter types dependent
on generic arguments are excluded. Every required argument must be supplied;
named arguments can skip optional parameters. No empty argument slots.

Defaults are inserted into callers at compilation; changed exported defaults
affect recompiled callers. They neither execute expressions per call nor provide
generic inference candidates.

Named arguments apply to methods, constructors, base initializers, and explicit
generic calls. They bind before inference and overload checking. Evaluation still
follows source order, not parameter order. Native APIs must expose parameter names
to support named calls.

Default arguments come from the statically selected declaration. Overrides
inherit them and cannot redeclare them. An interface may declare default
arguments independently of whether the method has a body. An implementation
of a required method may omit them or declare identical ones. Direct implementation calls use that
declaration's own defaults/names; interface calls use the interface declaration.

## Overloads

Free functions, methods, and constructors can overload. A struct's
[mutating modifier](06-structs.md#read-only-and-mutating-methods) is not part
of an overload signature. Check receiver writability after selecting the method.

Signatures distinguish owner,
name, generic arity, and ordered parameter types after alias/parameter-name
normalization. Return type, parameter names, defaults, constraints, or static/instance
status alone cannot distinguish overloads. Reference nullability alone is not
an overload distinction; nullable value types differ from their underlying values.

For each call:

1. Apply [name lookup](03-modules-imports-and-visibility.md#name-lookup-and-conflicts)
   first. Gather accessible candidates from the selected group and check
   explicit generic arity if given.
2. Map positional/named arguments per candidate; discard invalid bindings/counts.
3. Use explicit type arguments or [infer them](10-generics.md#type-inference)
   independently for each candidate, including constructors. Check declared constraints.
4. Check identity/implicit/contextual-literal conversions for supplied arguments.
5. Compare conversions in call-site argument order: identity wins over non-identity.
   Otherwise target A beats B only when A implicitly converts to B and not vice versa.
6. A candidate dominates only when no worse on every supplied argument and better
   on at least one. Equal conversion vectors prefer fewer omitted defaults, then
   a non-generic candidate. Incomparable vectors are not resolved by these tie-breaks.
7. Require a unique best candidate. No match or ambiguity is a compile error.

Declaration order, return context, runtime classes, and apparent constraint specificity
are not tie-breaks. Context-free integer literals prefer int identity matches.

Target-dependent casts, empty literals, and contextual lambdas cannot be guessed
under competing target signatures. Select using independently typed arguments,
names, defaults or explicit type arguments first. An explicit
[`cast<T>(value)`](11-conversions-and-type-checks.md#explicit-casts) supplies
an independently typed argument.

Methods may overload within one owner. Do not add a new signature that hides an
inherited class name; overrides match inherited signatures. Matching bodyless interface
methods share one requirement. Independent declarations with the same
signature require [explicit resolution](13-interfaces.md#conflict-resolution)
when any supplies a body. Incompatible return types are an error.

---

[Specification](00-language-design.md) · Previous [17. Constants](17-constants.md) · Next [19. Function values and lambdas](19-function-values-and-lambdas.md)
