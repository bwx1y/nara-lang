# 5. Tata Bahasa & Sintaks (*Syntax Rules*)

> [← Daftar Isi](../README.md) · Spesifikasi Nara v0.1.0

Aturan sintaks dikelompokkan menjadi enam sub-bagian. Setiap sub-bagian memuat
definisi aturan beserta contoh kode yang menjadi acuan parser dan code generator.

| Sub | Berkas | Isi |
| :--- | :--- | :--- |
| A | [Impor Modul (Gaya TypeScript)](01-import.md) | `import { User } from "models/user"`, alias `as`, wildcard `models/*` |
| B | [Variabel, Konstanta & Pointer](02-variabel-pointer.md) | Inisialisasi wajib, pass-by-reference objek, `*T` dengan `&` dan `*` |
| C | [Operasi Koleksi & String](03-koleksi-string.md) | `arr[i]`, `arr.len()`, `push`, `has`, `delete`, string berbasis rune |
| D | [Pemrograman Berorientasi Objek](04-oop.md) | `class`, `init`, `companion object`, `virtual`/`override`, `super`, overloading |
| E | [Error Handling & Type Casting](05-error-casting.md) | `try`/`catch` bertipe, `throw`, `is`, `as`, `as?` |
| F | [Kontrol Alur](06-kontrol-alur.md) | `if`/`elif`/`else`, ternary `then`, `for` gaya C, `for` kondisi, lima bentuk `for ... in` |

Batasan yang berlaku untuk seluruh sub-bagian:

- Method hanya mengembalikan satu nilai (`-> tipe`) atau tanpa nilai kembalian.
- Top-level file hanya boleh berisi `import`, `class`, dan `interface`
  (lihat [bagian 3](../03-leksikal-visibilitas.md)).
