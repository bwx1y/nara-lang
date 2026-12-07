> [← Daftar Isi](README.md) · Spesifikasi Nara v0.1.0

# 6. Interoperabilitas dengan Standard Library Go *(Dalam Perancangan)*

Karena Nara melarang *multiple return values* sedangkan banyak fungsi standar Go mengembalikan `(T, error)`, strategi integrasi *stdlib* Go ditetapkan memiliki dua opsi arsitektur untuk tahap implementasi berikutnya:

1. **Opsi A — Stdlib OOP Wrapper (Disarankan):** Menyediakan pustaka bawaan berorientasi objek (misal `File.read("a.txt")`, `Json.parse(teks)`) yang membungkus paket Go dan otomatis melempar `throw Error` saat terjadi kegagalan.
2. **Opsi B — Auto-Throw Bridge:** Mengizinkan impor langsung paket Go dengan transpiler membaca metadata tipe (`go/types`) dan otomatis mengubah *return* `(T, error)` menjadi `panic(NewError(err.Error()))`.
