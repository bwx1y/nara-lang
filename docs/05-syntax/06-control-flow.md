> [← 5. Grammar & Syntax](README.md) · Nara Specification v0.1.0

# F. Control Flow (`if`/`elif`/`else`, Ternary, `for`, `for-each`)

## 1. Branching & Ternary

A *ternary* expression must use the `then` keyword as the condition separator, keeping the parser free of ambiguity:

```text
if age < 13 {
    printLn("Child")
} elif age >= 13 && age < 18 {
    printLn("Teenager")
} else {
    printLn("Adult")
}

status: str = if age >= 18 then "Adult" else "Child"
```

## 2. Loops (`for` & `for-each`)

```text
# 1. C / Go style loop
for i: int = 0; i < 5; i += 1 {
    printLn(i)
}

# 2. Condition loop (while replacement)
for age < 30 {
    age += 1
}

# 3. For-each over a slice (value only)
for item in items {
    printLn(item)
}

# 4. For-each over a slice (index + value)
for i, item in items {
    printLn(i.toStr() + ": " + item)
}

# 5. For-each over a map (key + value)
for k, v in scores {
    printLn(k + " = " + v.toStr())
}

# 6. For-each over a map (key only)
for k in scores {
    printLn(k)
}

# 7. For-each over a string (Unicode runes as a str of length 1)
for ch in text {
    printLn(ch)
}
```
