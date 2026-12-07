> [← Table of Contents](README.md) · Nara Specification v0.1.0

# 4. Keywords, Types & Built-ins

## Main Keywords

| Category | Keywords |
| :--- | :--- |
| **OOP & Visibility** | `pub`, `priv`, `protected`, `mod`, `class`, `interface`, `virtual`, `override`, `companion`, `object`, `init`, `super`, `new`, `self` |
| **Declarations & Modules** | `func`, `import`, `from`, `as`, `const` |
| **Control Flow** | `if`, `then`, `elif`, `else`, `for`, `in`, `return`, `break`, `continue` |
| **Error Handling & Types** | `try`, `catch`, `throw`, `is`, `as`, `as?` |
| **Literal Values** | `true`, `false`, `nil` |

## Operators, Precedence & String Literals

Operator precedence, from highest to lowest, follows modern language standards:

1. Grouping & access: `()`, `[]`, `.`
2. Unary: `!`, `-` (negation), `&` (take pointer address), `*` (pointer dereference)
3. Multiplication & division: `*`, `/`, `%`
4. Addition & subtraction: `+`, `-`
5. Comparison & type checks: `<`, `<=`, `>`, `>=`, `is`, `as`, `as?`
6. Equality: `==`, `!=`
7. Logical AND: `&&`
8. Logical OR: `||`
9. Assignment: `=`, `+=`, `-=`, `*=`, `/=`

**String Literals:** Double quotes `"..."` with standard *escape sequences* (`\n`, `\t`, `\r`, `\"`, `\\`).

## Primitive Types, Collections & Their Go Mapping

| Type | Description | Go Target |
| :--- | :--- | :--- |
| `int` | Integer | `int` |
| `float` | Decimal number | `float64` |
| `str` | Text / Unicode rune based string | `string` |
| `bool` | Logical value (`true` / `false`) | `bool` |
| `*T` | Explicit pointer (mainly for *pass-by-reference* of primitive types) | `*T` |
| `[]T` | Dynamic array (slice) of `T` | `[]T` |
| `map[K]V` | *Key-value* collection with key `K` and value `V` | `map[K]V` |

## Functions, Primitive Methods & Built-in Classes

* **Global Print Functions:** `print(...)`, `printLn(...)`, `printf(format, ...)`
* **Primitive Conversions (OOP Methods):** `.toInt()`, `.toFloat()`, `.toStr()` (for example `age.toStr()`, `"42".toInt()`, `value.toFloat()`). If conversion from `str` fails (e.g. `"abc".toInt()`), the runtime throws `ParseError`, which can be caught by `try`/`catch`.
* **Built-in Error Class Hierarchy:**

  ```text
  pub class Error {
      pub message: str

      pub init(message: str) {
          self.message = message
      }
  }

  pub class NilAccessError : Error {
      pub init(message: str) {
          super(message)
      }
  }

  pub class ParseError : Error {
      pub init(message: str) {
          super(message)
      }
  }
  ```
