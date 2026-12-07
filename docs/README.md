# Spesifikasi Bahasa Nara — v0.1.0 (Strict OOP Blueprint)

Dokumen acuan resmi bahasa Nara. Satu skema penomoran: versi spesifikasi sama
dengan versi rilis compiler, dan dokumen ini menetapkan lingkup **v0.1.0**.

Spesifikasi ditulis dalam bahasa Indonesia; ringkasan proyek tersedia dalam
[bahasa Inggris](../README.md) dan [bahasa Indonesia](../README.id.md).

Isi dipecah per bagian agar tiap topik bisa ditautkan dan ditinjau terpisah.
Nomor bagian (1–8 dan A–F) adalah penomoran internal dokumen, bukan versi.

## Daftar Isi

| # | Bagian | Isi |
| :--- | :--- | :--- |
| 1 | [Ikhtisar Arsitektur](01-ikhtisar.md) | Identitas bahasa, paradigma Strict OOP, sistem tipe, target eksekusi |
| 2 | [Struktur Proyek, Konfigurasi & CLI](02-struktur-proyek.md) | Folder standar, `config.yaml`, perintah CLI, kontrak entry point & sub-command |
| 3 | [Aturan Leksikal, Package & Visibilitas](03-leksikal-visibilitas.md) | Komentar `#`, ASI, aturan penamaan, 1 folder = 1 package, 4 tingkat visibilitas |
| 4 | [Kata Kunci, Tipe Data & Built-in](04-tipe-dan-builtin.md) | Keyword, prioritas operator, tipe primitif/koleksi, fungsi cetak, konversi, hierarki `Error` |
| 5 | [Tata Bahasa & Sintaks](05-sintaks/README.md) | Seluruh aturan sintaks — lihat rincian di bawah |
| 6 | [Interoperabilitas Standard Library Go](06-interop-stdlib.md) | Opsi A (wrapper OOP) vs Opsi B (auto-throw bridge) — dalam perancangan |
| 7 | [Pemetaan Transpilasi Nara → Go](07-pemetaan-transpilasi.md) | Strategi konkret tiap fitur saat diturunkan ke Go |
| 8 | [Alur Kerja Transpiler](08-pipeline.md) | Pipeline Lexer → Parser → Sema → Code Gen → `go build` |

### Bagian 5 — Tata Bahasa & Sintaks

| Sub | Berkas | Isi |
| :--- | :--- | :--- |
| A | [Impor Modul (Gaya TypeScript)](05-sintaks/01-import.md) | `import { User } from "models/user"`, alias `as`, wildcard `models/*` |
| B | [Variabel, Konstanta & Pointer](05-sintaks/02-variabel-pointer.md) | Inisialisasi wajib, pass-by-reference objek, `*T` dengan `&` dan `*` |
| C | [Operasi Koleksi & String](05-sintaks/03-koleksi-string.md) | `arr[i]`, `arr.len()`, `push`, `has`, `delete`, string berbasis rune |
| D | [Pemrograman Berorientasi Objek](05-sintaks/04-oop.md) | `class`, `init`, `companion object`, `virtual`/`override`, `super`, overloading |
| E | [Error Handling & Type Casting](05-sintaks/05-error-casting.md) | `try`/`catch` bertipe, `throw`, `is`, `as`, `as?` |
| F | [Kontrol Alur](05-sintaks/06-kontrol-alur.md) | `if`/`elif`/`else`, ternary `then`, `for` gaya C, `for` kondisi, lima bentuk `for ... in` |

## Cara Membaca

- **Kontributor compiler:** bagian 8 (pipeline) lalu 7 (pemetaan transpilasi)
  memberi gambaran implementasi; bagian 3 dan 4 mendefinisikan apa yang harus
  divalidasi `internal/sema`.
- **Pengguna bahasa:** bagian 2 (workflow CLI) lalu bagian 5 (sintaks).
- **Peninjau desain:** bagian 1, 3, dan 6 memuat keputusan arsitektur yang masih
  terbuka (khususnya siapa otoritas type checking dan strategi interop stdlib).

## Status

Bagian ini adalah **dokumen desain**, bukan deskripsi implementasi. Di `main`,
baru `internal/token` yang berisi kode; parser, sema, codegen, dan builder masih
placeholder. Estimasi biaya implementasi penuh dan usulan pemangkasan lingkup
v0.1.0 ada di [README proyek](../README.id.md#roadmap).
