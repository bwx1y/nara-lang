> [← Daftar Isi](README.md) · Spesifikasi Nara v0.1.0

# 2. Struktur Proyek, Konfigurasi & CLI Workflow

## Struktur Folder Standar

Saat proyek diinisialisasi (`nara init proyek_ku`), kerangka dasar berisi `config.yaml` dan `src/`. Folder `command/` dibuat secara dinamis saat menambahkan sub-command.

```text
proyek_ku/
├── config.yaml            # Metadata proyek (nama modul, versi, target Go)
├── src/                   # Kode sumber utama aplikasi
│   ├── main.nara          # Entry point utama (wajib berisi pub class Main { pub func run(args: []str) })
│   └── models/            # Satu folder = satu package Go (file di dalamnya bebas saling merujuk)
│       ├── user.nara      # Modul mandiri (diimpor dari "models/user" atau "models/*")
│       └── admin.nara     # Modul mandiri
├── command/               # (Dibuat otomatis saat menjalankan `nara add command`)
│   └── migrate.nara       # Sub-command proyek (file huruf kecil, class wajib PascalCase)
└── build/                 # Output file biner tunggal
    └── proyek_ku
```

## Skema Konfigurasi (`config.yaml`)

```yaml
name: proyek_ku
version: 0.1.0
go_version: "1.27.4"
entry: src/main.nara
dependencies: {}
```

## Perintah CLI Standar

| Perintah | Fungsi |
| :--- | :--- |
| `nara init <nama>` | Membuat kerangka proyek baru (`config.yaml` dan `src/main.nara`). |
| `nara run` | Mengompilasi proyek ke folder sementara dan langsung mengeksekusinya. |
| `nara build` | Mengompilasi `src/` dan `command/` menjadi **satu file biner** di `build/`. |
| `nara add command <nama>` | Membuat folder `command/` (jika belum ada) dan menghasilkan template `command/<nama>.nara` berisi `pub class <NamaPascalCase>`. |

## Kontrak Entry Point Utama (`src/main.nara`)

Entry point utama diseragamkan agar menerima argumen CLI (`args: []str`), konsisten dengan kontrak sub-command:

```text
pub class Main {
    pub func run(args: []str) {
        printLn("Aplikasi berjalan")
    }
}
```

## Kontrak & Mekanisme Eksekusi Sub-Command (`command/`)

* Nama file di dalam `command/` menggunakan huruf kecil sesuai nama sub-command (misal `command/migrate.nara`).
* Nama `class` di dalamnya **wajib PascalCase** sesuai aturan penamaan class (misal `pub class Migrate`).
* Contoh hasil `nara add command migrate`:

  ```text
  pub class Migrate {
      pub func run(args: []str) {
          # Logika command migrate di sini
      }
  }
  ```

* Saat biner dijalankan dengan argumen sub-command (`./proyek_ku migrate`), *router* CLI otomatis menginstansiasi `Migrate` dan memanggil `run(os.Args[2:])`. Jika tanpa sub-command, program menjalankan `Main.run(os.Args[1:])`.
