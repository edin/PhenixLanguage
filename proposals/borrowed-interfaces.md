# Struct interfaces and borrowed parameters

**Design proposal.** Each stage below can be evaluated separately.
The current [interface rules](../specification/13-interfaces.md#inheritance-and-generics)
remain in force until a stage is adopted. The examples describe proposed syntax.

## Intended behavior

```text
interface Serializable {
    fn serialize(): string;
}

struct Vector2(let x: int, let y: int) implements Serializable {
    public fn serialize(): string => "(${x}, ${y})";
}

fn encode<T: Serializable>(item: T) => item.serialize();
fn save(item: &Serializable): string => item.serialize();
fn forward(item: &Serializable): string => save(item);

fn example() {
    var point = Vector2(1, 2);
    let view: Serializable = point;
    point = Vector2(3, 4);
    let text = forward(view);                  // "(3, 4)"

    let temporary: Serializable = Vector2(5, 6);
    let other = save(temporary);               // "(5, 6)"
    let direct = save(Vector2(7, 8));          // "(7, 8)"
}
```

`encode(point)` takes a normal struct copy. `save(point)` borrows the
initialized local without boxing or copying its payload. `let copy = point`
still copies a struct. An ordinary `Serializable` parameter, field or return
requires a retainable reference. Struct conformance alone cannot supply one.

## Stage 1. Generic conformance

Permit `implements` after a struct name, type parameters and any primary
constructor. Check public instance signatures after generic substitution.
Start with bodyless methods and getter-only properties, including inherited
requirements. Require read-only implementations. Apply the existing
[field matching rules](../specification/13-interfaces.md#properties-and-fields).
Reject interfaces with setters, unsupported defaults or mutating
implementations in this stage.

An implementing struct satisfies an interface constraint and remains a
value type. Specialize `encode<Vector2>` to call the concrete implementation.
It needs no interface object or dynamic dispatch. Check that a constrained
body attempting to store `item` in an interface field fails for a struct
specialization. A `class` constraint continues to exclude structs.

**Decision point.** If constrained calls cover the use cases, this stage can
stand alone. It requires no new address lifetime rules.

## Stage 2. Synchronous borrowed parameters

Start with `name: &Interface` on ordinary functions. The caller passes a
normal argument. The compiler looks up the argument's interface implementation
and supplies a read-only view for the call. Allow forwarding only to another
compatible borrowed parameter. Reject every other use that could retain
the view. A class or existing managed interface reference can be passed
under the same restrictions without changing the caller's original binding.

`&` is a parameter modifier. It cannot appear in a field, return type,
type argument or local type annotation. It does not change bitwise AND.
The parameter cannot be rebound, optional or variadic. The modifier must
survive separate compilation. It cannot alone distinguish overloads or be
silently erased by converting a function to an ordinary callback. Initially
reject conversion of functions with borrowed parameters to function values.

Start with initialized, non-captured struct locals and ordinary by-value
parameters. Borrow a stable slot. For a constructor or function result,
evaluate once into a hidden local at the argument's position in source
order. Keep that storage alive through later argument evaluation, the call
and its cleanup, including exceptional exits. Never take an interior
address into a field, property result or collection element. Require the
caller to copy these into a local first.

A possible implementation passes a stable frame location and an immutable
method table for the concrete struct and interface. Test nested calls,
recursion and frame storage growth. A saved raw pointer into relocatable
storage is unsafe. Do not commit to a public layout or new VM operation
before measuring this path.

**Decision point.** Compare with ordinary struct copies and specialized
calls. Prototype `&Vector2` separately if direct read-only borrowing could
avoid large copies without interface dispatch.

## Stage 3. Local interface views

Inside a function, `let view: Serializable = point;` borrows the local
slot. Reassigning `point` changes subsequent reads through `view`.
Read-only access restricts writes through the view. It does not freeze
other aliases or objects reached through reference fields.

For `let view: Serializable = Vector2(1, 2);`, keep the hidden temporary
through the declaring block, including scope cleanup. It is initialized
once and never boxed. A borrowed parameter's origin remains in the caller.
An alias such as `let other = view;` keeps the original restrictions and
can only shorten the lifetime. A local initialized from an ordinary class
reference retains today's managed-reference behavior.

Use a conservative lexical check. Record the origin and end scope for each
borrowed binding. Only allow immutable local aliases, read-only interface
dispatch and synchronous forwarding. Reject mutable view locals, merging
borrowed and owned values through conditional expressions, and captures of
a borrowed source slot. No runtime lifetime test should be necessary.

**Decision point.** Keep borrowing limited to call arguments if local
aliases require general escape analysis or obscure which values can escape.

## Rejection tests

Assume `view` is a borrowed interface, `alias` is a local alias of it and
`retain` takes an ordinary interface parameter. Each example is a separate
compile-time error.

```text
return view;
holder.item = alias;
items.add(view);
retain(alias);
let boxed: object = view;
let dynamicValue: variant = view;
let callback = () => view.serialize();
let bound = view.serialize;
let metadata = view::serialize;
defer save(view);
```

Reject the same escapes through generic helpers, parent interfaces, casts,
closures, module storage, ordinary argument packing or deferred blocks.
A diagnostic should identify the borrow origin and the escaping use.
Returning an independently owned result such as `view.serialize()` is valid.

Check the receiver as well as arguments. A struct method cannot export
the borrowed location through `self`. A normal value copy of a struct is
independent of the borrow. Before admitting interface defaults or helpers,
verify they cannot retain, return or capture a borrowed `self` through
another call. Keep native borrowing disabled until bindings can enforce a
synchronous no-retention contract. Reject suspension with a live borrow.

## Prototype and adoption criteria

- Run accepted and rejected examples through both Phenix emitters. Include
  nested forwarding, a throwing later argument, early returns, cleanup,
  capture through aliases and mismatched separately compiled signatures.
- Compare direct calls, constrained generic calls, borrowed calls and the
  existing class interface path on the same work. Use a small vector and
  a 64-byte matrix, both pre-existing locals and temporary results.
- Measure compilation and preparation separately from steady-state calls.
  Record time per call, allocated bytes, live handles, peak stack bytes
  and generated specialization count. Verify equal results and zero
  additional managed allocations or boxed handles for the borrow itself.
- Record compiler checks, runtime changes and unsupported cases per stage.
  Adopt only stages with clear use cases, predictable diagnostics and
  independently testable lifetime guarantees. Leave mutable borrowing,
  reference returns, interior references and captured borrows out of scope.
