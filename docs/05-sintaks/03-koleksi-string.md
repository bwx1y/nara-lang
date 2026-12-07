> [← 5. Tata Bahasa & Sintaks](README.md) · Spesifikasi Nara v0.1.0

# C. Operasi Dasar Koleksi (`[]T`, `map[K]V`, `str`)

Seluruh operasi string utama (`teks[i]`, `teks.len()`, dan `for ch in teks`) diseragamkan berbasis **Unicode rune (karakter)**. Akses berbasis byte disediakan melalui method terpisah `.bytes()` dan `.byteLen()`.

| Operasi | Sintaks Nara | Hasil Transpile Go |
| :--- | :--- | :--- |
| **Indexing Slice/Map** | `arr[0]` / `nilai["Budi"]` | `arr[0]` / `nilai["Budi"]` |
| **Indexing String (Rune)** | `teks[0]` *(mengembalikan `str` panjang 1)* | `runtime.StrAt(teks, 0)` |
| **Slicing** | `arr[1:4]` | `arr[1:4]` |
| **Panjang Data** | `arr.len()` / `m.len()` / `teks.len()` *(jumlah rune)* | `len(arr)` / `len(m)` / `utf8.RuneCountInString(teks)` |
| **Byte String** | `teks.byteLen()` / `teks.bytes()` | `len(teks)` / `[]byte(teks)` |
| **Cek Kosong** | `arr.isEmpty()` / `m.isEmpty()` / `teks.isEmpty()` | `len(arr) == 0` / `len(m) == 0` / `len(teks) == 0` |
| **Tambah Elemen Slice** | `arr.push(item)` / `self.items.push(item)` *(diizinkan pada variabel & properti assignable; dilarang pada hasil fungsi seperti `f().push(x)`)* | `arr = append(arr, item)` |
| **Hapus Map Key** | `m.delete(key)` | `delete(m, key)` |
| **Cek Keberadaan Key** | `m.has(key)` *(mengembalikan `bool`)* | `runtime.MapHas(m, key)` |
