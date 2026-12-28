# Phenix Standard Library Design

This document proposes APIs for exceptions, comparisons, strings and collections.
The [language specification](../specification/00-language-design.md) defines the rules for
`for ... in`, `using` and exception handling.

## Contents

- [Scope and integration gaps](#scope-and-integration-gaps)
- [Exception API](#exception-api)
- [Equality and comparison](#equality-and-comparison)
- [Strings](#strings)
- [Map](#map)
- [List](#list)
- [Other library areas](#other-library-areas)

## Scope and integration gaps

The [library boundary](../specification/26-library-boundary.md) fixes the
minimal Core and permits optional standard modules. The following grouping
is proposed. Examples assume the relevant explicit or automatic imports.

| Module | Candidate APIs |
| --- | --- |
| `Std.Collections` | `List`, `Map`, `Set`, `Stack`, `Queue`, `Pair` and comparison interfaces |
| `Std.Math` | Numeric functions and constants |
| `Std.Text` | Text builders and encoding |
| `Std.IO` | Files, directories and streams |
| `Std.Time` | Clocks and durations |
| `Std.Random` | Random number generators |

In the examples, `Account` has a parameterless constructor
and a public `debit(amount: int)` method.

`List` and `Map` use ordinary generic types and iteration interfaces.
Each collection defines its ordering, storage, growth and mutation rules.
Three contracts affect the API.

- **Indexing.** Arrays and strings have built-in indexing. Lists and maps
  declare [indexed properties](../specification/14a-indexers.md).
- **Comparison.** Hash keys need consistent equality and hashing. The proposed
  interfaces require no automatic struct equality or conversion to `object`.
- **Construction.** Constructors validate arguments at runtime, even for
  constants. Collections must keep unused storage private so callers never
  observe uninitialized elements.

### Choosing a collection

| Need | Proposed type |
| --- | --- |
| Fixed number of elements | `T[]` |
| Growable sequence | `List<T>` |
| Ordered key-value entries with duplicate keys | `Pair<K, V>[]` or `List<Pair<K, V>>` |
| Lookup by unique key | `Map<K, V>` |

A proposed `Pair<K, V>` is an ordinary struct with `key: K` and `value: V`.
For example, `Pair<string, int>[]` can contain two entries with the same
key. Indexing selects an entry by position. A map selects
a value by key. Use `Pair<string, variant>` when the values genuinely vary
in type. The [array literal rules](../specification/08-arrays.md#literals-and-inference)
apply independently of these library proposals.

## Exception API

The [base exception contract](../specification/23-exceptions.md#exception-details)
defines `Exception` and its members. The hierarchy below proposes how
library exceptions relate to the required guest failure categories.

### Base API

| Member | Contract |
| --- | --- |
| `constructor(message: string, innerException: Exception? = null)` | Public constructor with an optional cause |
| `message: string` | Read-only text, possibly empty |
| `innerException: Exception?` | Read-only reference to the supplied cause |
| `stackTrace: string` | Read-only diagnostic text, empty before the first throw |
| `virtual fn toString(): string` | Returns the message by default |

Each proposed built-in subclass declares the same constructor and forwards
both arguments to its base. Constructors are never inherited. Match failures
by type. Host tools should preserve structured frames separately from the
display text and follow the [guest and host boundary](../specification/23-exceptions.md#guest-exceptions-and-host-controls).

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

`KeyNotFoundException` indicates that a map lookup found no matching key.
NotSupportedException describes an operation outside an API's supported contract.
Their prelude/export placement need not match core language-mandated failures.

Defer rich per-type fields, additional constructors, arbitrary data maps,
serialization, persistent error codes and trace mutation. Cleanup failures
follow [finally replacement rules](../specification/23-exceptions.md#unwinding-and-finally).

## Equality and comparison

The proposed comparison interfaces belong to `Std.Collections`.
They are ordinary library declarations outside the Core prelude.
They do not change `==` or relational operator semantics.

### Intrinsic contracts

```text
public interface Equatable<T> {
  fn equals(other: T): bool;
}

public interface Comparable<T> {
  fn compareTo(other: T): int;
}
```

Equals should be reflexive, symmetric, transitive, and stable while compared state
is unchanged. The method `compareTo` returns negative/zero/positive for before/equivalent/after;
only sign matters. Ordering should be transitive and reverse sign when arguments
are reversed. Comparison zero should agree with equality when both describe the
same logical relation; an algorithm using a coarser ordering must document it.

These are implementer obligations, not compiler-provable laws. Avoid subtraction
comparisons that can overflow. Parameter nullability follows T: Equatable<AccountId>
does not silently accept null.

```text
module Example;

import Std.Collections as C;

class AccountId implements C.Equatable<AccountId>, C.Comparable<AccountId> {
  public property value: int { get; }

  public constructor(value: int) {
    self.value = value;
  }

  public fn equals(other: AccountId): bool {
    return self.value == other.value;
  }

  public fn compareTo(other: AccountId): int {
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

This logical equality does not change AccountId reference ==. No universal Object
base, virtual equals/hash method, reflection comparison, or operator synthesis
is introduced.

### External policies

```text
public interface EqualityComparer<T> {
  fn equals(left: T, right: T): bool;
  fn getHashCode(value: T): int;
}

public interface Comparer<T> {
  fn compare(left: T, right: T): int;
}
```

A comparer class can compare struct values by their fields without requiring that
struct to implement an interface. It can also select an alternate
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
- Equatable alone supplies no hash. A custom hash collection needs an explicit
  compatible comparer until an intrinsic hashing/adapter contract is approved.

Factory names, primitive adapters, comparer-aware overloads, and intrinsic-equality
selection remain open. Do not silently select custom callbacks during reference ==.
Callbacks may throw; algorithms must document exception guarantees rather than
silently swallowing errors. Defer non-generic variants, Hashable, automatic
field hashing, and comparer lambda factories.

## Strings

These methods follow the [string rules](../specification/09-strings.md).
All positions and lengths count UTF-16 code units. Searches and replacements
use ordinal, case-sensitive matching. No method changes its receiver.

### Instance methods

| Signature | Behavior |
| --- | --- |
| `isEmpty(): bool` | True when `length == 0`. |
| `contains(value: string): bool` | True if the text contains `value`. |
| `startsWith(value: string): bool` | Test the prefix. |
| `endsWith(value: string): bool` | Test the suffix. |
| `indexOf(value: string): int` | First matching index, or `-1`. |
| `lastIndexOf(value: string): int` | Last matching index, or `-1`. |
| `substring(start: int, length: int): string` | Read `length` units beginning at `start`. |
| `replace(old: string, value: string): string` | Replace non-overlapping matches from left to right. |
| `trim(): string` | Remove leading and trailing Unicode whitespace. |
| `toLower(): string` | Apply locale-independent Unicode lowercase mapping. |
| `toUpper(): string` | Apply locale-independent Unicode uppercase mapping. |
| `split(separator: string): string[]` | Split on the entire separator, retaining empty entries. |

An empty search string matches every boundary, including both ends.
`indexOf("")` returns zero and `lastIndexOf("")` returns the string length.
An empty `old` or `separator` raises `ArgumentException`.

For `substring`, `start` must be between zero and the string length inclusive.
The requested length must be nonnegative and fit in the remaining text.
Invalid arguments raise `ArgumentOutOfRangeException`. A zero-length result
at the end is valid.

### Static methods

| Signature | Behavior |
| --- | --- |
| `string.join(separator: string, values: string[]): string` | Insert the separator between entries. An empty array yields `""`. |
| `string.isNullOrEmpty(value: string?): bool` | True for null or empty text. |
| `string.isNullOrWhiteSpace(value: string?): bool` | Also accepts text consisting entirely of Unicode whitespace. |

```text
let parts = "a,,b".split(",");             // ["a", "", "b"]
let joined = string.join("-", parts);      // "a--b"
let name = "  Phenix ".trim().toLower();   // "phenix"
let blank = string.isNullOrWhiteSpace(null);  // true
```

The Unicode version for casing and whitespace remains open. Casing can change
the length of a string. It leaves isolated surrogate code units unchanged.

## Map

`Map<K, V>` is a proposed mutable, invariant reference type with unique keys.

```text
let accounts = new Map<string, Account>();
accounts["primary"] = new Account();
accounts.add("secondary", new Account());

for key => account in accounts {
  account.debit(10);
}
```

`Map<K, V>` exposes a public [indexer](../specification/14a-indexers.md)
with signature `property [key: K]: V` and both a getter and a setter.

[Map literals](../specification/08a-map-literals.md) construct a map using
the same insertion rules as `add`. They can initialize module variables,
static fields and local bindings without requiring an indexer.

```text
let prices: Map<string, int> = { "sword": 100, "shield": 200 };
```

### Keys and values

- The initial default-key policy supports non-null byte/int/long/bool/string/enums.
  Character keys, floating keys, custom structs/classes, and comparer-selected keys
  require an explicit library policy decision, not compiler syntax.
- Integer/bool/enum keys compare by value; string keys use ordinal case-sensitive
  contents. Hashing agrees with equality; layout/hash values are implementation details.
- V is any storable type, including nullable values/references. `Map<K, V>?`
  is nullable collection storage, distinct from nullable V.
- Assignment/passing shares the map. Keys/values store and return normal
  copied values or references. No cloning, variance, or implicit key text conversion.
- The map starts empty; non-null values need no invented defaults.
- A future explicit EqualityComparer<K> policy may broaden key support, but not
  implicitly or merely because a key has an equals method.

### Map API

| Operation | Proposed behavior |
| --- | --- |
| `map.count` | Read-only int |
| `map[key]` | Stored value; absent key raises KeyNotFoundException |
| `map[key] = value` | Insert or replace |
| `map.add(key, value)` | Insert only; duplicate raises ArgumentException; void |
| `map.containsKey(key)` | Bool presence |
| `map.remove(key)` | Bool whether an entry was removed |
| `map.clear()` | Remove all; void |

Use ordinary argument/store conversions. Nullable stored null differs from absence.
Compound index assignment first reads and therefore fails on an absent key.
Evaluate receiver/key/value once under the [indexer evaluation rules](../specification/14a-indexers.md#selection-and-evaluation).
A struct lookup returns a copy. Field writes and mutating calls on the result
are errors. Modify a local copy and assign it back.

Defer tryGetValue while output/tuple/lookup-result APIs remain undecided, plus
general object initializers, views, capacity tuning, and custom comparer constructors.
Count beyond int raises OverflowException; real memory exhaustion is a host failure.

### Map iteration

Implement `KeyedIterable<K, V>`, which extends `Iterable<V>`. Provide
`keyedIterator(): KeyedIterator<K, V>` and inherit the default `iterator()`
for values. In-memory iterators can inherit the [empty disposal method](../specification/24-iteration-and-cleanup-protocols.md#core-interfaces).

Propose insertion-order traversal. Replacement preserves position; removal/re-add
puts the key last. Ordinal is traversal position, not the key's numeric value.
Value-only iteration yields V.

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
let values = new List<int>();
values.add(10);
values.add(20);
values[0] += 5;

for i, value in values {
  // i is the position; value is a copied int.
}
```

### Construction and storage

- One constructor with capacity: int = 0. New List<T>() starts empty;
  new List<T>(capacity: 16) reserves storage, not entries. Negative capacity raises
  ArgumentOutOfRangeException; it is ordinary library validation.
- Non-null elements need no defaults because no uninitialized entry is exposed.
  List<Account?> permits null entries; List<Account>? permits an absent list.
- Assignment shares the list. Entries copy values/references normally. Buffer growth
  never clones referred objects. Backing arrays/addresses/growth factors are private.
- Indexed struct reads return copies. Direct nested writes and mutating calls
  on the result are errors. Modify a local copy and assign it back.
- Trace live entries for GC and remove stale roots from unused/removed storage.
  List is not implicitly convertible to an array or a covariant list type.

### List API

`List<T>` exposes a public [indexer](../specification/14a-indexers.md)
with signature `property [index: int]: T` and both a getter and a setter.

| Operation | Proposed behavior |
| --- | --- |
| list.count | Read-only int initialized-entry count |
| list[index] | Read an entry; invalid index raises ArgumentOutOfRangeException |
| list[index] = value | Replace without extending |
| list.add(value) | Append; void |
| list.insert(index, value) | Insert at 0..count inclusive; shift entries; void |
| list.removeAt(index) | Remove existing entry and shift later entries; void |
| list.clear() | Remove all; void |
| list.contains(value) | Bool presence where equality is supported |
| list.indexOf(value) | First matching index or -1 where equality is supported |
| list.remove(value) | Remove first match; bool success where equality is supported |
| list.toArray() | New fully initialized T[] with normal element copies |

Indices are int and otherwise require 0 <= index < count. Invalid index operations
do not mutate the list. Growth beyond int count raises OverflowException.
The `toArray` method makes a shallow copy.

Equality search
needs a defined built-in/default adapter or a future explicit comparer overload.
Arbitrary struct list storage/iteration works without automatic structural search.
Same-type list == uses normal class identity.

### List iteration

Implement `KeyedIterable<int, T>`, which extends `Iterable<T>`. Provide
`keyedIterator(): KeyedIterator<int, T>` and inherit the value factory.
Keys/ordinals are
zero-based positions, shifting after insert/remove rather than stable IDs.
Visit entries in index order with fresh per-iteration bindings.

Fail fast before the next iteration after add/insert/successful removal/index
replacement/nonempty clear. Missing removal/empty clear do not invalidate.
Object member mutation is not a list entry replacement. Aliases obey the same rules.
Break and finally follow the Core protocol.

Use an intentional indexed for loop or toArray snapshot when changing membership
during traversal. For reevaluates written count/index expressions; no implicit snapshot.

Defer List-targeted literals, range library APIs, sorting, capacity inspection/tuning,
spans/slices, concurrency, and automatic collection conversions. Default collection inference
remains [open](../specification/28-open-decisions.md). The `fromArray` API, comparer-aware search, and sorting signatures
need their own API decisions.

## Other library areas

Future proposals may cover parsing, text builders, formatting, math, I/O,
resource management, iteration and callbacks.

The [language specification](../specification/21-interpolation-and-formatting.md)
defines interpolation and primitive and enum `toString` behavior. Open questions
include floating-point notation, Unicode encoding, module organization and
resource lifetimes.
