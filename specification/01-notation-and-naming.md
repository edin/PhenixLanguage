# 01. Notation and naming

Examples are independent unless stated otherwise. Fragments may omit imports,
enclosing declarations and local definitions. In grammar examples, `...`
marks omitted code. Names such as `start` and `recover` stand for functions
defined elsewhere.

Identifiers are case-sensitive. The table gives the recommended style for each kind of name.

| Kind | Style | Example |
| --- | --- | --- |
| Module | PascalCase per segment | `System.IO` |
| Class | PascalCase | `AccountManager` |
| Struct | PascalCase | `DateRange` |
| Interface | PascalCase | `Debitable` |
| Enum | PascalCase | `TaskState` |
| Enum member | PascalCase | `TaskState.Running` |
| Function | camelCase | `calculateTotal` |
| Method | camelCase | `updateBalance` |
| Property | camelCase | `balance` |
| Field | camelCase | `currentBalance` |
| Local variable | camelCase | `totalAmount` |
| Parameter | camelCase | `initialBalance` |
| Constant | camelCase | `maxBalance` |
| Generic parameter | Short capitals or descriptive PascalCase | `T`, `ElementType` |
| Source file | PascalCase basename | `AccountManager.phx` |

Standard library interfaces use descriptive PascalCase names such as
`Disposable`, `Enumerable<T>` and `Comparable<T>` without an `I` prefix.
This is a naming convention. User-defined interface names remain unrestricted.

Leading underscores do not affect visibility.

---

[Specification](00-language-design.md) · Next [02. Lexical rules](02-lexical-rules.md)
