> [← Daftar Isi](README.md) · Spesifikasi Nara v0.1.0

# 1. Ikhtisar Arsitektur

* **Nama Bahasa & Ekstensi:** **Nara** (`.nara`)
* **Tujuan:** General-purpose programming language
* **Paradigma:** **Strict Object-Oriented Programming (Strict OOP)** — seluruh logika program wajib dibungkus di dalam `class` (atau kontrak `interface`), dengan dukungan enkapsulasi 4-tingkat (`pub`, `priv`, `protected`, `mod`), pewarisan & polimorfisme (`virtual`, `override`, *method overloading*), `companion object`, serta tanpa *top-level function* maupun variabel global.
* **Sistem Tipe:** Static Typing — **Semantic Analyzer Nara (`internal/sema`)** adalah satu-satunya *source of truth* untuk seluruh validasi tipe, visibilitas, *overloading*, dan resolusi simbol. Go Compiler hanya berperan sebagai *backend* kompilasi ke biner native.
* **Manajemen Memori:** Otomatis menggunakan *Garbage Collector* (via Go Runtime).
* **Target Eksekusi:** Transpilasi ke kode sumber **Go (`.go`)** di direktori sementara, lalu dikompilasi langsung menjadi satu file biner native (`Single Binary`).
