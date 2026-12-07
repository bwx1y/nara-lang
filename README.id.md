<div align="center">

# Nara

*Bahasa pemrograman Strict OOP yang ditranspilasi ke Go.*

[![Go](https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white)](https://go.dev)
[![CI](https://github.com/bwx1y/nara-lang/actions/workflows/ci.yml/badge.svg)](https://github.com/bwx1y/nara-lang/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)

[English](README.md) · **Bahasa Indonesia**

</div>

Nara adalah bahasa pemrograman general-purpose dengan **Strict OOP**: seluruh
logika program wajib berada di dalam `class` atau `interface` — tidak ada fungsi
top-level, tidak ada variabel global. Compiler Nara menghasilkan kode Go, lalu
menyerahkan kompilasi akhir ke toolchain Go sehingga keluarannya berupa satu
biner native dengan manajemen memori *garbage-collected*.

Target desain: runtime dan toolchain Go, dengan ergonomi Kotlin/C#/TypeScript —
`companion object`, pewarisan `virtual`/`override`, *method overloading*,
`try`/`catch` bertipe, dan import gaya TypeScript.

> **Status:** tahap awal. Yang sudah ada di `main` baru kerangka paket Go:
> `internal/token` masih stub (`package token`), `cmd/nara/main.go` hanya mencetak
> teks, dan seluruh paket pipeline lainnya masih `.gitkeep`; ditambah Makefile dan
> CI. Spesifikasi acuan adalah [`docs/`](docs/README.md), berversi **v0.1.0**
> mengikuti rilis compiler pertama (ditulis dalam bahasa Inggris).

## Prinsip Desain

| Prinsip | Konsekuensi |
| :--- | :--- |
| **Strict OOP** | Top-level file hanya boleh berisi `import`, `class`, dan `interface`. Semua perilaku hidup di dalam method. |
| **Static typing** | `internal/sema` adalah satu-satunya sumber kebenaran untuk tipe, visibilitas, overloading, dan resolusi simbol. Go compiler hanya backend kompilasi. |
| **Visibilitas 4 tingkat** | `pub`, `protected`, `mod` (satu folder/package), `priv` (default) — divalidasi sebelum transpilasi. |
| **Kebersihan dipaksa** | Variabel lokal dan `import` yang tidak terpakai menggagalkan `nara run` dan `nara build`. |
| **Error sebagai nilai** | `try`/`catch`/`throw` dengan *typed catch* polimorfik, plus `is` / `as` / `as?`. |
| **Satu folder = satu package Go** | File `.nara` dalam satu folder bebas saling merujuk; *circular import* antar-folder ditolak. |

## Contoh

```nara
pub class User {
    companion object {
        pub DEFAULT_ROLE: const str = "member"

        pub func createGuest() -> User {
            return new User("Tamu", 0)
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
        return "Halo, " + self.name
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
        u: User = new Admin("Budi", 30, 1)

        if u is Admin {
            admin: Admin = u as Admin
            printLn(admin.greet())
        }

        safe: Admin = u as? Admin

        printLn(role)                        # member
        printLn(User.createGuest().greet())  # Halo, Tamu
    }
}
```

## Instalasi

Prasyarat: [Go](https://go.dev) — `go.mod` mendeklarasikan `go 1.27.4`, dan
workflow CI memakai `1.23` dengan `check-latest: true`.

```bash
git clone https://github.com/bwx1y/nara-lang
cd nara-lang
make build        # → bin/nara
# atau tanpa Makefile:
go install ./cmd/nara
```

Target Makefile yang tersedia: `build`, `test`, `clean`, `install`.

## CLI (target v0.1.0)

Perintah berikut adalah kontrak yang ditetapkan spesifikasi; handler-nya belum
diimplementasikan (`cmd/nara/main.go` masih stub).

| Perintah | Fungsi |
| :--- | :--- |
| `nara init <nama>` | Membuat `config.yaml` dan `src/main.nara`. |
| `nara run` | Transpilasi ke direktori sementara lalu langsung eksekusi. |
| `nara build` | Mengompilasi `src/` + `command/` menjadi satu biner di `build/`. |
| `nara add command <nama>` | Membuat `command/<nama>.nara` dengan class PascalCase. |

Struktur proyek yang dihasilkan:

```text
proyek_ku/
├── config.yaml            # name, version, go_version, entry, dependencies
├── src/
│   ├── main.nara          # wajib: pub class Main { pub func run(args: []str) }
│   └── models/            # satu folder = satu package Go
│       ├── user.nara
│       └── admin.nara
├── command/               # dibuat oleh `nara add command`
│   └── migrate.nara       # pub class Migrate { pub func run(args: []str) }
└── build/
    └── proyek_ku          # biner tunggal
```

Router CLI memanggil `Main.run(os.Args[1:])` tanpa sub-command, atau
`<Nama>.run(os.Args[2:])` bila argumen pertama cocok dengan file di `command/`.

## Fitur Bahasa (spesifikasi v0.1.0)

- **Pewarisan & polimorfisme** — `class Admin : User, Penyapa`, `super(...)`,
  `super.method()`, `virtual` di parent, `override` di child.
- **Overloading** — dibedakan berdasarkan jumlah/tipe parameter, dipetakan ke Go
  lewat *name mangling* (`Log_str`, `Log_str_int`).
- **`companion object`** — konstanta dan utility method statis gaya Kotlin.
- **Import gaya TypeScript** — `import { User } from "models/user"`, alias `as`,
  dan wildcard folder `"models/*"`.
- **Koleksi** — `[]T`, `map[K]V`; `.len()`, `.isEmpty()`, `.push()`, `.delete()`,
  `.has()`.
- **String berbasis rune** — `teks[i]`, `teks.len()`, dan `for ch in teks`
  beroperasi pada karakter Unicode; akses byte lewat `.bytes()` / `.byteLen()`.
- **Pointer eksplisit** — `*T` dengan operator `&` dan `*` untuk pass-by-reference
  tipe primitif.
- **Kontrol alur** — `if`/`elif`/`else`, ternary dengan `then`, `for` gaya C,
  `for` kondisi, serta lima bentuk `for ... in`.
- **Error & casting** — hierarki `Error` → `NilAccessError`, `ParseError`;
  `catch err: MathError` menangkap seluruh subclass-nya.

## Pipeline Compiler

```mermaid
flowchart TD
    A["Sumber .nara di src/ & command/ + config.yaml"] --> B["1. Lexer<br/>tokenisasi + ASI berbasis newline"]
    B --> C["2. Parser<br/>validasi Strict OOP, PascalCase, AST"]
    C --> D["3. Semantic Analyzer<br/>simbol, tipe, visibilitas, overloading, override"]
    D --> E["4. Code Gen<br/>package per folder, vtable, mangling, runtime, CLI router"]
    E --> F["5. go build<br/>biner tunggal di build/"]
```

| Nara | Ditranspilasi ke Go |
| :--- | :--- |
| `printLn("hi")` | `fmt.Println("hi")` |
| `x.toStr()` | konversi `strconv` |
| `arr.push(x)` | `arr = append(arr, x)` |
| `m.has(k)` | `runtime.MapHas(m, k)` |
| `teks[i]` | `runtime.StrAt(teks, i)` |
| `teks.len()` | `utf8.RuneCountInString(teks)` |
| `companion object` | singleton package-level berprefiks (`User__Companion`) |
| `log(s: str)` / `log(s: str, n: int)` | `Log_str` / `Log_str_int` |
| `catch err: MathError { ... }` | type switch pada error yang di-recover |
| `u is Admin` / `u as Admin` / `u as? Admin` | type assertion; `as` melempar `Error`, `as?` menghasilkan `nil` |
| `try { return 42 } catch ...` | *control flag* di luar IIFE `func() { defer ... }()` |

## Struktur Repositori

```text
nara-lang/
├── .github/workflows/ci.yml   # go test pada setiap push & pull request
├── cmd/nara/main.go           # entry point binary CLI `nara` (stub)
├── internal/
│   ├── token/                 # stub `package token` — jenis token belum didefinisikan
│   ├── lexer/                 # tokenisasi, komentar `#`, ASI
│   ├── ast/                   # node AST (Class, Interface, Method, Stmt, Expr)
│   ├── parser/                # recursive descent / Pratt parser, validasi Strict OOP
│   ├── sema/                  # symbol table, type checker, visibilitas, overloading
│   ├── codegen/               # AST → `.go` (vtable, mangling, try/catch, CLI router)
│   ├── builder/               # temp dir, `go.mod` generator, eksekusi `go build`
│   ├── cli/                   # handler `init`, `run`, `build`, `add command`
│   ├── config/                # parser & validator `config.yaml`
│   ├── diagnostics/           # format pesan error (file, baris, kolom, kode)
│   └── runtime/               # template runtime Go yang disuntikkan
├── testdata/{valid,invalid}/  # golden test: lolos vs harus gagal
├── examples/                  # contoh proyek Nara utuh
├── docs/                      # spesifikasi bahasa (v0.1.0, dipecah per bagian)
├── Makefile                   # build, test, clean, install
├── go.mod
└── LICENSE                    # Apache-2.0
```

Folder bertanda `.gitkeep` belum berisi implementasi.

## Dokumen

| Berkas | Isi |
| :--- | :--- |
| [`docs/`](docs/README.md) | Spesifikasi bahasa v0.1.0 (Strict OOP Blueprint) — acuan resmi rilis pertama, dipecah per bagian: arsitektur, proyek & CLI, leksikal & visibilitas, tipe, sintaks, interop stdlib, pemetaan transpilasi, pipeline. |
| [`SECURITY.md`](SECURITY.md) | Kebijakan pelaporan kerentanan dan cakupan *attack surface* compiler. |
| [`AI_POLICY.md`](AI_POLICY.md) | Aturan penggunaan AI dalam kontribusi. |
| [`LICENSE`](LICENSE) | Apache License 2.0. |

## Roadmap

Spesifikasi v0.1.0 mencakup seluruh fitur di atas. Estimasi implementasi penuh
sekitar **~1075 jam** (~10 bulan pada kapasitas 24 jam/minggu), jauh di atas
anggaran awal 13 minggu; karena itu ada usulan memangkas lingkup v0.1.0 menjadi
front end + `try`/`catch`/`throw` + `map[K]V` + `for ... in` (~430 jam), dengan
`interface` dan `virtual`/`override` (memakai interface Go, bukan vtable manual)
dipindah ke v0.2 — yang juga berarti memangkas spesifikasi ini. Keputusan belum
final.

- [ ] Token — jenis token, keyword, posisi baris/kolom (paket masih stub)
- [ ] Lexer — ASI, komentar `#`
- [ ] Parser — validasi Strict OOP, AST
- [ ] Semantic analyzer — tipe, visibilitas 4 tingkat, overloading, override
- [ ] Code generator — transpilasi ke Go
- [ ] Builder & CLI — `init`, `run`, `build`, `add command`
- [ ] Pembungkus standard library Go (Opsi A: wrapper OOP yang melempar `Error`)

## Kontribusi

Issue dan pull request terbuka. Baca [`AI_POLICY.md`](AI_POLICY.md) lebih dulu:
penggunaan AI sebagai alat diperbolehkan, tetapi komentar dan penjelasan PR harus
ditulis manusia, dan agen otonom tidak boleh dipakai untuk berkontribusi.

Pekerjaan compiler mengikuti konvensi *golden test*: tambahkan pasangan kasus
`.nara` di `testdata/valid` (harus lolos dan berjalan) atau `testdata/invalid`
(harus gagal — variabel tak terpakai, pelanggaran akses `priv`/`mod`, dan
sejenisnya) beserta output atau pesan error yang diharapkan.

## Keamanan

Jangan laporkan kerentanan lewat issue atau PR publik. Gunakan
[GitHub Security Advisories](https://github.com/bwx1y/nara-lang/security/advisories/new);
detail cakupan ada di [`SECURITY.md`](SECURITY.md).

## Lisensi

Dirilis di bawah [Apache License 2.0](LICENSE).
