# 20. Operators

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
| is, as | [Type tests, bindings and safe extraction](11-conversions-and-type-checks.md#type-tests-and-safe-extraction) for references and `variant` |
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
or function-value equality. [String equality](09-strings.md#equality) also accepts `string?`.
For other nullable types, equality supports only null tests.

## Precedence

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

## Assignment, compound assignment, and increment

Support =, +=, -=, *=, /=, %=, &=, |=, ^=, <<=, >>= and standalone prefix/postfix ++/--.
They require writable targets; properties also need accessible getters for read-modify-write.
`let` and `foreach` bindings, getter-only properties and conditional-access
targets cannot be reassigned. A `let` field permits only its
[initial assignment](15-initialization.md#read-only-fields). Referenced
contents may remain writable through `let`.

Plain assignment evaluates receiver/index components once, then the right side,
then stores without reading the old value. Compound assignment reads once before
the right side, performs normal promotion/operator behavior, then converts back
using explicit numeric conversion rules and stores once. Byte += int is legal but
checked to byte range. Operator failure skips the store; earlier side effects remain.
Custom setter failure does not promise rollback.

Increment/decrement adds/subtracts one with the same conversion-back behavior.
Prefix/postfix are equivalent because no result is exposed. They are legal as
standalone statements and for steps, not in expressions or call arguments.
`string` concatenation with `+` or `+=` requires two non-null strings. Boolean compound assignments evaluate both operands. No enum compound forms.

---

[Specification](00-language-design.md) · Previous [19. Function values and lambdas](19-function-values-and-lambdas.md) · Next [21. Interpolation and formatting](21-interpolation-and-formatting.md)
