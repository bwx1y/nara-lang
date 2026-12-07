> [← 5. Grammar & Syntax](README.md) · Nara Specification v0.1.0

# E. Error Handling (`try`/`catch`/`throw`) & Type Casting (`is`, `as`, `as?`)

* A method returns exactly one value (`-> type`) or no value at all.
* `catch` blocks support **polymorphic type matching** (*typed catch*): catching an error class also catches all of its subclasses (for example `catch err: MathError` catches `DivisionError : MathError`).
* Accessing a field or method on an object whose value is `nil` throws `NilAccessError`, which can be caught by `try`/`catch` blocks.
* Type checking uses `is`, forced casting uses `as` (throws `Error` on failure), and safe casting uses `as?` (returns `nil` on failure).

```text
pub class MathError : Error {
    pub code: int

    pub init(message: str, code: int) {
        super(message)
        self.code = code
    }
}

pub class DivisionError : MathError {
    pub init(message: str) {
        super(message, 400)
    }
}

pub class Main {
    pub func run(args: []str) {
        # Typed Catch (supports inheritance)
        try {
            throw new DivisionError("Division by zero")
        } catch err: MathError {
            printLn("MathError (" + err.code.toStr() + "): " + err.message)
        } catch err: Error {
            printLn("Generic error: " + err.message)
        }

        # Type Check & Casting
        u: User = new Admin("Bob", 30, 1)
        if u is Admin {
            adm: Admin = u as Admin
            printLn(adm.greet())
        }
        optional: Admin = u as? Admin
    }
}
```
