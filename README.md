<div align="center">

# Nara

*A strict OOP programming language that compiles to Go.*

[![Go](https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white)](https://go.dev)
[![CI](https://github.com/bwx1y/nara-lang/actions/workflows/ci.yml/badge.svg)](https://github.com/bwx1y/nara-lang/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)

**English** · [Bahasa Indonesia](README.id.md)

</div>

Nara is a general-purpose programming language with **Strict OOP**: every piece
of program logic must live inside a `class` or `interface` — no top-level
functions, no global variables. The Nara compiler emits Go source and hands the
final compilation to the Go toolchain, so the output is a single native binary
with *garbage-collected* memory management.

Design target: the Go runtime and toolchain, with the ergonomics of
Kotlin/C#/TypeScript — `companion object`, `virtual`/`override` inheritance,
*method overloading*, typed `try`/`catch`, and TypeScript-style imports.

> **Status:** early stage. `main` currently holds only the Go package skeleton:
> `internal/token` is still a stub (`package token`), `cmd/nara/main.go` just
> prints text, and every other pipeline package is still `.gitkeep`; plus the
> Makefile and CI. The reference specification is [`docs/`](docs/README.md)
> (written in Indonesian), versioned **v0.1.0** to match the first compiler
> release.

## Design Principles

| Principle | Consequence |
| :--- | :--- |
| **Strict OOP** | A top-level file may only contain `import`, `class`, and `interface`. All behavior lives inside methods. |
| **Static typing** | `internal/sema` is the single source of truth for types, visibility, overloading, and symbol resolution. The Go compiler is only the compilation backend. |
| **4-level visibility** | `pub`, `protected`, `mod` (one folder/package), `priv` (default) — validated before transpilation. |
| **Enforced cleanliness** | Unused local variables and `import`s fail `nara run` and `nara build`. |
| **Errors as values** | `try`/`catch`/`throw` with polymorphic *typed catch*, plus `is` / `as` / `as?`. |
| **One folder = one Go package** | `.nara` files in the same folder may reference each other freely; *circular imports* between folders are rejected. |

## Example

```nara
pub class User {
    companion object {
        pub DEFAULT_ROLE: const str = "member"

        pub func createGuest() -> User {
            return new User("Guest", 0)
        }
    }

    pub name: str
    protected age: int
    mod internalId: int
    priv secret: str

    pub init(name: str, age: int) {
        self.name = name
        self.age = age
        self.internalId = 1
        self.secret = "xyz"
    }

    pub virtual func greet() -> str {
        return "Hello, " + self.name
    }
}

pub class Admin : User {
    pub level: int

    pub init(name: str, age: int, level: int) {
        super(name, age)
        self.level = level
    }

    pub override func greet() -> str {
        return super.greet() + " (Admin Level " + self.level.toStr() + ")"
    }
}

pub class Main {
    pub func run(args: []str) {
        role: str = User.DEFAULT_ROLE
        u: User = new Admin("John", 30, 1)

        if u is Admin {
            admin: Admin = u as Admin
            printLn(admin.greet())
        }

        safe: Admin = u as? Admin

        printLn(role)                        # member
        printLn(User.createGuest().greet())  # Hello, Guest
    }
}
```

## Installation

Prerequisite: [Go](https://go.dev) — `go.mod` declares `go 1.27.4`, and the CI
workflow uses `1.23` with `check-latest: true`.

```bash
git clone https://github.com/bwx1y/nara-lang
cd nara-lang
make build        # → bin/nara
# or without the Makefile:
go install ./cmd/nara
```

Available Makefile targets: `build`, `test`, `clean`, `install`.

## CLI (target v0.1.0)

The commands below are the contract defined by the specification; their handlers
are not implemented yet (`cmd/nara/main.go` is still a stub).

| Command | Function |
| :--- | :--- |
| `nara init <name>` | Creates `config.yaml` and `src/main.nara`. |
| `nara run` | Transpiles to a temporary directory and executes immediately. |
| `nara build` | Compiles `src/` + `command/` into a single binary in `build/`. |
| `nara add command <name>` | Creates `command/<name>.nara` with a PascalCase class. |

The generated project structure:

```text
my_project/
├── config.yaml            # name, version, go_version, entry, dependencies
├── src/
│   ├── main.nara          # required: pub class Main { pub func run(args: []str) }
│   └── models/            # one folder = one Go package
│       ├── user.nara
│       └── admin.nara
├── command/               # created by `nara add command`
│   └── migrate.nara       # pub class Migrate { pub func run(args: []str) }
└── build/
    └── my_project         # single binary
```

The CLI router calls `Main.run(os.Args[1:])` when there is no sub-command, or
`<Name>.run(os.Args[2:])` when the first argument matches a file in `command/`.

## Language Features (spec v0.1.0)

- **Inheritance & polymorphism** — `class Admin : User, Greeter`, `super(...)`,
  `super.method()`, `virtual` in the parent, `override` in the child.
- **Overloading** — distinguished by parameter count/type, mapped to Go through
  *name mangling* (`Log_str`, `Log_str_int`).
- **`companion object`** — Kotlin-style static constants and utility methods.
- **TypeScript-style imports** — `import { User } from "models/user"`, `as`
  aliases, and folder wildcards `"models/*"`.
- **Collections** — `[]T`, `map[K]V`; `.len()`, `.isEmpty()`, `.push()`,
  `.delete()`, `.has()`.
- **Rune-based strings** — `text[i]`, `text.len()`, and `for ch in text` operate
  on Unicode characters; byte access via `.bytes()` / `.byteLen()`.
- **Explicit pointers** — `*T` with `&` and `*` operators for pass-by-reference
  of primitive types.
- **Control flow** — `if`/`elif`/`else`, ternary with `then`, C-style `for`,
  condition `for`, and five `for ... in` forms.
- **Errors & casting** — `Error` → `NilAccessError`, `ParseError` hierarchy;
  `catch err: MathError` catches every subclass of it.

## Compiler Pipeline

```mermaid
flowchart TD
    A["Nara sources in src/ & command/ + config.yaml"] --> B["1. Lexer<br/>tokenization + newline-based ASI"]
    B --> C["2. Parser<br/>Strict OOP validation, PascalCase, AST"]
    C --> D["3. Semantic Analyzer<br/>symbols, types, visibility, overloading, override"]
    D --> E["4. Code Gen<br/>package per folder, vtable, mangling, runtime, CLI router"]
    E --> F["5. go build<br/>single binary in build/"]
```

| Nara | Transpiles to Go |
| :--- | :--- |
| `printLn("hi")` | `fmt.Println("hi")` |
| `x.toStr()` | `strconv` conversion |
| `arr.push(x)` | `arr = append(arr, x)` |
| `m.has(k)` | `runtime.MapHas(m, k)` |
| `text[i]` | `runtime.StrAt(text, i)` |
| `text.len()` | `utf8.RuneCountInString(text)` |
| `companion object` | prefixed package-level singleton (`User__Companion`) |
| `log(s: str)` / `log(s: str, n: int)` | `Log_str` / `Log_str_int` |
| `catch err: MathError { ... }` | type switch on the recovered error |
| `u is Admin` / `u as Admin` / `u as? Admin` | type assertion; `as` throws `Error`, `as?` yields `nil` |
| `try { return 42 } catch ...` | *control flag* outside the `func() { defer ... }()` IIFE |

## Repository Structure

```text
nara-lang/
├── .github/workflows/ci.yml   # go test on every push & pull request
├── cmd/nara/main.go           # entry point of the `nara` CLI binary (stub)
├── internal/
│   ├── token/                 # stub `package token` — token kinds not defined yet
│   ├── lexer/                 # tokenization, `#` comments, ASI
│   ├── ast/                   # AST nodes (Class, Interface, Method, Stmt, Expr)
│   ├── parser/                # recursive descent / Pratt parser, Strict OOP validation
│   ├── sema/                  # symbol table, type checker, visibility, overloading
│   ├── codegen/               # AST → `.go` (vtable, mangling, try/catch, CLI router)
│   ├── builder/               # temp dir, `go.mod` generator, `go build` execution
│   ├── cli/                   # `init`, `run`, `build`, `add command` handlers
│   ├── config/                # `config.yaml` parser & validator
│   ├── diagnostics/           # error message formatting (file, line, column, code)
│   └── runtime/               # injected Go runtime templates
├── testdata/{valid,invalid}/  # golden tests: pass vs must fail
├── examples/                  # complete Nara projects
├── docs/                      # language specification (v0.1.0, split per section)
├── Makefile                   # build, test, clean, install
├── go.mod
└── LICENSE                    # Apache-2.0
```

Folders marked `.gitkeep` contain no implementation yet.

## Documents

| File | Contents |
| :--- | :--- |
| [`docs/`](docs/README.md) | Language specification v0.1.0 (Strict OOP Blueprint) — the official reference for the first release, split per section: architecture, project & CLI, lexical & visibility, types, syntax, stdlib interop, transpilation mapping, pipeline. Written in Indonesian. |
| [`SECURITY.md`](SECURITY.md) | Vulnerability reporting policy and compiler *attack surface* scope. |
| [`AI_POLICY.md`](AI_POLICY.md) | Rules for AI usage in contributions. |
| [`LICENSE`](LICENSE) | Apache License 2.0. |

## Roadmap

The v0.1.0 spec covers every feature above. Full implementation is estimated at
**~1075 hours** (~10 months at 24 hours/week), far above the original 13-week
budget; there is therefore a proposal to shrink the v0.1.0 scope to the front
end + `try`/`catch`/`throw` + `map[K]V` + `for ... in` (~430 hours), moving
`interface` and `virtual`/`override` (using Go interfaces instead of a manual
vtable) to v0.2 — which would also require trimming this spec. The decision is
not final.

- [ ] Token — token kinds, keywords, line/column positions (package still a stub)
- [ ] Lexer — ASI, `#` comments
- [ ] Parser — Strict OOP validation, AST
- [ ] Semantic analyzer — types, 4-level visibility, overloading, override
- [ ] Code generator — transpile to Go
- [ ] Builder & CLI — `init`, `run`, `build`, `add command`
- [ ] Go standard library wrappers (Option A: OOP wrapper that throws `Error`)

## Contributing

Issues and pull requests are open. Read [`AI_POLICY.md`](AI_POLICY.md) first:
using AI as a tool is allowed, but PR comments and explanations must be written
by humans, and autonomous agents must not be used to contribute.

Compiler work follows the *golden test* convention: add a paired `.nara` case
under `testdata/valid` (must compile and run) or `testdata/invalid` (must fail —
unused variables, `priv`/`mod` access violations, and the like) together with its
expected output or error message.

## Security

Do not report vulnerabilities through public issues or PRs. Use
[GitHub Security Advisories](https://github.com/bwx1y/nara-lang/security/advisories/new);
details of the scope are in [`SECURITY.md`](SECURITY.md).

## License

Released under the [Apache License 2.0](LICENSE).
