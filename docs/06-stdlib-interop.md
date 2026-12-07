> [← Table of Contents](README.md) · Nara Specification v0.1.0

# 6. Go Standard Library Interoperability *(Under Design)*

Because Nara forbids *multiple return values* while many Go standard functions return `(T, error)`, the Go *stdlib* integration strategy defines two architectural options for the next implementation stage:

1. **Option A — Stdlib OOP Wrapper (Recommended):** Provide a built-in object-oriented library (e.g. `File.read("a.txt")`, `Json.parse(text)`) that wraps Go packages and automatically `throw`s `Error` on failure.
2. **Option B — Auto-Throw Bridge:** Allow Go packages to be imported directly, with the transpiler reading type metadata (`go/types`) and automatically rewriting a `(T, error)` *return* into `panic(NewError(err.Error()))`.
