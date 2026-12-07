> [← Daftar Isi](README.md) · Spesifikasi Nara v0.1.0

# 3. Aturan Leksikal, Package, Visibilitas & Kebersihan Kode

## Aturan Leksikal & Penamaan

* **Komentar:** Menggunakan tanda pagar `#` untuk komentar satu baris.
* **Pemisah Statement (*Newline*):** Akhir baris (`\n`) otomatis mengakhiri *statement* menggunakan mekanisme **Automatic Semicolon Insertion (ASI)** pada Lexer (mirip Go). Ekspresi panjang yang dipotong setelah operator (`+`, `&&`, `,`, dll.) tetap dianggap satu *statement*.
* **Blok Kode:** Menggunakan kurung kurawal `{ }` untuk cakupan blok, kecuali pada ekspresi *ternary*.
* **Aturan Penamaan Class (Anti-Konflik Kapitalisasi):** Seluruh deklarasi `class` dan `interface` **wajib diawali huruf besar (`PascalCase`)**. Dalam satu `class`, tidak boleh ada dua member dengan nama sama yang hanya dibedakan kapitalisasi huruf pertamanya.
* **Strict Class-Only Rule:** Pada level teratas (*top-level*) sebuah file `.nara`, hanya `import`, `class`, dan `interface` yang diizinkan.
* **Strict Unused Policy:** Variabel lokal dan `import` yang tidak terpakai akan menggagalkan proses `nara run` maupun `nara build`.

## Pemetaan Package Go & Aturan Circular Import

* **1 Folder = 1 Package Go:** Seluruh file `.nara` yang berada di dalam folder yang sama dikompilasi ke dalam satu package Go yang sama (mengikuti konvensi Go dan Java).
* File-file di dalam folder yang sama dapat saling mereferensikan secara bebas tanpa memicu *circular import*.
* *Circular import* tetap dilarang secara ketat di level antar-folder (antar-package) dan akan ditolak oleh `internal/sema`.

## Modifier Visibilitas (4 Tingkat)

Seluruh aturan akses divalidasi secara penuh oleh **Semantic Analyzer (`internal/sema`)** sebelum transpilasi ke Go.

| Modifier | Cakupan Akses | Representasi di Go |
| :--- | :--- | :--- |
| `pub` | Terbuka untuk seluruh file/modul di dalam proyek. | Huruf awal kapital (exported) |
| `protected` | Hanya dapat diakses oleh class itu sendiri dan seluruh subclass-nya (termasuk lintas folder/package). | Huruf awal kapital *(divalidasi `internal/sema`)* |
| `mod` | Terbuka untuk seluruh file dalam satu folder/package yang sama, tertutup bagi folder luar. | Huruf awal kecil (unexported) |
| `priv` *(default)* | Hanya dapat diakses di dalam class yang sama. | Huruf awal kecil *(divalidasi `internal/sema` antar-class dalam satu folder)* |
