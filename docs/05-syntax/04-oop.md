> [← 5. Grammar & Syntax](README.md) · Nara Specification v0.1.0

# D. Object-Oriented Programming (`class`, `companion object`, `virtual`/`override`, *Overloading*)

## 1. Class, Constructor (`init`), Default Constructor & `companion object`

* A class without `init` automatically gets an empty *default constructor* (`new ClassName()`).
* Static members (constants or utility methods owned by the class) are defined inside a Kotlin-style `companion object { ... }` block.

```text
pub class User {
    companion object {
        pub DEFAULT_ROLE: const str = "member"

        pub func createGuest() -> User {
            return new User("Guest", 0)
        }
    }

    pub name: str
    protected age: int
    mod internalId: int
    priv secret: str

    pub init(name: str, age: int) {
        self.name = name
        self.age = age
        self.internalId = 1
        self.secret = "xyz"
    }

    pub virtual func greet() -> str {
        return "Hello, " + self.name
    }
}

# Companion object access:
# role: str = User.DEFAULT_ROLE
# guest: User = User.createGuest()
```

## 2. Inheritance, Polymorphism (`virtual`/`override`), `super` & *Method Overloading*

* The `:` sign is used for class inheritance and interface implementation (the parent class comes first, followed by interfaces).
* A method that may be overridden in a child class must be marked `virtual` in the parent and `override` in the child (C# style).
* *Method overloading* is supported based on differing parameter counts or types.

```text
pub interface Greeter {
    func greet() -> str
}

pub class Admin : User, Greeter {
    pub level: int

    pub init(name: str, age: int, level: int) {
        super(name, age)          # Calls the parent constructor
        self.level = level
    }

    pub override func greet() -> str {
        return super.greet() + " (Admin Level " + self.level.toStr() + ")"
    }

    # Method Overloading
    pub func log(message: str) {
        printLn("[LOG] " + message)
    }

    pub func log(message: str, code: int) {
        printLn("[" + code.toStr() + "] " + message)
    }
}
```
