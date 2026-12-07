> [← 5. Tata Bahasa & Sintaks](README.md) · Spesifikasi Nara v0.1.0

# D. Pemrograman Berorientasi Objek (`class`, `companion object`, `virtual`/`override`, *Overloading*)

## 1. Class, Constructor (`init`), Default Constructor & `companion object`

* Class tanpa `init` otomatis mendapatkan *default constructor* kosong (`new NamaClass()`).
* Anggota statis (konstanta atau utility method milik class) didefinisikan di dalam blok `companion object { ... }` bergaya Kotlin.

```text
pub class User {
    companion object {
        pub DEFAULT_ROLE: const str = "member"

        pub func createGuest() -> User {
            return new User("Tamu", 0)
        }
    }

    pub nama: str
    protected umur: int
    mod internalId: int
    priv secret: str

    pub init(nama: str, umur: int) {
        self.nama = nama
        self.umur = umur
        self.internalId = 1
        self.secret = "xyz"
    }

    pub virtual func sapa() -> str {
        return "Halo, " + self.nama
    }
}

# Akses companion object:
# role: str = User.DEFAULT_ROLE
# tamu: User = User.createGuest()
```

## 2. Pewarisan, Polimorfisme (`virtual`/`override`), `super`, & *Method Overloading*

* Tanda `:` digunakan untuk pewarisan class dan implementasi interface (parent class di posisi paling awal, diikuti interface).
* Method yang boleh ditimpa di child class wajib ditandai `virtual` pada parent dan `override` pada child (gaya C#).
* *Method overloading* didukung berdasarkan perbedaan jumlah atau tipe parameter.

```text
pub interface Penyapa {
    func sapa() -> str
}

pub class Admin : User, Penyapa {
    pub level: int

    pub init(nama: str, umur: int, level: int) {
        super(nama, umur)         # Memanggil constructor parent
        self.level = level
    }

    pub override func sapa() -> str {
        return super.sapa() + " (Admin Level " + self.level.toStr() + ")"
    }

    # Method Overloading
    pub func log(pesan: str) {
        printLn("[LOG] " + pesan)
    }

    pub func log(pesan: str, kode: int) {
        printLn("[" + kode.toStr() + "] " + pesan)
    }
}
```
