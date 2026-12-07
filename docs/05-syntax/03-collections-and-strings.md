> [← 5. Grammar & Syntax](README.md) · Nara Specification v0.1.0

# C. Basic Collection Operations (`[]T`, `map[K]V`, `str`)

All primary string operations (`text[i]`, `text.len()`, and `for ch in text`) are standardized on **Unicode runes (characters)**. Byte-based access is provided through the separate `.bytes()` and `.byteLen()` methods.

| Operation | Nara Syntax | Go Transpilation Result |
| :--- | :--- | :--- |
| **Slice/Map Indexing** | `arr[0]` / `grades["Alice"]` | `arr[0]` / `grades["Alice"]` |
| **String Indexing (Rune)** | `text[0]` *(returns a `str` of length 1)* | `runtime.StrAt(text, 0)` |
| **Slicing** | `arr[1:4]` | `arr[1:4]` |
| **Data Length** | `arr.len()` / `m.len()` / `text.len()` *(rune count)* | `len(arr)` / `len(m)` / `utf8.RuneCountInString(text)` |
| **String Bytes** | `text.byteLen()` / `text.bytes()` | `len(text)` / `[]byte(text)` |
| **Empty Check** | `arr.isEmpty()` / `m.isEmpty()` / `text.isEmpty()` | `len(arr) == 0` / `len(m) == 0` / `len(text) == 0` |
| **Append Slice Element** | `arr.push(item)` / `self.items.push(item)` *(allowed on variables & assignable properties; forbidden on function results such as `f().push(x)`)* | `arr = append(arr, item)` |
| **Delete Map Key** | `m.delete(key)` | `delete(m, key)` |
| **Key Existence Check** | `m.has(key)` *(returns `bool`)* | `runtime.MapHas(m, key)` |
