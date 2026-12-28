# 18. Functions and calls

## Function bodies and return types

```text
fn add(left: int, right: int) => left + right;
fn twice(value: int): long => value + value;
fn empty(): int[] => [];
fn reset() {}
```

Functions and methods declare each parameter type. An expression body
uses `=> expression;`. The expression runs once per call. For a value
result it acts like `return expression;`. A declared result type supplies
the expected type and requires an implicit conversion to that type.
For `void`, the expression must itself produce `void`. A
[throw expression](23-exceptions.md#throw-expressions) can serve as the
body for any declared result type.

With no result annotation, an expression body infers its result from the
expression alone. Here `add` returns `int`. A caller's expected type never
participates. Expressions such as `null`, `[]` and a target-dependent
`cast(value)` need an annotation if their type cannot be determined.
For generic functions, check the expression with the selected type arguments.
If inference depends on itself, annotate enough results to break the cycle.

A block body or bodyless declaration with no result annotation means `void`.
A `void` block can use `return;` or finish normally. A value-returning
block must return a value on every normally completing path.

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

Defaults form a trailing suffix of the fixed parameters. They must be assignable
[compile-time constants](17-constants.md), including eligible struct values. Defaults on parameter types dependent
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

## Variadic parameters and spread arguments

```text
fn sum(...values: int): int {
  var total = 0;
  for value in values {
    total += value;
  }
  return total;
}

let numbers = [2, 3];
sum();                       // 0
sum(1, 2, 3);                // 6
sum(1, ...numbers, 4);       // 10
sum(...numbers, ...numbers); // 10
```

A function or method may declare one final `...values: T` parameter.
Inside the body `values` is an ordinary writable [array](08-arrays.md)
of type `T[]`. It has no declared default and cannot be supplied by name.

Positional arguments fill fixed parameters first. Remaining positional
arguments supply individual elements. A spread `...array` starts or
continues the variadic part and can only supply variadic elements.
Any unfilled fixed parameters must have defaults or be supplied by name
after the positional arguments. A plain array argument counts as one
value and must itself be assignable to the element type.

Each spread requires a non-null array. Evaluate it once and copy its
elements in increasing index order before evaluating the next argument.
Apply ordinary argument conversions to each element. Multiple spreads
and individual elements can be mixed. Spread is confined to calls.

Each call supplies a fresh fixed-length array, even for zero elements
or a single spread. Writing `values[0]` cannot overwrite the caller's
array slot. Reference elements still refer to the same objects.
Implementations may elide allocation or copying when unobservable.

For signature identity `...values: T` counts as `values: T[]`, so these
two forms cannot overload each other. Overrides and interface implementations
must preserve the variadic marker. [Function values](19-function-values-and-lambdas.md)
expose the ordinary array parameter.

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
   Count each spread as one conversion from its static element type to the
   variadic element type, regardless of runtime length.
5. Compare conversions in call-site argument order: identity wins over non-identity.
   Otherwise target A beats B only when A implicitly converts to B and not vice versa.
6. A candidate dominates only when no worse on every supplied argument and better
   on at least one. Equal conversion vectors prefer a non-variadic declaration,
   then fewer omitted defaults, then a non-generic candidate. Incomparable vectors are not resolved by these tie-breaks.
7. Require a unique best candidate. No match or ambiguity is a compile error.

Declaration order, return context, runtime classes, and apparent constraint specificity
are not tie-breaks. Context-free integer literals prefer int identity matches.

Target-dependent casts, empty array literals, [map literals](08a-map-literals.md) and contextual lambdas cannot be guessed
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
