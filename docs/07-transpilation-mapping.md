> [← Table of Contents](README.md) · Nara Specification v0.1.0

# 7. Transpilation Mapping Table (Nara -> Go)

| Feature | Nara Syntax | Go Transpilation Strategy |
| :--- | :--- | :--- |
| **Package & Imports** | `import { User } from "models/*"` | 1 folder = 1 Go package; resolved by `internal/sema` -> `import "<mod>/models"` |
| **Class & Subtyping** | `pub class User { ... }` | `type User struct { vtable User__Iface; ... }` + hidden `User__Iface` interface |
| **Virtual & Override** | `pub override func greet() -> str` | Methods on `*Admin`; the `NewAdmin()` constructor injects `self` into `User.vtable` so *dynamic dispatch* works |
| **Method Overloading** | `log(s: str)` & `log(s: str, c: int)` | *Name mangling* -> `Log_str(s string)` & `Log_str_int(s string, c int)` |
| **Companion Object** | `companion object { pub PI: const float = 3.14 }` | Singleton / prefixed package-level variable (`Math__Companion.PI`) |
| **Visibility `protected`/`mod`/`priv`** | `protected` / `mod` / `priv` | Fully validated by `internal/sema`; `protected` -> uppercase (exported), `mod`/`priv` -> lowercase (unexported) |
| **Collection & String Ops** | `arr.push(x)`, `m.has(k)`, `text.len()`, `text[i]` | `arr = append(arr, x)`, `runtime.MapHas(m, k)`, `utf8.RuneCountInString(text)`, `runtime.StrAt(text, i)` |
| **For-Each String** | `for ch in text { ... }` | `for _, __r := range text { ch := string(__r); ... }` |
| **Typed Catch (Polymorphic)** | `catch err: MathError { ... }` | Runtime/interface hierarchy check so subclasses (e.g. `*DivisionError`) match `*MathError` |
| **Nil Access** | `obj.field` when `obj == nil` | `recover()` catches the Go `runtime.Error` inside `try` and converts it to `*NilAccessError` |
| **Try with `return`/`break`** | `try { return 42 } catch ...` | Injecting a *control flag* (`__hasRet`/`__retVal` or `__ctrl`) outside the IIFE `func() { defer ... }()` |
| **Type Check & Cast** | `u is Admin` / `u as? Admin` / `u as Admin` | Go type assertion (`_, ok := u.(*Admin)`, panic `Error` when `as` fails, `nil` when `as?` fails) |
