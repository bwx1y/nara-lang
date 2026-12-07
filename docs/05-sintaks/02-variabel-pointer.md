> [← 5. Tata Bahasa & Sintaks](README.md) · Spesifikasi Nara v0.1.0

# B. Variabel, Konstanta & Pointer (*Pass-by-Reference*)

* Variabel primitif/koleksi wajib langsung diinisialisasi. Objek `class` dapat diisi `new NamaClass(...)` atau `nil`.
* Seluruh objek `class` dan `interface` (termasuk saat pewarisan/implementasi) **otomatis *pass-by-reference*** (pointer di Go).
* Untuk mengirim tipe primitif secara *pass-by-reference* ke dalam parameter method, gunakan tipe `*T` bersama operator `&` dan `*`.

```text
umur: int = 25
umur = 26
pi: const float = 3.14

skor: []int = [10, 20, 30]
nilai: map[str]int = { "Budi": 90, "Siti": 95 }

# Contoh pass-by-reference untuk primitif
pub class Counter {
    pub func tambahSatu(angka: *int) {
        *angka = *angka + 1
    }
}
# Pemanggilan: counter.tambahSatu(&umur)
```
