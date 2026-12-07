> [← Daftar Isi](README.md) · Spesifikasi Nara v0.1.0

# 8. Alur Kerja Transpiler (*Compiler Pipeline*)

**Semantic Analyzer (`internal/sema`)** bertindak sebagai satu-satunya otoritas validasi semantik dan tipe, sementara `go build` hanya berfungsi sebagai *backend* kompilasi biner:

```text
[File Sumber (.nara) di src/ & command/ + config.yaml]
       │
       ▼
  1. Lexer              ──▶ Tokenisasi + Automatic Semicolon Insertion (ASI) berbasis Newline
       │
       ▼
  2. Parser             ──▶ Validasi Strict OOP, PascalCase class, sintaks TS-import/ternary-then/for-each, bangun AST
       │
       ▼
  3. Semantic Analyzer  ──▶ Single source of truth: Symbol Table, resolusi package & wildcard import, cek tipe penuh,
     (internal/sema)        validasi pub/priv/protected/mod, larangan circular import antar-folder,
       │                    resolusi method overloading & override, deteksi return/break di dalam try
       ▼
  4. Code Gen           ──▶ Pemetaan 1 folder = 1 package Go, generate struct/vtable/companion/mangled-methods `.go`,
       │                    runtime helpers (`Error`, `NilAccessError`, `ParseError`, `MapHas`, `StrAt`), & CLI router
       ▼
  5. Go Build           ──▶ Backend kompilasi kode Go tervalidasi menjadi Single Binary di build/
```