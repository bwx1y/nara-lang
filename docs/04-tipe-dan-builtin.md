> [← Daftar Isi](README.md) · Spesifikasi Nara v0.1.0

# 4. Kata Kunci (*Keywords*), Tipe Data & Built-in

## Kata Kunci Utama

| Kategori | Kata Kunci |
| :--- | :--- |
| **OOP & Visibilitas** | `pub`, `priv`, `protected`, `mod`, `class`, `interface`, `virtual`, `override`, `companion`, `object`, `init`, `super`, `new`, `self` |
| **Deklarasi & Modul** | `func`, `import`, `from`, `as`, `const` |
| **Kontrol Alur** | `if`, `then`, `elif`, `else`, `for`, `in`, `return`, `break`, `continue` |
| **Penanganan Error & Tipe** | `try`, `catch`, `throw`, `is`, `as`, `as?` |
| **Nilai Literal** | `true`, `false`, `nil` |

## Operator, Prioritas (*Precedence*) & String Literal

Urutan prioritas operator dari tertinggi ke terendah mengikuti standar bahasa modern:

1. Pengelompokan & Akses: `()`, `[]`, `.`
2. Unary: `!`, `-` (negasi), `&` (ambil alamat pointer), `*` (dereference pointer)
3. Perkalian & Pembagian: `*`, `/`, `%`
4. Penjumlahan & Pengurangan: `+`, `-`
5. Perbandingan & Cek Tipe: `<`, `<=`, `>`, `>=`, `is`, `as`, `as?`
6. Kesetaraan: `==`, `!=`
7. Logika AND: `&&`
8. Logika OR: `||`
9. Assignment: `=`, `+=`, `-=`, `*=`, `/=`

**String Literal:** Menggunakan tanda kutip ganda `"..."` dengan dukungan *escape sequence* standar (`\n`, `\t`, `\r`, `\"`, `\\`).

## Tipe Data Primitif, Koleksi & Pemetaannya ke Go

| Tipe Data | Deskripsi | Target di Go |
| :--- | :--- | :--- |
| `int` | Bilangan bulat | `int` |
| `float` | Bilangan desimal | `float64` |
| `str` | Teks / string berbasis Unicode rune | `string` |
| `bool` | Nilai logika (`true` / `false`) | `bool` |
| `*T` | Pointer eksplisit (terutama untuk *pass-by-reference* tipe primitif) | `*T` |
| `[]T` | Array dinamis (slice) bertipe `T` | `[]T` |
| `map[K]V` | Koleksi *key-value* dengan key `K` dan value `V` | `map[K]V` |

## Fungsi, Method Primitif & Class Bawaan (*Built-in*)

* **Fungsi Cetak Global:** `print(...)`, `printLn(...)`, `printf(format, ...)`
* **Konversi Primitif (OOP Method):** `.toInt()`, `.toFloat()`, `.toStr()` (contoh: `umur.toStr()`, `"42".toInt()`, `nilai.toFloat()`). Jika konversi dari `str` gagal (misal `"abc".toInt()`), runtime melempar `ParseError` yang dapat ditangkap oleh `try`/`catch`.
* **Hierarki Class Error Bawaan:**

  ```text
  pub class Error {
      pub message: str

      pub init(message: str) {
          self.message = message
      }
  }

  pub class NilAccessError : Error {
      pub init(message: str) {
          super(message)
      }
  }

  pub class ParseError : Error {
      pub init(message: str) {
          super(message)
      }
  }
  ```
