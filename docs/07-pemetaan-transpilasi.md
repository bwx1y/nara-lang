> [← Daftar Isi](README.md) · Spesifikasi Nara v0.1.0

# 7. Tabel Pemetaan Transpilasi (Nara -> Go)

| Fitur | Sintaks Nara | Strategi Transpilasi ke Go |
| :--- | :--- | :--- |
| **Package & Impor** | `import { User } from "models/*"` | 1 folder = 1 package Go; resolusi oleh `internal/sema` -> `import "<mod>/models"` |
| **Class & Subtyping** | `pub class User { ... }` | `type User struct { vtable User__Iface; ... }` + hidden interface `User__Iface` |
| **Virtual & Override** | `pub override func sapa() -> str` | Method pada `*Admin`; constructor `NewAdmin()` menyuntikkan `self` ke `User.vtable` agar *dynamic dispatch* berjalan |
| **Method Overloading** | `log(s: str)` & `log(s: str, c: int)` | *Name mangling* -> `Log_str(s string)` & `Log_str_int(s string, c int)` |
| **Companion Object** | `companion object { pub PI: const float = 3.14 }` | Singleton / variabel package-level berprefiks (`Math__Companion.PI`) |
| **Visibility `protected`/`mod`/`priv`** | `protected` / `mod` / `priv` | Divalidasi penuh oleh `internal/sema`; `protected` -> kapital (exported), `mod`/`priv` -> huruf kecil (unexported) |
| **Collection & String Ops** | `arr.push(x)`, `m.has(k)`, `teks.len()`, `teks[i]` | `arr = append(arr, x)`, `runtime.MapHas(m, k)`, `utf8.RuneCountInString(teks)`, `runtime.StrAt(teks, i)` |
| **For-Each String** | `for ch in text { ... }` | `for _, __r := range text { ch := string(__r); ... }` |
| **Typed Catch (Polimorfik)** | `catch err: MathError { ... }` | Pemeriksaan hierarki runtime/interface agar subclass (misal `*DivisionError`) cocok dengan `*MathError` |
| **Nil Access** | `obj.field` saat `obj == nil` | `recover()` menangkap `runtime.Error` Go di dalam `try` dan mengonversinya menjadi `*NilAccessError` |
| **Try dengan `return`/`break`** | `try { return 42 } catch ...` | Menyuntikkan *control flag* (`__hasRet`/`__retVal` atau `__ctrl`) di luar IIFE `func() { defer ... }()` |
| **Type Check & Cast** | `u is Admin` / `u as? Admin` / `u as Admin` | Type assertion Go (`_, ok := u.(*Admin)`, panic `Error` jika `as` gagal, `nil` jika `as?` gagal) |
