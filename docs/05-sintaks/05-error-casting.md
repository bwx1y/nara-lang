> [← 5. Tata Bahasa & Sintaks](README.md) · Spesifikasi Nara v0.1.0

# E. Penanganan Error (`try`/`catch`/`throw`) & Type Casting (`is`, `as`, `as?`)

* Method hanya mengembalikan satu nilai (`-> tipe`) atau tanpa nilai kembalian.
* Blok `catch` mendukung **pencocokan tipe polimorfik** (*typed catch*): menangkap sebuah class error juga menangkap seluruh subclass-nya (misal `catch err: MathError` akan menangkap `DivisionError : MathError`).
* Mengakses field atau method pada objek bernilai `nil` melempar `NilAccessError` yang dapat ditangkap oleh blok `try`/`catch`.
* Cek tipe menggunakan `is`, casting paksa menggunakan `as` (melempar `Error` jika gagal), dan casting aman menggunakan `as?` (mengembalikan `nil` jika gagal).

```text
pub class MathError : Error {
    pub kode: int

    pub init(message: str, kode: int) {
        super(message)
        self.kode = kode
    }
}

pub class DivisionError : MathError {
    pub init(message: str) {
        super(message, 400)
    }
}

pub class Main {
    pub func run(args: []str) {
        # Typed Catch (mendukung pewarisan)
        try {
            throw new DivisionError("Pembagian nol")
        } catch err: MathError {
            printLn("MathError (" + err.kode.toStr() + "): " + err.message)
        } catch err: Error {
            printLn("Error Umum: " + err.message)
        }

        # Type Check & Casting
        u: User = new Admin("Budi", 30, 1)
        if u is Admin {
            adm: Admin = u as Admin
            printLn(adm.sapa())
        }
        opsional: Admin = u as? Admin
    }
}
```
