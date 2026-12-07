# Nara Language Specification — v0.1.0 (Strict OOP Blueprint)

The official reference for the Nara language. A single versioning scheme is used:
the specification version equals the compiler release version, and this document
defines the scope of **v0.1.0**.

Content is split per section so each topic can be linked and reviewed on its
own. Section numbers (1–8 and A–F) are internal document numbering, not
versions.

## Table of Contents

| # | Section | Contents |
| :--- | :--- | :--- |
| 1 | [Architecture Overview](01-overview.md) | Language identity, Strict OOP paradigm, type system, execution target |
| 2 | [Project Structure, Configuration & CLI](02-project-structure.md) | Standard folders, `config.yaml`, CLI commands, entry point & sub-command contracts |
| 3 | [Lexical Rules, Packages & Visibility](03-lexical-and-visibility.md) | `#` comments, ASI, naming rules, one folder = one package, 4 visibility levels |
| 4 | [Keywords, Types & Built-ins](04-types-and-builtins.md) | Keywords, operator precedence, primitive/collection types, print functions, conversions, `Error` hierarchy |
| 5 | [Grammar & Syntax](05-syntax/README.md) | Every syntax rule — see the breakdown below |
| 6 | [Go Standard Library Interoperability](06-stdlib-interop.md) | Option A (OOP wrapper) vs Option B (auto-throw bridge) — under design |
| 7 | [Nara → Go Transpilation Mapping](07-transpilation-mapping.md) | Concrete strategy for each feature when lowered to Go |
| 8 | [Compiler Pipeline](08-pipeline.md) | Lexer → Parser → Sema → Code Gen → `go build` |

### Section 5 — Grammar & Syntax

| Sub | File | Contents |
| :--- | :--- | :--- |
| A | [Module Imports (TypeScript style)](05-syntax/01-imports.md) | `import { User } from "models/user"`, `as` alias, `models/*` wildcard |
| B | [Variables, Constants & Pointers](05-syntax/02-variables-and-pointers.md) | Mandatory initialization, object pass-by-reference, `*T` with `&` and `*` |
| C | [Collection & String Operations](05-syntax/03-collections-and-strings.md) | `arr[i]`, `arr.len()`, `push`, `has`, `delete`, rune-based strings |
| D | [Object-Oriented Programming](05-syntax/04-oop.md) | `class`, `init`, `companion object`, `virtual`/`override`, `super`, overloading |
| E | [Error Handling & Type Casting](05-syntax/05-errors-and-casting.md) | Typed `try`/`catch`, `throw`, `is`, `as`, `as?` |
| F | [Control Flow](05-syntax/06-control-flow.md) | `if`/`elif`/`else`, `then` ternary, C-style `for`, condition `for`, five `for ... in` forms |

## How to Read This

- **Compiler contributors:** section 8 (pipeline) then 7 (transpilation mapping)
  gives the implementation picture; sections 3 and 4 define what
  `internal/sema` must validate.
- **Language users:** section 2 (CLI workflow) then section 5 (syntax).
- **Design reviewers:** sections 1, 3, and 6 hold the architectural decisions
  that are still open (in particular who owns type checking and the stdlib
  interop strategy).

## Status

This is a **design document**, not a description of the implementation. On
`main`, only `internal/token` contains code; the parser, sema, codegen, and
builder are still placeholders. The full implementation cost estimate and the
proposal to trim the v0.1.0 scope live in the
[project README](../README.md#roadmap).
