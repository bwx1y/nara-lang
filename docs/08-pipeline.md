> [← Table of Contents](README.md) · Nara Specification v0.1.0

# 8. Compiler Pipeline

The **Semantic Analyzer (`internal/sema`)** acts as the sole authority for semantic and type validation, while `go build` serves only as the binary compilation *backend*:

```text
[Source files (.nara) in src/ & command/ + config.yaml]
       │
       ▼
  1. Lexer              ──▶ Tokenization + newline-based Automatic Semicolon Insertion (ASI)
       │
       ▼
  2. Parser             ──▶ Strict OOP validation, PascalCase classes, TS-import/ternary-then/for-each syntax, AST build
       │
       ▼
  3. Semantic Analyzer  ──▶ Single source of truth: symbol table, package & wildcard import resolution, full type checking,
     (internal/sema)        pub/priv/protected/mod validation, cross-folder circular import rejection,
       │                    method overloading & override resolution, return/break detection inside try
       ▼
  4. Code Gen           ──▶ 1 folder = 1 Go package mapping, generate struct/vtable/companion/mangled-methods `.go`,
       │                    runtime helpers (`Error`, `NilAccessError`, `ParseError`, `MapHas`, `StrAt`), & CLI router
       ▼
  5. Go Build           ──▶ Backend that compiles validated Go code into a Single Binary in build/
```
