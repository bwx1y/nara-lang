> [← Table of Contents](README.md) · Nara Specification v0.1.0

# 3. Lexical Rules, Packages, Visibility & Code Cleanliness

## Lexical & Naming Rules

* **Comments:** A hash sign `#` starts a single-line comment.
* **Statement Separator (*Newline*):** End of line (`\n`) terminates a *statement* automatically through **Automatic Semicolon Insertion (ASI)** in the lexer (similar to Go). A long expression split after an operator (`+`, `&&`, `,`, etc.) is still treated as one *statement*.
* **Code Blocks:** Curly braces `{ }` delimit block scope, except for *ternary* expressions.
* **Class Naming Rule (Capitalization Conflict Guard):** Every `class` and `interface` declaration **must start with an uppercase letter (`PascalCase`)**. Within a single `class`, two members may not share a name that differs only in the capitalization of the first letter.
* **Strict Class-Only Rule:** At the *top level* of a `.nara` file, only `import`, `class`, and `interface` are allowed.
* **Strict Unused Policy:** Unused local variables and `import`s fail both `nara run` and `nara build`.

## Go Package Mapping & Circular Import Rules

* **1 Folder = 1 Go Package:** Every `.nara` file inside the same folder compiles into the same Go package (following Go and Java conventions).
* Files inside the same folder may reference each other freely without triggering a *circular import*.
* *Circular imports* remain strictly forbidden across folders (across packages) and are rejected by `internal/sema`.

## Visibility Modifiers (4 Levels)

Every access rule is fully validated by the **Semantic Analyzer (`internal/sema`)** before transpilation to Go.

| Modifier | Access Scope | Go Representation |
| :--- | :--- | :--- |
| `pub` | Open to every file/module in the project. | Uppercase first letter (exported) |
| `protected` | Accessible only by the class itself and all of its subclasses (including across folders/packages). | Uppercase first letter *(validated by `internal/sema`)* |
| `mod` | Open to every file in the same folder/package, closed to other folders. | Lowercase first letter (unexported) |
| `priv` *(default)* | Accessible only inside the same class. | Lowercase first letter *(validated by `internal/sema` between classes in one folder)* |
