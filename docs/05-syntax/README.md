# 5. Grammar & Syntax

> [← Table of Contents](../README.md) · Nara Specification v0.1.0

Syntax rules are grouped into six sub-sections. Each sub-section defines the
rules plus code examples that serve as the reference for the parser and code
generator.

| Sub | File | Contents |
| :--- | :--- | :--- |
| A | [Module Imports (TypeScript style)](01-imports.md) | `import { User } from "models/user"`, `as` alias, `models/*` wildcard |
| B | [Variables, Constants & Pointers](02-variables-and-pointers.md) | Mandatory initialization, object pass-by-reference, `*T` with `&` and `*` |
| C | [Collection & String Operations](03-collections-and-strings.md) | `arr[i]`, `arr.len()`, `push`, `has`, `delete`, rune-based strings |
| D | [Object-Oriented Programming](04-oop.md) | `class`, `init`, `companion object`, `virtual`/`override`, `super`, overloading |
| E | [Error Handling & Type Casting](05-errors-and-casting.md) | Typed `try`/`catch`, `throw`, `is`, `as`, `as?` |
| F | [Control Flow](06-control-flow.md) | `if`/`elif`/`else`, `then` ternary, C-style `for`, condition `for`, five `for ... in` forms |

Constraints that apply to every sub-section:

- A method returns exactly one value (`-> type`) or no value at all.
- A top-level file may only contain `import`, `class`, and `interface`
  (see [section 3](../03-lexical-and-visibility.md)).
