> [← 5. Tata Bahasa & Sintaks](README.md) · Spesifikasi Nara v0.1.0

# F. Kontrol Alur (`if`/`elif`/`else`, Ternary, `for`, `for-each`)

## 1. Percabangan & Ternary

Ekspresi *ternary* wajib menggunakan kata kunci `then` sebagai pemisah kondisi agar bebas ambiguitas pada parser:

```text
if umur < 13 {
    printLn("Anak-anak")
} elif umur >= 13 && umur < 18 {
    printLn("Remaja")
} else {
    printLn("Dewasa")
}

status: str = if umur >= 18 then "Dewasa" else "Anak"
```

## 2. Perulangan (`for` & `for-each`)

```text
# 1. Perulangan gaya C / Go
for i: int = 0; i < 5; i += 1 {
    printLn(i)
}

# 2. Perulangan kondisi (pengganti while)
for umur < 30 {
    umur += 1
}

# 3. For-each pada Slice (Nilai saja)
for item in items {
    printLn(item)
}

# 4. For-each pada Slice (Indeks + Nilai)
for i, item in items {
    printLn(i.toStr() + ": " + item)
}

# 5. For-each pada Map (Key + Value)
for k, v in scores {
    printLn(k + " = " + v.toStr())
}

# 6. For-each pada Map (Key saja)
for k in scores {
    printLn(k)
}

# 7. For-each pada String (Karakter Unicode rune sebagai str panjang 1)
for ch in text {
    printLn(ch)
}
```
