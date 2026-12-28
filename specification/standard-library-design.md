# Phenix Standard Library Design

Consolidated API proposals, 2026-11-19. This document is separate from the
[source specification](language-design.md). Library APIs below are **not approved
language features or implementation requests**. Restatements of agreed language
semantics and foreach/using protocols remain authoritative in the source specification.

List and Dictionary are explicitly library types, not compiler-recognized collection
names or prelude entries. Their modules/import paths, implementation strategy, and
final APIs are undecided. They should use ordinary templates/interfaces, with native
acceleration only where an explicit host/library contract permits it.

The language foundation is sufficient for further API design. A concrete library
gap may justify another language discussion; it does not silently add a feature.
Naming follows the revisitable
[provisional style](language-design.md#notation-and-naming).

## Contents

- [Scope and integration gaps](#scope-and-integration-gaps)
- [Exception API](#exception-api)
- [Equality and comparison](#equality-and-comparison)
- [Dictionary](#dictionary)
- [List](#list)
- [Other library areas](#other-library-areas)

## Scope and integration gaps

The language recognizes arrays and the five Core iteration/cleanup interfaces.
Library collections implement those interfaces; ordering, hashing, storage,
capacity growth, and fail-fast policies are collection contracts.

Collection examples assume the library types have been explicitly imported.
Where a Player is needed, assume a normal class with a parameterless constructor
and a public damage(amount: int) method. Separate examples are independent.

**Indexer gap:** user-defined indexer declarations/protocols are not in the current
language subset. Bracket access on List/Dictionary below expresses a desired library
API, not existing permission for the compiler to special-case their names. Before
implementing it, choose a general indexer contract/syntax or ordinary get/set APIs.
The source specification's reference to a typed indexer is not a completed extension
mechanism. Array indexing is already language-defined.

**Comparers:** equality/comparison interfaces and adapters below are proposals.
Neither generated struct equality nor automatic primitive interface implementation/
boxing is implied. An equality method without compatible hashing is not enough for
a general hash-key policy.

**Construction:** library constructor validation is ordinary runtime API behavior.
It does not gain array-intrinsic compile-time diagnostics merely because an
argument is a constant. Libraries must preserve non-null element validity without
exposing unused backing slots.

## Exception API

The source language requires a Core Exception identity for typed throw/catch and
the [failure categories](language-design.md#exceptions) needed by its operations.
The following object API and hierarchy are library/core API proposals.

### Base API

| Member | Proposed contract |
| --- | --- |
| constructor(message: string) | One public message constructor; no optional/overloaded constructors initially |
| message: string | Public getter-only non-null text, set at construction |
| stack_trace: string | Public getter-only diagnostic text, empty before first throw |

Exception is concrete and inheritable. User exceptions derive normally; built-in
subclasses explicitly provide the message constructor because constructors are not
inherited. Empty messages are allowed; null messages violate the non-null contract.
Catch by type rather than parsing exact message text.

Capture trace on throw, not allocation. Bare rethrow preserves the original trace;
throw expression starts a new throw-site trace. Script code cannot assign the trace.
Include module/callable/source locations when available, but do not freeze textual
formatting as an API compatibility contract. Host tooling should retain structured
frames separately.

Core Exception represents a guest failure. Native APIs must
translate intended recoverable failures deliberately. Internal VM invariants,
invalid module images, fatal host failures, and exhausted host memory/stack do not
become catchable script exceptions automatically.

### Hierarchy

```text
Exception
  OverflowException
  DivideByZeroException
  NullReferenceException
  IndexOutOfRangeException
  InvalidCastException
  ArgumentException
    ArgumentNullException
    ArgumentOutOfRangeException
  InvalidOperationException
    ObjectDisposedException
  FormatException
  KeyNotFoundException
  NotSupportedException
```

KeyNotFoundException identifies absent dictionary lookups, not bad array indices.
NotSupportedException describes an operation outside an API's supported contract.
Their prelude/export placement need not match core language-mandated failures.

Defer inner_exception, rich per-type fields, constructor overloads, arbitrary data
dictionaries, serialization, persistent error codes, and trace mutation. Nullable
syntax could express Exception? later, but its availability does not approve an
inner-exception API now. Cleanup still follows finally replacement rules, not
automatic aggregation.

## Equality and comparison

These are ordinary public core-library interfaces, not compiler operator hooks.
Their implicit-prelude membership has not been chosen; an explicit Core import
can be required. The example below uses qualified Core names rather than assuming
implicit imports. Existing == and relational operator semantics stay unchanged.

### Intrinsic contracts

```text
public interface IEquatable<T> {
  fn equals(other: T): bool;
}

public interface IComparable<T> {
  fn compare_to(other: T): int;
}
```

Equals should be reflexive, symmetric, transitive, and stable while compared state
is unchanged. Compare_to returns negative/zero/positive for before/equivalent/after;
only sign matters. Ordering should be transitive and reverse sign when arguments
are reversed. Comparison zero should agree with equality when both describe the
same logical relation; an algorithm using a coarser ordering must document it.

These are implementer obligations, not compiler-provable laws. Avoid subtraction
comparisons that can overflow. Parameter nullability follows T: IEquatable<PlayerId>
does not silently accept null.

```text
module Example;

import Core;

class PlayerId implements Core.IEquatable<PlayerId>, Core.IComparable<PlayerId> {
  public prop value: int { get; }

  public constructor(value: int) {
    self.value = value;
  }

  public fn equals(other: PlayerId): bool {
    return self.value == other.value;
  }

  public fn compare_to(other: PlayerId): int {
    if self.value < other.value {
      return -1;
    }
    if self.value > other.value {
      return 1;
    }
    return 0;
  }
}
```

This logical equality does not change PlayerId reference ==. No universal Object
base, virtual equals/hash method, reflection comparison, or operator synthesis
is introduced.

### External policies

```text
public interface IEqualityComparer<T> {
  fn equals(left: T, right: T): bool;
  fn get_hash_code(value: T): int;
}

public interface IComparer<T> {
  fn compare(left: T, right: T): int;
}
```

A comparer class can compare struct values by their fields without requiring that
struct to implement an interface or be boxed. It can also select an alternate
policy, such as case-insensitive string comparison, without changing language
string equality.

Equal values must hash equally; collisions for unequal values are allowed.
Hash codes may be negative and are neither unique IDs nor persistent/session-stable
values. Keep the policy fixed while a hash collection is in use. Mutating a stored
key's equality/hash state violates the collection contract; no compiler repair of
buckets or deep immutability is implied.

A comparer of T? can define null handling. Proposed standard adapters treat null
as equal only to null and sort it before non-null, otherwise delegate. Non-null
comparers cannot receive null.

Default adapter proposals:

- Numeric/bool/char/enum equality by value; strings by ordinal contents.
- Floating equality treats NaN equal to NaN and signed zeros equal, with matching
  hashes. This intentionally differs from floating ==.
- Floating ordering puts NaN before numeric values, all NaNs equivalent, then
  uses numeric order. String order is ordinal; char order is unsigned code-unit order.
- Default class/reference comparison for equality is identity unless an explicit
  policy selects logical equality. No implicit structural user-struct equality.
- IEquatable alone supplies no hash. A custom hash collection needs an explicit
  compatible comparer until an intrinsic hashing/adapter contract is approved.

Factory names, primitive adapters, comparer-aware overloads, and intrinsic-equality
selection remain open. Do not silently select custom callbacks during reference ==.
Callbacks may throw; algorithms must document exception guarantees rather than
silently swallowing errors. Defer non-generic variants, IHashable, automatic
field hashing, and comparer lambda factories.

## Dictionary

Propose Dictionary<K, V> as a mutable invariant reference type.

```text
let players = new Dictionary<string, Player>();
players["hero"] = new Player();
players.add("enemy", new Player());

foreach (key => player in players) {
  player.damage(10);
}
```

Bracket operations depend on resolving the indexer gap above. They are not an
exception to the separation between language protocols and library types.

### Keys and values

- The initial default-key policy supports non-null byte/int/long/bool/string/enums.
  Character keys, floating keys, custom structs/classes, and comparer-selected keys
  require an explicit library policy decision, not compiler syntax.
- Integer/bool/enum keys compare by value; string keys use ordinal case-sensitive
  contents. Hashing agrees with equality; layout/hash values are implementation details.
- V is any storable type, including nullable values/references. Dictionary<K,V>?
  is nullable collection storage, distinct from nullable V.
- Assignment/passing shares the dictionary. Keys/values store and return normal
  copied values or references. No cloning, variance, or implicit key text conversion.
- The dictionary starts empty; non-null values need no invented defaults.
- A future explicit IEqualityComparer<K> policy may broaden key support, but not
  implicitly or merely because a key has an equals method.

### Dictionary API

| Operation | Proposed behavior |
| --- | --- |
| dictionary.count | Read-only int |
| dictionary[key] | Stored value; absent key raises KeyNotFoundException |
| dictionary[key] = value | Insert or replace |
| dictionary.add(key, value) | Insert only; duplicate raises ArgumentException; void |
| dictionary.contains_key(key) | Bool presence |
| dictionary.remove(key) | Bool whether an entry was removed |
| dictionary.clear() | Remove all; void |

Use ordinary argument/store conversions. Nullable stored null differs from absence.
Compound index assignment first reads and therefore fails on an absent key.
Evaluate receiver/key/value once under the language's eventual indexer rules.
Struct reads copy; mutate a local and assign back instead of writing a field
through a struct-valued lookup.

Defer try_get_value while output/tuple/lookup-result APIs remain undecided, plus
literals, initializers, views, capacity tuning, and custom comparer constructors.
Count beyond int raises OverflowException; real memory exhaustion is a host failure.

### Dictionary iteration

Implement IKeyedEnumerable<K,V> and ordinary IEnumerable<V>. Cursors implement the
Core cleanup protocol; in-memory disposal may simply invalidate a cursor.

Propose insertion-order traversal. Replacement preserves position; removal/re-add
puts the key last. Ordinal is traversal position, not the key's numeric value.
Value-only foreach yields V rather than a hidden pair type.

Fail fast with InvalidOperationException before the next iteration after insertion,
replacement even with the same value, successful removal, or nonempty clear.
Missing removal/empty clear do not invalidate. Mutating a referenced value object
does not replace an entry and does not version-bump. Break requests no next element
and need not observe invalidation; generated finally cleanup still runs.

Hash/equality callbacks may have side effects or throw. Strong rollback guarantees
for such failures require a later API/implementation decision.

## List

Propose List<T> as a growable invariant reference collection.

```text
let scores = new List<int>();
scores.add(10);
scores.add(20);
scores[0] += 5;

foreach (i, score in scores) {
  // i is the position; score is a copied int.
}
```

### Construction and storage

- One constructor with capacity: int = 0. New List<T>() starts empty;
  new List<T>(capacity: 16) reserves storage, not entries. Negative capacity raises
  ArgumentOutOfRangeException; it is ordinary library validation.
- Non-null elements need no defaults because no uninitialized entry is exposed.
  List<Player?> permits null entries; List<Player>? permits an absent list.
- Assignment shares the list. Entries copy values/references normally. Buffer growth
  never clones referred objects. Backing arrays/addresses/growth factors are private.
- Indexed struct reads return copies. Direct nested writes are rejected; method
  calls use defensive copies. Read-modify-assign to retain changes.
- Trace live entries for GC and remove stale roots from unused/removed storage.
  List is not implicitly convertible to an array or a covariant list type.

### List API

| Operation | Proposed behavior |
| --- | --- |
| list.count | Read-only int initialized-entry count |
| list[index] | Read an entry; invalid index raises ArgumentOutOfRangeException |
| list[index] = value | Replace without extending |
| list.add(value) | Append; void |
| list.insert(index, value) | Insert at 0..count inclusive; shift entries; void |
| list.remove_at(index) | Remove existing entry and shift later entries; void |
| list.clear() | Remove all; void |
| list.contains(value) | Bool presence where equality is supported |
| list.index_of(value) | First matching index or -1 where equality is supported |
| list.remove(value) | Remove first match; bool success where equality is supported |
| list.to_array() | New fully initialized T[] with normal element copies |

Indices are int and otherwise require 0 <= index < count. Invalid index operations
do not mutate the list. Growth beyond int count raises OverflowException.
To_array copies references/values, not deep objects.

Bracket syntax remains conditional on a general indexer design. Equality search
needs a defined built-in/default adapter or a future explicit comparer overload.
Arbitrary struct list storage/iteration works without automatic structural search.
Same-type list == uses normal class identity.

### List iteration

Implement IKeyedEnumerable<int,T> and ordinary IEnumerable<T>. Keys/ordinals are
zero-based positions, shifting after insert/remove rather than stable IDs.
Visit entries in index order with fresh per-iteration bindings.

Fail fast before the next iteration after add/insert/successful removal/index
replacement/nonempty clear. Missing removal/empty clear do not invalidate.
Object member mutation is not a list entry replacement. Aliases obey the same rules.
Break and finally follow the Core protocol.

Use an intentional indexed for loop or to_array snapshot when changing membership
during traversal. For reevaluates written count/index expressions; no implicit snapshot.

Defer List-targeted literals, range APIs, sorting, capacity inspection/tuning,
spans/slices, concurrency, and automatic collection conversions. Array literals
continue to infer arrays. From_array, comparer-aware search, and sorting signatures
need their own API decisions.

## Other library areas

The Core library roadmap (VM repository, `core-library-roadmap.md`) compares the D and C#
targets and proposes a delivery order with cross-VM examples.

Future work can cover text parsing/builders/custom formatting, math/game value types,
I/O, resource adapters, iteration adapters, callback subscription systems, and
engine APIs. No event keyword, async machinery, special container syntax, additional
primitive widths, or native ABI declarations are implied.

The language already defines interpolation behavior and the primitive/enum
to_string contract; formatter algorithms belong in core library/runtime code.
General float notation, encoding isolated surrogates, module layout, and host resource
lifetimes still need concrete contracts before implementation.
