# Phenix Language Specification

Consolidated design baseline, updated 2026-11-24. Phenix is a statically typed,
garbage-collected scripting language for games, compiled to VM bytecode and
executed by an interpreter. Its name is Phenix (lowercase spelling: phenix).
Phenix source files use the .phx extension, for example player_controller.phx.
Use `Phenix.Cli emit-vm` to emit assembly and `Quill.Cli run-addressed`
to execute it. See the two-command example (VM repository, `README.md`).
The extension is a project convention and can also be used by other languages.

This document describes the agreed source language, not implemented capabilities.
Examples are source-language examples, not input accepted by the current assembler.
The current assembler remains specified in module-syntax.md (VM repository, `module-syntax.md`).
The AST foundation (VM repository, `phenix-ast.md`), scanner/lexer (VM repository, `phenix-lexing.md`), and
source parser (VM repository, `phenix-parsing.md`), name-resolution pass (VM repository, `phenix-name-resolution.md`),
and explicit type resolution (VM repository, `phenix-type-resolution.md`)
are the initial implementation slices.
They do not implement full language semantics or change runtime/opcode/binary
contracts or the VM 1.0 scope.

Rules below define the current subset. Excluded features are summarized under
[Deferred features](#deferred-features). Decisions that remain necessary before
implementation are isolated under [Open decisions](#open-decisions); they are not
implicitly settled by consolidation. API proposals live in
[standard-library-design.md](standard-library-design.md).

## Contents

- [Notation and naming](#notation-and-naming)
- [Lexical rules](#lexical-rules)
- [Modules, imports, and visibility](#modules-imports-and-visibility)
- [Types and values](#types-and-values)
- [Variables and scope](#variables-and-scope)
- [Initialization](#initialization)
- [Functions and calls](#functions-and-calls)
- [Classes and interfaces](#classes-and-interfaces)
- [Structs and enums](#structs-and-enums)
- [Properties](#properties)
- [Static members and constants](#static-members-and-constants)
- [Generic templates](#generic-templates)
- [Arrays and strings](#arrays-and-strings)
- [Conversions and type checks](#conversions-and-type-checks)
- [Operators](#operators)
- [Control flow](#control-flow)
- [Exceptions](#exceptions)
- [Function values and lambdas](#function-values-and-lambdas)
- [Iteration and cleanup protocols](#iteration-and-cleanup-protocols)
- [Using](#using)
- [Interpolation and formatting](#interpolation-and-formatting)
- [Library boundary](#library-boundary)
- [Deferred features](#deferred-features)
- [Open decisions](#open-decisions)

## Notation and naming

Examples in separate snippets are independent unless stated otherwise. Small
fragments may assume typed values or imported APIs described in their surrounding
text. Ellipses in grammar notation denote omitted material, not a language token.
Unless a snippet is a complete module, statements belong inside a function and
member fragments inside a class/struct. Names such as start, recover, and acquire
stand for ordinary user/library functions, not additional prelude APIs.
Error examples are marked explicitly.

Naming is **provisional style guidance**, not compiler enforcement. It may be
revisited; an otherwise valid identifier is never rejected for its casing.

| Kind | Style | Example |
| --- | --- | --- |
| Module, class, struct, interface, enum | PascalCase | Game, PlayerController, MovementMode |
| Function, method, property, field, local, parameter | snake_case | take_damage, current_health |
| Constant, enum member | UPPER_SNAKE_CASE | MAX_HEALTH, MovementMode.RUNNING |
| Generic parameter | Short capitals or descriptive PascalCase | T, K, V, ElementType |
| Source file | snake_case basename, .phx extension | player_controller.phx |

Leading underscores have no implicit visibility meaning. Existing VM/assembler
naming and runnable assembler examples are independent of this convention.

## Lexical rules

- Source is UTF-8, optionally with a leading BOM. Malformed source encoding is an error.
- Identifiers match `[A-Za-z_][A-Za-z0-9_]*` and are case-sensitive.
- Whitespace and newlines separate tokens but do not terminate statements.
- Simple declarations/statements end with semicolons. Control-flow bodies require braces.
- `//` begins a line comment outside literals. Block comments are not in this subset.
- Keywords are reserved; there are no contextual keywords or preprocessing directives.
- Choose the longest matching operator token. A type parser can consume a shift
  token as closing generic brackets in a known type-argument context.

The reserved control/declaration words are:

```text
module import entry as public internal private protected
class struct enum interface extends implements abstract virtual override static
fn constructor prop get set self base let var const
if else while for foreach in switch case default break continue return
try catch throw finally using new cast is where notnull
true false null
```

Primitive spellings/aliases, including string and void, are built-in type names,
not keywords. They lex as Identifier and use the same named-type grammar as user
types. Binding resolves their compiler-known identities and rejects declarations
that redeclare or shadow them. Core prelude identities remain protected too; removing
keyword status does not make built-in names available for user declarations.
True, false, and null remain literal keywords. `as` serves both import aliases and safe reference conversion; surrounding
syntax distinguishes them. Deferred features do not acquire syntax merely because
another language uses a similar keyword.

### Numeric literals

Start with decimal integers and decimal/exponent floating literals:

```text
42
1.5
1e3
1.0e-3
```

A fractional part requires digits on both sides of its dot; an exponent requires
digits. `.5` and `1.` are invalid. Leading + and - are unary operators, not part
of number tokens; an exponent sign belongs to its floating token.

Without expected type context, integer literals are int and floating literals
are double. An integer literal outside int range requires an explicit type context.
A numeric annotation can directly type a representable literal, including its
unary sign; this permits the minimum signed integer.

```text
let count = 42;                    // int
let speed = 1.5;                   // double
let fine_speed: float = 1.5;
let population: long = 9000000000;
let alpha: byte = 255;
```

Fractional/exponent literals cannot directly initialize integers. Contextual
floating literals may round but finite literals must not overflow their target.
This literal exception does not apply to named constants or completed arithmetic
expressions. Hex/binary numerals, separators, and type suffixes are deferred.

### Character and string literals

Characters use single quotes; strings use double quotes. A char literal must
decode to exactly one UTF-16 code unit. A string may contain any number of units.

```text
let initial = 'A';
let newline = '\n';
let omega = '\u03A9';
let greeting = "Hello, 世界";
let smile = "\U0001F600"; // Two UTF-16 code units
```

Both literal forms recognize:

| Escape | Value |
| --- | --- |
| `\\` | Backslash |
| `\'` | Single quote |
| `\"` | Double quote |
| `\0` | U+0000 / embedded NUL |
| `\a`, `\b`, `\f` | Alert, backspace, form feed |
| `\n`, `\r`, `\t`, `\v` | Line feed, carriage return, tab, vertical tab |
| `\uHHHH` | Exactly four hex digits: one UTF-16 code unit |
| `\UHHHHHHHH` | Exactly eight hex digits: one Unicode scalar |

Hex digits are case-insensitive; u/U are distinct introducers. A U escape must
be within U+0000..U+10FFFF and outside the surrogate range. Above U+FFFF it produces
two units and therefore cannot form a single char literal. A u escape may represent
an isolated surrogate. Equivalent scalar/pair spellings yield equal string contents.

Direct Unicode text is allowed where the resulting literal length permits it.
`'😀'` is invalid; `"😀"` has length 2. No normalization is performed. Isolated
surrogates are preserved in memory; external encoding policy is a separate issue.

Unknown/incomplete escapes, unterminated literals, invalid char lengths, and raw
CR/LF/NEL/Unicode line or paragraph separators inside literals are errors. Use
escapes for line breaks. Embedded NUL contributes to length; strings are not
null-terminated C strings. Escapes apply only inside literals. Comment markers
inside literals are text.

## Modules, imports, and visibility

```text
module Game;

import Physics;
import Rendering as R;

public class Player {
  public var body: Physics.Body;

  public constructor(body: Physics.Body) {
    self.body = body;
  }
}
```

Every file begins with `module Name;`, then imports, then declarations. Initial
module names are simple identifiers. Multiple explicitly supplied files can form
one module; declarations merge independently of file order. Duplicate type/constant
names and duplicate callable signatures are errors. File paths create no namespaces.

Top-level declarations are types, free functions, and constants. Mutable module
globals, top-level executable statements, nested types, and partial types are excluded.
Use static fields for shared mutable state.

### Imports and lookup

- `import Physics;` binds Physics; `import Rendering as R;` binds only R.
- Imports are file-scoped, qualified, non-transitive, and not re-exported.
- External references require an import and use `Physics.Body`, `R.Texture`,
  or `Physics.step(...)`. Same-module declarations can be unqualified.
- Aliases are source-only; references retain the real module identity.
- Duplicate import bindings, including identical repeated imports, are errors.
  Aliases cannot collide with declarations in the merged module or core names.
- A qualified call searches that module/type's overload group, not unrelated imports.
- A public API can expose another module's public type, but callers must import
  that module if they spell its type.

Modules have unique loaded identities across native and bytecode modules. Type
identity includes its declaring module, not just its name.

### Visibility

| Declaration | Allowed visibility | Default |
| --- | --- | --- |
| Top-level type/function/constant | public, internal | internal |
| Class member | public, internal, private, protected | private |
| Struct member | public, internal, private | private |
| Interface contract member | public only | public |
| Local binding | None | Lexical scope |

Internal means the same source module across all its files. Private means the
declaring type. Protected permits derived-class code, initially through self/base
rather than arbitrary base-typed objects. Containing-type accessibility bounds
member accessibility. Public signatures cannot expose less-accessible types,
including through bases, interfaces, generic arguments, and constraints.

Overrides preserve visibility and parameter names. Interface implementations must
be public. A template uses its definition's access rights, never privileges from
the instantiation site.

The fixed Core prelude supplies primitive names/aliases, string, Exception and
required runtime failure types, and the five iteration/cleanup interfaces below.
These identities cannot be shadowed. Core is a reserved module identity;
`import Core;` enables qualified access to the same API. Other library types
require imports; there is no implicit List, Dictionary, or universal Object type.

Importing alone executes no user code. There is no separate source module
initializer in this subset; static state follows type initialization.

### Entry and hosting

`entry main;` selects a free no-argument function with void or a value return.
The name main is not reserved. A library or host-driven script needs no entry;
the host may invoke exported functions/methods for game lifecycle behavior.
Do not add executable module statements to implement hosting.

### Initial build and loading model

Compile the complete source dependency graph for the requested program before
execution. Start from the root module and follow its imports recursively; this
does not mean compiling unrelated projects or every installed library. Native
modules supply registered metadata/bindings rather than source to compile.

1. Resolve the root module and all transitive imports.
2. Collect declarations and check references, signatures, visibility, and types
   across the build graph. The C# project compiler rejects source import cycles,
   including self-imports, with a diagnostic at the closing import.
3. Compile all source modules in that graph, including required concrete generic
   specializations with template definitions available to the same build.
4. Link references and validate/load the resulting program before invoking its
   entry or a host-selected callable. Compilation/link/validation failure prevents
   execution of the requested program.

Initially rebuild the graph for each build request. Do not add source compilation
on first runtime call, incremental compilation, persistent artifact caches, or hot
reload yet. Measure real build costs before selecting an optimization. Compilation
and loading do not execute user code; static initialization retains its confirmed
first-access behavior.

Modules remain naming, visibility, and output boundaries even though the build sees
all their source together. Existing VM lazy loading of already compiled modules
does not imply on-demand source compilation. The exact output packaging, loading
API, and native binding contract remain implementation-design decisions.

## Types and values

| Source spelling | Equivalent | Meaning |
| --- | --- | --- |
| int | i32 | Signed 32-bit integer |
| long | i64 | Signed 64-bit integer |
| float | f32 | IEEE 754 binary32 |
| double | f64 | IEEE 754 binary64 |
| byte | u8 | Unsigned 8-bit integer |
| bool | — | true or false |
| char | — | Unsigned UTF-16 code unit, 0..65535 |
| string | — | Immutable managed text reference |
| void | — | No return value; not a storable type |

Aliases are identical types across platforms, not distinct overloads or runtime
identities. Enums and structs are value types. Classes, interface references,
arrays, strings, and function values are reference types.

Syntax retains the written identifier (int versus i32, for example). The semantic
built-in type catalog maps both to the same type; the lexer does not canonicalize
names or decide whether an identifier denotes a type. Void is likewise a built-in
name whose non-storable restrictions are semantic checks, not special type grammar.

| Operation | Value type | Reference type |
| --- | --- | --- |
| Assignment/ordinary argument/return | Copies the value | Copies the reference |
| Parameter rebinding | Changes the local parameter | Changes the local reference |
| Member mutation | Changes the particular stored value | Changes the shared object |

Copying a struct copies its fields by their normal semantics. Reference fields
still share objects; copying is not deep cloning. No explicit ref/out/in parameter
mode is in this subset.

Managed objects, arrays, strings, and closure environments are garbage-collected,
including unreachable cycles. GC does not replace explicit release of engine/native
resources. No collection timing or pause-free execution guarantee is made.

### Type notation and nullability

- `T[]` is an array; `T?` allows null.
- Types are non-null by default. Nullability violations are compile errors.
- Nullable values contain either a copied value or no value; nullable references
  contain a reference or null. Nullable value types do not become classes.
- `Player?[]` is an array of nullable players; `Player[]?` is a nullable array of
  non-null players. `Player?[]?` combines both.
- Function types are `fn(ParameterTypes): ReturnType`. Group type syntax when
  needed: `(fn(int): int)?` is a nullable function, whereas `fn(int): int?`
  returns nullable int. `(fn(int): int)[]` is an array of function values.
- Named generic types use `Box<int>`. Generic arguments are invariant.
- Reject void variables/elements/arguments, void?, and repeated source nullable
  suffixes. Substituting an already nullable T into T? retains one nullable layer.

T converts to the same T?. Null converts to nullable types but has no independently
inferable type. Initial nullable lifting does not compose numeric widening with
wrapping; convert a checked non-null value in a typed intermediate if needed.

```text
var target: Player? = null;
let invalid = null; // Error: no inferred type
```

### Null flow and operators

The compiler tracks direct null/type checks on locals and parameters across branches,
early returns, and short-circuit logic. Reassignment or captured mutable storage
invalidates facts as appropriate. Repeated property/field/element reads are not
assumed stable; save a local snapshot before checking.

```text
fn damage_if_present(player: Player?): void {
  if player == null {
    return;
  }
  player.damage(10);
}
```

`left ?? fallback` evaluates left once, evaluates fallback only for null, and
initially requires T? on the left and a value assignable to non-null T on the right.
It yields T and associates right-to-left.

`receiver?.member` and `receiver?.method(...)` skip the access and call arguments
for null. A non-void result is nullable without double-wrapping; a void call is
a statement. Further nullable receivers each need their own ?. Conditional
assignment, conditional indexing, and conditional function invocation are excluded.

Nullable equality initially supports null tests only. Check/coalesce before general
arithmetic or comparing underlying values. There is no null-forgiving escape.

## Variables and scope

```text
let maximum = 100;
var score: int;
score = 0;
var target: Player? = null;
```

- `let name [: Type] = expression;` requires initialization and forbids rebinding.
- `var name [: Type] [= expression];` permits reassignment. Without an initializer
  it requires a type and assignment before use.
- One binding per declaration. Inferred types are fixed; assignment does not change them.
- Ordinary function/lambda parameters are initialized mutable local bindings.
- Const denotes compile-time data, not runtime let.
- Fields use var or const; let fields are not included.

A let-held reference may expose mutable object/array contents. A let-held struct
rejects direct field/property writes; method calls operate on a defensive copy.
Copy it into var to retain changes. Neither rule implies transitive immutability.

Each brace block introduces scope. A local is visible after its initializer or
uninitialized declaration, never in its own initializer. No hoisting. Reject
duplicate names and shadowing of enclosing locals/parameters, including lambda
parameters; disjoint sibling scopes can reuse names.

Parameters may share names with fields. Expression lookup prefers the local;
use self.member, DeclaringType.member, or CurrentModule.member to qualify another
declaration. Reject shadowing visible type/type-parameter names, import aliases,
and reserved core names.

For header locals span the header/body; foreach bindings span one iteration.
Switch sections and catch handlers have distinct scopes. Finally cannot see a
catch's locals. Closures can retain storage beyond lexical scope.

A variable may be read only if assigned on every reachable incoming normal path.
Locals have no automatic defaults, even nullable locals. Compound assignment first
reads its target. A possibly zero-iteration loop cannot prove a later assignment.
Initially track whole struct locals, not per-field initialization.

## Initialization

| Type | Implicit field/array-element default |
| --- | --- |
| Numeric | Zero |
| bool | false |
| char | U+0000 |
| Enum | Underlying int zero, even unnamed |
| T? | null |
| Struct | Recursive defaults only when every field is defaultable |
| Non-null class/string/array/function reference | No default |

Zeroed VM storage alone is not a valid source-level non-null reference.
Struct defaultability depends on field types, not on available constructors.

Explicit field/auto-property initializers use assignment/nullability rules.
Otherwise use a valid type default or establish a constructor obligation.
Every successfully completing constructor path, including return;, must satisfy
all its declaring type's obligations. Throwing paths produce no object/value.
The base constructor satisfies its own obligations; a derived constructor cannot
repair an invalid base.

Direct writes to fields or auto-properties count. Custom setters/helper calls
are not proof that backing fields were initialized. Before required initialization
completes, reject reads of uninitialized members, calls on self to instance
methods/custom accessors, and publishing self. Virtual/interface calls on self
remain forbidden throughout construction. No instance initializer may access self.
Exact checking machinery for these rules is an implementation prerequisite.

## Functions and calls

```text
fn add(left: int, right: int): int {
  return left + right;
}
```

Parameters and declared return types are explicit. Named functions have block
bodies; void functions use return; or complete normally. Value-returning functions
must return a value on every normally completing path.

Evaluate an instance receiver/function value first, then supplied arguments once
in source order. Rebinding a parameter never replaces the caller's variable.

### Named and default arguments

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

Virtual defaults come from the statically selected declaration; overrides inherit
and cannot redeclare them. An interface may declare defaults; its implementation
may omit them or declare identical ones. Direct implementation calls use that
declaration's own defaults/names; interface calls use the interface declaration.

### Overloads

Free functions, methods, and constructors can overload. Signatures distinguish owner,
name, generic arity, and ordered parameter types after alias/parameter-name
normalization. Return type, parameter names, defaults, constraints, or static/instance
status alone cannot distinguish overloads. Reference nullability alone is not
an overload distinction; nullable value types differ from their underlying values.

For each call:

1. Gather accessible same-name candidates and check explicit generic arity if given.
2. Map positional/named arguments per candidate; discard invalid bindings/counts.
3. Infer generic arguments independently per candidate; check declared constraints.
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
names, defaults, or explicit type arguments first; otherwise use a typed intermediate.

Methods may overload within one owner. Do not add a new signature that hides an
inherited class name; overrides match inherited signatures. Interface requirements
merge by signature; incompatible returns on the same signature are errors.

## Classes and interfaces

```text
interface Damageable {
  prop health: int { get; }
  fn damage(amount: int): void;
}

abstract class Actor {
  public virtual fn update(dt: float): void {
  }
  public abstract fn reset(): void;
}

class Player extends Actor implements Damageable {
  public prop health: int { get; private set; } = 100;

  public fn damage(amount: int): void {
    self.health -= amount;
  }
  public override fn update(dt: float): void {
    base.update(dt);
  }
  public override fn reset(): void {
    self.health = 100;
  }
}
```

A class extends at most one class and implements multiple comma-separated interfaces.
Extends precedes implements. Interfaces may extend multiple interfaces. Reject cycles.
Interfaces have public signatures/properties, no fields, constructors, default bodies,
or static members. Explicit public is allowed but redundant.

Ordinary methods are non-virtual. Virtual methods admit exact-signature overrides
marked override; no return covariance or implicit hiding. Abstract methods have
semicolon signatures, require an abstract class, and are implicitly virtual.
Concrete classes implement every inherited abstract/interface requirement.

Public ordinary/inherited methods may implement interfaces; calls through interfaces
dispatch to the actual class's implementation. A single member can satisfy matching
contracts. Virtual implementations continue to honor overrides. Properties remain
non-virtual but can satisfy interface contracts.

Self denotes the current object. Base.method(...) selects the accessible base body
without redispatch; base is not a value. Derived-to-base/interface upcasts preserve
identity. Static type determines visible members; runtime class determines virtual/
interface dispatch.

### Class constructors

```text
class ActorName {
  public prop name: string { get; }
  public constructor(name: string) {
    self.name = name;
  }
}

class NamedPlayer extends ActorName {
  public constructor(name: string): base(name) {
  }
}
```

Constructors use constructor(parameters), have no return type/name, are not inherited,
and cannot be virtual. They may overload and use defaults/named arguments.
There is no constructor-to-constructor chaining within one type.

Without user constructors, synthesize a public parameterless constructor only when
base access and initialization obligations are valid. Any declared constructor
suppresses synthesis. Omitted base initialization means base(), resolved as an
ordinary constructor call including any applicable defaults; an explicit base
initializer on a root class is an error. Base arguments cannot use self.

After argument evaluation and type initialization, run base construction, this
class's field/auto-property initializers in source order, then its constructor body.
This ordering is explicit and need not match every C# initialization detail.
Failed construction produces no usable result; no finalizer/destructor cleanup
is implicitly added.

## Structs and enums

### Structs

```text
struct Vector2 {
  public var x: float;
  public var y: float;

  public constructor(x: float, y: float) {
    self.x = x;
    self.y = y;
  }

  public fn translate(dx: float, dy: float): void {
    self.x += dx;
    self.y += dy;
  }
}
```

Structs are values with fields, methods, properties, and parameterized constructors.
They have no inheritance, protected/abstract/virtual members, interfaces, or boxing
in this subset. Generic structs follow template specialization.

Methods on writable local/parameter/field/array-element storage can modify that
stored struct through an implicit call-duration receiver alias. Calls on let-bound
values, temporaries, and struct-valued property results use a defensive copy.
This is not a source ref parameter or raw pointer.

Declared constructors may overload and require at least one parameter. Parameters
may have defaults, which the caller supplies for omitted arguments.
Default-initialize valid fields, then require assignments to remaining
fields. Struct instance field/auto-property initializers and user parameterless
constructors are excluded.

For defaultable structs, `new T()` uses recursive field defaults if no accessible
declared constructor accepts the empty argument list. A constructor whose
parameters all have defaults participates in overload resolution for `new T()`.
`new int()`, `new bool()`, and corresponding primitive/enum forms produce defaults.
Non-defaultable structs require complete declared construction.
Array slots use defaults only for defaultable element types.

### Enums

```text
enum MovementMode(value: int = 0) {
  IDLE;
  RUNNING { value: 1 };
  PAUSED { value: 10 };
}

let mode = MovementMode.RUNNING;
let raw: int = cast(mode);       // 1: declaration ordinal
let external = MovementMode.PAUSED.value; // 10: ordinary metadata
let unnamed: MovementMode = cast(99);
```

Each enum is a distinct int-backed value type. Members are ordered: their identity
is their zero-based declaration ordinal. Members end with semicolons. A bare member
or an empty metadata block uses the declared defaults. Duplicate member names and
ordinal int overflow are errors. There are no explicit member ordinal assignments
and no numeric aliases. Reordering members changes their ordinal identities.

An optional parenthesized header declares typed, public, read-only metadata
properties shared by every member. Member blocks supply named metadata values;
omitted fields use header defaults. A field without a default must be supplied by
every member. Values must be compile-time constants compatible with their declared
types, using the existing constant-expression rules. Unknown or duplicate field
names are errors; members cannot introduce extra fields. Metadata is immutable and
does not participate in enum identity, equality, casts, or switch matching.

```text
enum TokenKind(
  name: string = member.name,
  precedence: int = 0,
  text: string? = null
) {
  IDENTIFIER;
  NUMBER {};
  PLUS     { precedence: 90, text: "+" };
  MULTIPLY { precedence: 100, text: "*" };
}

let token = TokenKind.PLUS;
let spelling = token.text;         // "+"
let priority = token.precedence;   // 90
let declared_name = token.name;    // "PLUS"
```

`member.name` is a special expression in metadata header defaults, evaluated for
each member to its exact declared spelling. It does not introduce general
reflection. The names name, precedence, text, and value are ordinary metadata
property names, not reserved enum fields. If an external numeric value is needed,
declare a value field and write `{ value: 10 }`; it does not change the ordinal.
Different members may have the same metadata value while remaining distinct.

Zero is the default even when unnamed; new MovementMode() produces zero. Every
representable int may be stored, not just named values. Same-enum ==/!= compares
values. Explicit contextual int/enum casts do not validate membership. No implicit
integer conversion, cross-enum cast, arithmetic, ordering, or flags operators.

Metadata access for unnamed ordinal values remains an open decision; no fallback
metadata or runtime failure behavior is implied. This design replaces explicit
enum initializer syntax in the language specification only. AST, parser, and
semantic support for metadata headers/member blocks are not implemented yet.

## Properties

```text
public prop score: int { get; set; } = 0;
public prop health: int { get; private set; } = 100;
public prop name: string { get; }
```

Auto-properties generate storage; get-only auto-properties allow direct writes in
the declaring type's constructor. They obey defaultability/definite initialization.
Class auto-properties may have initializers; struct instance initializers are excluded.
Getter-only does not freeze reference-valued results.

```text
private var current_health: int = 100;

public prop health: int {
  get {
    return self.current_health;
  }
  set {
    self.current_health = value;
  }
}
```

Custom properties generate no backing field. Getters return the property type;
setters return void with an implicit parameter value that cannot be redeclared.
Accessors are ordinary code and may allocate, call callbacks, or throw. They are
not implicitly pure. Accessing the property inside its own accessor invokes it
again; use explicit backing fields.

Require get first, then optional set; no duplicate/write-only accessors or mixed
automatic/body forms. Declaration ends at } unless followed by an initializer and ;.
Custom getters cannot be assigned even by constructors.

Accessors inherit property visibility. On public properties allow private/protected/
internal set; on protected/internal properties allow private set. Other combinations
and getter-specific visibility are excluded.

Properties are not addressable fields. Reading a struct result copies it:
object.position.x = ... is rejected; read-modify-assign the whole property.
Struct receiver accessor execution follows writable receiver/defensive-copy rules.

Interface properties declare get/set requirements without storage/modifiers/bodies.
A public readable implementation satisfies get-only even if it has an additional
setter. Required setters must be public. Property types match exactly.

## Static members and constants

### Static members

```text
class GameSettings {
  public const MAX_PLAYERS: int = 8;
  public static var difficulty: int = 1;
  public static prop title: string { get; set; } = "Arena";

  public static fn reset(): void {
    GameSettings.difficulty = 1;
  }
}
```

Classes/structs can declare static var/fn/prop members. Access through the declaring
type, not an instance or derived-name alias. Static methods/accessors have no self/
base and cannot be virtual/abstract/override or implement instance interfaces.
Ordinary visibility, overloads, defaults, names, and property restrictions apply.
Static getter-only auto-properties need an initializer or valid default; instance
constructors cannot satisfy their obligations.

Each canonical generic specialization has separate static storage. Before first
non-constant static access, static method-group acquisition, or class construction,
initialize the base type, then declared static storage in source order. Struct user
constructor calls also trigger initialization; implicit value defaulting alone does not.

Non-defaultable static storage requires declaration initializers. Initializers may
allocate/call other code but cannot access self. Reentry to an initializing type,
including same-type helper/member access, raises InvalidOperationException.
Use constants or external helpers instead of observing partial static state.

Initialization completes once per type per session. Failure marks that type failed;
later access retains the failure/initialization trace instead of retrying side effects.
Reset discards session static state. Static references are GC roots. No static
constructor, thread-safety promise, or automatic resource disposal is introduced.

### Constants

```text
const TICKS_PER_SECOND = 60;
const GREETING: string = "Hello";
```

Constants can be module, class/struct, or local declarations. Type-member constants
are implicitly type-owned; redundant static const is rejected. Initializer required;
type annotation optional when independently inferable.

Constant values are numeric/bool/char/enum/string values or typed null for nullable
types. No non-null objects/arrays/functions or arbitrary constructed structs.
Constant expressions can use literals, constants/enum members, grouping, supported
pure unary/binary operators, and contextual numeric/char/enum casts. Calls, properties,
indexing, new, interpolation, assignment, and runtime reads are not constant expressions.
Reject dependency cycles and invalid checked operations at compile time.

Constants retain their types: a named int constant is not a direct byte literal.
Reading a constant does not initialize its declaring type. Exported constants are
compiled into callers; changed values require caller recompilation.

## Generic templates

```text
class Box<T> {
  public prop value: T { get; set; }
  public constructor(value: T) {
    self.value = value;
  }
}

fn identity<T>(value: T): T {
  return value;
}

let box = new Box<int>(42);
let inferred = identity(42);
let explicit_value = identity::<int>(value: 42);
```

Types/functions/methods may declare type parameters. Compile reachable concrete
specializations; execute their bytecode in the interpreter. This is not a JIT.
Canonical aliases reuse one specialization; concrete type identities remain distinct.
Arguments are invariant and type-only; void arguments are invalid.

Type construction requires explicit arguments. Function inference matches independently
typed argument shapes with parameter shapes, requiring exact consistent candidates.
No common-base/numeric-promotion search, return-target inference, or inference from
omitted defaults. Infer known arguments first, then check contextual ones.

Explicit function arguments use ::<Types>(...). Bare identity<int>(42) is not a
generic call in this subset. Removing :: is a future syntax preference, not an
alternative accepted form. Nested type closers are handled in type context without
name-dependent expression parsing.

### Optional constraints

```text
fn create<T>(): T
where T: class, new() {
  return new T();
}
```

| Constraint | Requirement |
| --- | --- |
| class | Non-null reference type, including interface/array/string/function references |
| struct | Non-nullable value type |
| notnull | Non-nullable storable type |
| Base class | Non-null type assignable to that class |
| Interface | Non-null implementing class/interface type |
| new() | Concrete class with an accessible public parameterless constructor |

Where clauses follow return types or inheritance lists. One clause per parameter;
all listed requirements must hold. A category/base constraint comes first,
interfaces next, new() last. Reject duplicate/conflicting/redundant combinations.
New() requires an actual zero-parameter constructor, not merely a constructor
callable with omitted defaults. It initially accompanies class or a base class and excludes value types,
arrays, strings, interfaces, and abstract classes.

Constraints validate after inference and do not infer missing arguments. They are
optional admission contracts, not operation gates:

```text
fn create_unconstrained<T>(): T {
  return new T();
}
```

This succeeds for concrete accessible construction, including defaultable values,
and fails for an unsupported specialization. The narrower class-only new() constraint
does not change unconstrained construction semantics. Struct alone does not guarantee
recursive defaultability.

Check type-independent errors once, then concrete operations, access, conversions,
nullability, layout, and initialization per instantiated body. A selected body's
failure is an error, not fallback to another overload. Constraints do not introduce
operator overloading or private access.

Reusing a registered specialization permits ordinary recursion; reject unbounded
type-argument growth with compiler limits. Retain concrete metadata/GC maps and
virtual/interface relationships. The initial full-graph build has all dependency
template definitions available; cross-module specialization ownership/identity and
output packaging still need the build contract listed under Open decisions.

## Arrays and strings

### Arrays

Arrays are non-null-by-default mutable references with fixed length, zero-based
int indices, and read-only int length. Bounds checks raise IndexOutOfRangeException.
Array equality is identity; arrays are invariant.

```text
let scores = [1, 2, 3, 4, 5]; // int[]
let typed_scores: int[] = [];
let zeroes = new int[3];
let names = new string[count] { i => "Unknown" };
```

This subset exposes one-dimensional arrays. Multidimensional/jagged construction
and iteration are not implied by existing VM rank support.

New T[length] requires defaultable T, even for a statically zero length. Negative
constant length is a diagnostic; negative dynamic length raises ArgumentOutOfRangeException.
Use typed [] for empty arrays of non-defaultable elements.

Literals create new arrays, evaluate elements once in source order, and store using
normal assignment rules. Typed arrays supply element context; independently typed
uniform elements infer T[]. Mixed inferred element types and untyped empty/null-only
literals require explicit context. Trailing commas are allowed.

Indexed creation is new T[length] { index_name => expression }. Evaluate length once,
then the expression once per index in increasing order. The index is a read-only
int binding; T supplies expression context. Zero length evaluates no elements.
Use a helper call for complex initialization; this is not a general lambda.

Only publish the array when all entries succeed. On failure stop, propagate, retain
prior side effects, and produce no array result. Already allocated objects become
GC-eligible when unreachable; native release is not automatic.

Nullable element arrays may be filled incrementally but never change their static
element type. New Player[count] cannot expose unset non-null entries; use literals
or indexed creation. Allocation does not automatically construct one object per slot.

Struct array reads/stores copy values. Direct writes to fields of writable array
elements modify those stored elements. Class/reference elements share objects.
Explicit library copying produces a new array with normal element copies, not clones.

### Strings

Strings are immutable managed references. Length/indexing use UTF-16 code units;
indexing returns char with bounds checks. Indexed assignment is a compile error.
Assignment shares the value safely because contents cannot mutate.

String + requires two non-null strings and concatenates without mutating either.
No automatic number/char formatting through +. Equality is ordinal case-sensitive
contents, not reference identity. Interning/reuse is not observable behavior.
Empty string differs from null; nullable text is string?.

## Conversions and type checks

### Numeric conversions

Identity conversions always work. Other implicit numeric conversions are:

| From | To |
| --- | --- |
| byte | int, long, float, double |
| int | long, float, double |
| long | float, double |
| float | double |
| double | None |

These apply to assignments, arguments, returns, and element stores. Integer-to-float
conversion may lose precision. Floating conversion rounds to nearest, ties to even.
Direct representable literal context is separate from conversion of a typed value.

Use cast(value) for explicit conversions between numeric types. Its target must come
from a typed binding/assignment, declared parameter/return, or typed element. It
does not infer its own destination or take context through arbitrary arithmetic.

```text
let whole: int = cast(3.9); // 3
let invalid = cast(3.9);   // Error: no target
```

Numeric-to-integer conversion is checked. Integer casts must fit the destination;
float-to-integer truncates toward zero then checks range. NaN/infinity fail.
Double-to-float can round, underflow, or overflow to infinity.
The operand is typed independently of the cast destination; the destination does
not retroactively give an otherwise untyped/out-of-range operand a different type.

Char/int casts are explicit, exact char-to-int and checked int-to-char over
0..65535 including surrogates. Enum/int casts preserve any representable underlying
value without member checks. Other char/enum numeric conversions use an int
intermediate; no direct cross-enum casts.

No numeric bool conversion, string parsing, boxing, bit reinterpretation, or pointer
conversion is implied. Text parsing is a library operation.

### Reference conversions

Derived-to-base/implemented-interface conversions are implicit and preserve identity.
Interface-to-parent-interface conversion is implicit. Nullable widening must not
discard nullability; a nullable source cannot become non-null without a check.

| Form | Behavior |
| --- | --- |
| value is Type | bool runtime compatibility test; null gives false |
| value as Type | Type?; null or incompatible object gives null |
| cast(value) with reference target | Same reference if compatible; otherwise InvalidCastException |

Is/as targets use non-null class/interface type spellings, including concrete generic
types. Reject is/as nullable targets. Successful is tests narrow local/parameter
flow; they do not stabilize repeated property/field/element reads.

Cast targets come from context. A nullable reference target accepts null, but an
incompatible non-null object still throws. Nullable input to a non-null target
without a flow check is a compile error, not a null-forgiving cast.

Unrelated class pairs are statically impossible under single inheritance and are
rejected. Class/interface and interface/interface conversions check runtime metadata.
Array/string/function conversions beyond their established type rules, generic
covariance, struct boxing, and general patterns are not introduced.

## Operators

Operators are fixed built-ins. Assignments and increments are statements, not
expressions yielding values.

| Operator | Meaning |
| --- | --- |
| Unary +, - | Numeric; byte promotes to int |
| +, -, *, / | Numeric, or string/string + |
| % | Integers only |
| <, <=, >, >= | Numeric promotion or same-type char code-unit ordering |
| ==, != | Numeric, bool, char, string, same enum, compatible reference identity, null tests |
| ! | Bool negation |
| &&, \|\| | Short-circuit bool |
| &, \|, ^ | Integer bitwise or eager bool |
| ~ | Integer complement |
| <<, >> | Integer shifts; right operand int |
| is, as | Reference test/safe conversion |
| ?., ?? | Null-conditional access/coalescing |

For binary numeric arithmetic/comparison, choose double, else float, else long,
else int. Byte arithmetic produces int. Comparisons yield bool. Destination
types do not change a completed expression:

```text
let result: double = 5 / 2; // Integer 2, then converted to double
```

Use a floating operand to obtain 2.5.

Integer arithmetic +, -, *, negation, and division are checked; overflow raises
OverflowException. Division/remainder by zero raises DivideByZeroException.
Minimum signed divided by -1 overflows; its remainder by -1 is zero. Division
truncates toward zero; nonzero remainder has the dividend's sign.

Floating arithmetic follows IEEE 754. NaN is unequal to every value and ordered
comparisons with NaN are false. Signed zeros compare equal.

Integer bitwise promotion chooses long if present, otherwise int. Shifts promote
left byte to int, mask int counts to five bits/long counts to six, use signed
right shift, and discard left-shifted-out bits without arithmetic overflow.
Bool bitwise forms evaluate both operands; they never mix bool with numbers.

Class/interface equality remains identity; same-type arrays and ordinary library
class references follow identity too. There is no generated struct equality
or function-value equality. Nullable equality initially supports null tests only.

### Precedence

Highest to lowest:

| Level | Forms | Association |
| --- | --- | --- |
| Primary/postfix | Grouping, literals, names, new, cast, calls, indexing, ., ?., explicit generic calls | Chaining left-to-right |
| Unary | + - ! ~ | Right-to-left |
| Multiplicative | * / % | Left-to-right |
| Additive | + - | Left-to-right |
| Shift | << >> | Left-to-right |
| Relational/type | < <= > >= is as | No unparenthesized chaining |
| Equality | == != | No unparenthesized chaining |
| Bitwise AND | & | Left-to-right |
| XOR | ^ | Left-to-right |
| Bitwise OR | \| | Left-to-right |
| Conditional AND | && | Left-to-right |
| Conditional OR | \|\| | Left-to-right |
| Coalescing | ?? | Right-to-left |

Evaluate operands left-to-right except skipped short-circuit operands. Association
does not reorder side effects. Is/as parse type syntax on their right side.

### Assignment, compound assignment, and increment

Support =, +=, -=, *=, /=, %=, &=, |=, ^=, <<=, >>= and standalone prefix/postfix ++/--.
They require writable targets; properties also need accessible getters for read-modify-write.
Let/foreach bindings, getter-only properties, and conditional-access targets cannot
be assigned. Referenced contents may remain writable through let.

Plain assignment evaluates receiver/index components once, then the right side,
then stores without reading the old value. Compound assignment reads once before
the right side, performs normal promotion/operator behavior, then converts back
using explicit numeric conversion rules and stores once. Byte += int is legal but
checked to byte range. Operator failure skips the store; earlier side effects remain.
Custom setter failure does not promise rollback.

Increment/decrement adds/subtracts one with the same conversion-back behavior.
Prefix/postfix are equivalent because no result is exposed. They are legal as
standalone statements and for steps, not in expressions or call arguments.
String += requires string operands; bool &=/|=/^= is eager. No enum compound forms.

## Control flow

Conditions require bool; integers are not truthy. Blocks contain statements and
never yield their last expression.

### If, while, and for

```text
if ready {
  start();
} else {
  wait_for_player();
}

while active {
  update();
}

for (var i = 0; i < scores.length; i++) {
  scores[i] += 10;
}
```

If/else/while require braces; else if is allowed. For requires parentheses, two
semicolons, and braces. Initializer is one declaration/assignment/call; step is
one assignment/call/increment statement without an extra terminal semicolon.
Any header part may be omitted; an omitted condition means true.

Initialize once, test, execute body, step, repeat. Continue runs the step before
testing; break skips it. While continue retests its condition.

Break exits the nearest loop or switch; continue targets the nearest loop even
through a switch. Neither crosses a function/lambda boundary. Exiting protected
regions runs finally.

### Foreach

```text
foreach (player in players) { ... }
foreach (i, player in players) { ... }
foreach (key => player in players) { ... }
foreach (i, key => player in players) { ... }
```

The shapes above are grammar sketches. Names introduce fresh per-iteration
read-only bindings without let. Optional annotations attach to each name, such
as i: int or player: Player, and must match inferred types exactly initially.
Annotations never filter null/incompatible elements.

Evaluate the collection once. The i binding is a zero-based int ordinal, independent of keys.
Increment only when advancing; overflow is checked. Arrays use increasing int
indices for both key and ordinal. Library enumeration uses the protocols below.
Missing/ambiguous keyed support is a compile error based on static type.

Struct iteration values copy; reference values share objects. Mutating a class
object is allowed; directly modifying a struct binding is not. Array slot changes
before that slot is visited are observable. Interface collection order/mutation
policies belong to its implementation.

### Switch

```text
switch (mode) {
  case MovementMode.IDLE:
    start();
    break;
  case MovementMode.RUNNING:
  case MovementMode.PAUSED:
    update();
    break;
  default:
    throw new ArgumentOutOfRangeException("Unknown mode.");
}
```

Selector evaluated once; parentheses/braces required. Support byte/int/long/bool/
char/string/enums and nullable forms, not floating values or arbitrary objects.
Labels are compatible compile-time constants, including null only for nullable
selectors. Reject duplicate values after conversion to the selector type.
String matching is ordinal.

Consecutive labels share a section/scope; sections do not share locals. Every
reachable section end must exit with break/return/throw/outer-loop continue or
be unreachable. No implicit fallthrough. A final label cannot have an empty body.
Default is optional and unique; it handles null without a matching null case.
Without a match, continue after switch. No enum exhaustiveness requirement;
unnamed enum values are valid. Empty switch is allowed.

## Exceptions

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

Uncaught exceptions reach the host with original throw-site frames. Fatal VM/host
failures, termination, and exhausted host memory/stack have no guaranteed catchability
or finally execution. Compile errors and malformed modules are diagnostics, not
script exceptions. Native failures require deliberate translation.

Required failure categories retain these core names:

| Type | Cause |
| --- | --- |
| OverflowException | Checked arithmetic/cast range failure, non-finite float-to-int |
| DivideByZeroException | Integer division/remainder by zero |
| NullReferenceException | Defensive executed null dereference/throw-null fault |
| IndexOutOfRangeException | Array/string index outside bounds |
| InvalidCastException | Non-null incompatible reference cast |
| ArgumentException | Invalid API argument |
| ArgumentNullException | API explicitly rejects null |
| ArgumentOutOfRangeException | Numeric API argument/negative dynamic allocation size |
| InvalidOperationException | Invalid object/iterator state, initialization reentry |
| ObjectDisposedException | Resource contract prohibits use after disposal |
| FormatException | Invalid runtime format/text parsing syntax |

Normal script nullability errors are rejected before execution; defensive runtime
checks do not weaken that rule. The detailed Exception API and additional library
failure types remain separate library proposals.

## Function values and lambdas

```text
fn apply(value: int, transform: fn(int): int): int {
  return transform(value);
}

let twice: fn(int): int = (value) => value * 2;
let result = apply(21, (value) => value * 2);
var total = 0;
let add = fn (amount: int) => {
  total += amount;
};
```

Function values are managed references to a target/environment. Function types
are identical only for matching ordered types/return after alias normalization;
no variance/multicast or general function equality.

Invoke with positional arguments in full: function types carry no names/defaults.
A nullable function needs a check. Non-generic free/static function or bound class
method groups convert to an exactly expected signature; overload groups require
an exact unique match. Bound class targets remain alive. Standalone/generic method-
group inference and bound struct method values are excluded.

Contextual lambdas use (parameters) => expression/block. Parameter parentheses
are required; types infer from an expected function type or match exact annotations.
Without context, use fn (typed_parameters) [: ReturnType] => expression/block.

Standalone expression returns infer their independently known type. A block with
no value returns infers void; otherwise value returns require one exact type and
complete return paths. An explicit return annotation permits normal conversions
and target-dependent returns. No speculative lambda checking under multiple
overload targets or common-return-type search.

Expression-bodied void lambdas initially contain a void invocation; use blocks
for assignments/increments. Return exits the lambda. Bare rethrow requires its
own catch, and loop transfers cannot target the outer function's loops.

### Captures

Capture initialized locals/parameters and class self. Mutable bindings use shared
captured cells, surviving after the creating scope exits. Let captures cannot
rebind; referenced objects remain shared. For value snapshots copy into a fresh
let local before capture.

Each foreach iteration has fresh captured bindings. A for header has one binding;
use a body-local snapshot for per-iteration values. Do not trust captured mutable
null-flow facts inside closures/across calls that can mutate their cells.

Reject struct self/receiver-alias capture; explicitly copy self to a local first.
Class self capture follows constructor non-escape rules. Retained callbacks root
their targets and environments; unreachable cycles are collectable. They may allocate.
Native retention requires a VM-session lifetime contract and never permits invocation
after reset. Exceptions propagate through calls normally.

## Iteration and cleanup protocols

These five public Core interfaces have fixed identities recognized by foreach/
using. They are ordinary nominal generic interfaces, not structural method patterns.

```text
public interface IDisposable {
  fn dispose(): void;
}

public interface IEnumerator<T> extends IDisposable {
  fn move_next(): bool;
  prop current: T { get; }
}

public interface IEnumerable<T> {
  fn get_enumerator(): IEnumerator<T>;
}

public interface IKeyedEnumerator<K, V> extends IEnumerator<V> {
  prop key: K { get; }
}

public interface IKeyedEnumerable<K, V> extends IEnumerable<V> {
  fn get_keyed_enumerator(): IKeyedEnumerator<K, V>;
}
```

Factories return independent non-null cursors before the first element. Move_next
advances and returns availability; exhausted undisposed cursors keep returning false.
Reading current/key before successful advance or after exhaustion raises
InvalidOperationException. Accessors describe one position and do not advance it.
Dispose releases cursor-owned resources; using a disposed cursor raises
ObjectDisposedException. Idempotent dispose is recommended.

Value/index-value foreach forms use get_enumerator. Keyed forms use the distinct
get_keyed_enumerator factory, avoiding covariant-return/return-only overloads.
Read key then current once after successful advance. Generate fresh bindings;
T may itself be nullable.

After successful acquisition, wrap traversal in try/finally and call dispose once
on loop exit, including exhaustion, return, break, and exceptions. Failed acquisition
has nothing to dispose. Continue does not dispose early. Cleanup failure follows
finally replacement semantics.

Require a unique applicable protocol from the static collection type; no runtime
guessing of key support. User cursors are classes because struct interfaces remain
excluded. Arrays keep intrinsic indexed foreach without cursor allocation/disposal.
That does not imply automatic conversion of arrays to enumerable interfaces.

## Using

```text
using (let resource = acquire()) {
  use_resource(resource);
}

using let first = acquire_first();
using let second = acquire_second();
```

Scoped form requires parentheses/braces; using let declarations last to the end of
the enclosing block. Both initialize once, infer or accept an annotated type, and
create non-reassignable bindings under ordinary scope rules. An existing expression
form, using (resource) { ... }, captures the original result in a hidden local.
Rebinding an outer variable cannot change the disposed object.

The non-null resource type must implement IDisposable; nullable resources are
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
Host resource adapters must explicitly expose the script interface. Static resources
have no implicit session-disposal rule in this specification.

## Interpolation and formatting

```text
let message = $"Player {name} has {score} points.";
let position_text = $"Position: {x:F2}, {y:F2}";
let padded = $"Score: {score,6:D4}";
let braces = $"{{{name}}}";
```

Syntax: $"text {expression[,alignment][:format]} text". Evaluate each hole once,
left-to-right, formatting before the next. Failure stops and yields no result.
Null inserts empty text. Supported non-null values are primitives, strings, enums;
no automatic custom class/struct formatting.

Literal text uses normal escapes; {{/}} insert braces. Reject unmatched braces.
Parse hole expressions with proper nesting/quoted tokens; named-argument colons
inside calls are not format delimiters. A top-level comma/colon introduces alignment/
format. No target type is invented for cast(value).

Alignment is a signed decimal literal; positive right-aligns, negative left-aligns,
zero adds nothing. Count UTF-16 code units, pad spaces, never truncate; absolute
width is limited to 1024. Format is one static letter plus optional decimal precision
0..99, with no nested holes/escapes/whitespace.

| Format | Applies to | Meaning |
| --- | --- | --- |
| G | Numeric | General representation, no precision suffix |
| D / Dn | Integers/enums | Decimal, minimum digits excluding sign |
| X / Xn / x / xn | Integers/enums | Upper/lower hex, minimum digits |
| F / Fn | Numeric | Fixed fraction digits; F means F2 |

Default text is string contents, one char unit, lowercase bool, ungrouped decimal
integers, round-tripping general floats, and the enum member name for its ordinal or
decimal int when unnamed. Enum G and string/char/bool nonempty formats are excluded.
Nullable applicability is checked against its underlying type.

Formatting is invariant: ASCII digits, period decimal point, minus sign, no group
separators. Floating specials are NaN, Infinity, -Infinity; default negative zero
is -0. Fixed formatting uses ties-to-even on the represented value. Hex negatives
use int/long two's-complement widths, with padding but no truncation.

Interpolation is single-line, including holes; ordinary nested quoted literals
are allowed, nested interpolated literals are not. Runtime string assembly may
allocate; no custom interpolation handler or purity contract.

Supported non-null values expose to_string() and to_string(format_string) through
core-library/intrinsic adapters, without requiring Object. Constant invalid formats
are diagnostics; dynamic invalid formats raise FormatException. String no-format
conversion preserves its value. Exact shortest-float notation is an open formatter
detail; the behavioral contract above remains fixed.

## Library boundary

The language defines type/value semantics, syntax, checking, control flow, GC
requirements, and the five foreach/using contracts. It does not define container
storage or recognize collection names.

List, Dictionary, search/sort/comparer adapters, parsing, text builders, math,
I/O, subscription systems, and engine services belong in
[standard-library-design.md](standard-library-design.md). Collection indexer syntax
requires an extension contract before ordinary user types can implement it.
Equality/comparison interfaces remain unconfirmed library proposals and do not
change operators. Exception API details and non-required failure types remain
library proposals too.

## Deferred features

- Language-level events/signals; use callbacks or future library subscription APIs.
- Const parameters/receivers, const ref, explicit ref/out/in, reference returns/captures.
- Struct interfaces/boxing, generated structural equality, user operators/conversions.
- Virtual/abstract/static/explicit-interface properties, indexer declarations,
  init accessors, mixed auto/custom accessors, object initializers.
- Multiple class inheritance, sealed/reabstracted overrides, interface bodies/statics,
  generic virtual methods, extension methods, universal Object, reflection.
- Generic defaults/non-type/variadic arguments, user specializations, partial inference,
  constraints between parameters, operator constraints, runtime open generics.
- Raw pointers, unions as source types, C ABI declarations, extra primitive widths.
- Jagged/multidimensional array surface, slices, List-targeted literals, resizing arrays.
- Switch expressions/patterns/guards, goto/labels, ternary, assignment expressions,
  unsigned-right-shift, general nullable lifted operators, null-forgiving syntax.
- Local named functions, recursive lambda initialization, unparenthesized general
  lambdas, method-group inference, async/await, expression trees, function pointers.
- Raw/verbatim/multiline literals/interpolation, variable-length hex escapes,
  culture/custom formatting, Unicode identifiers, block comments.
- Static constructors/classes/imports/local storage, readonly fields, mutable module
  globals, top-level execution, namespaces, partial/nested types, wildcard imports.
- Variadic/spread/named-only arguments, positional-after-named calls, relaxed overload
  lookup, return-context overload inference, checked/unchecked mode switches.

## Open decisions

Enum metadata reads on unnamed ordinal values (including the default of an empty
enum) need a defined rule before implementation. Existing int casts still allow
unnamed values; metadata lookup must not silently invent a member.

These are specification/build/runtime prerequisites, not a request to add features:

1. **Constructor checking:** formalize receiver non-escape, member definite
   initialization, and the point at which non-virtual self calls become valid.
   The conservative restrictions in Initialization apply meanwhile.
2. **Nullable reference conversions:** complete the nullable-reference upcast/
   identity table, nested annotation compatibility, and static generic identity
   rules without relaxing non-null guarantees or invariance.
3. **Overload precision:** formalize equivalent/incomparable conversions and
   contextual-hole elimination so the stated algorithm handles all multiple-candidate
   cases deterministically; no speculative body/return-type selection.
4. **Build artifacts:** within the initial full dependency-graph build, choose
   specialization ownership/reachability, concrete type identity, duplicate linking,
   output packaging, and public/internal metadata/native bindings. Distribution of
   independently compiled reusable templates is deferred, not an initial requirement.
5. **Unicode representation:** current assembler scalar-char conversions and strict
   UTF-8 module strings do not represent all proposed UTF-16 surrogate values.
   Define lossless source constant/storage lowering without silently changing
   current binary/assembler contracts.
6. **Runtime architecture:** design GC roots/maps, value copying/receiver aliases,
   exception regions/unwinding, callback lifetimes, per-type initialization and
   failure/reset metadata, and validation of native non-null/type contracts.
7. **Core/library APIs:** approve the Exception base API/additional library types
   and decide indexer/equality/hash/format adapters before collection implementation.
8. **Formatter details:** fix deterministic general-float notation/exponent thresholds
   and external encoding of isolated surrogates.
9. **Toolchain identity:** package/resolver/version rules,
   entry/host ABI, and source diagnostics remain to be specified.

Implementation must follow compatibility.md (VM repository, `compatibility.md`) and assess VM gaps
explicitly. This source specification makes no claim that the existing assembler,
verifier, collector, module format, or interpreter already implements these rules.
