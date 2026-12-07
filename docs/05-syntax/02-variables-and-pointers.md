> [← 5. Grammar & Syntax](README.md) · Nara Specification v0.1.0

# B. Variables, Constants & Pointers (*Pass-by-Reference*)

* Primitive/collection variables must be initialized immediately. A `class` object may be assigned `new ClassName(...)` or `nil`.
* Every `class` and `interface` object (including under inheritance/implementation) is **automatically *pass-by-reference*** (a pointer in Go).
* To pass a primitive type *by reference* into a method parameter, use the `*T` type together with the `&` and `*` operators.

```text
age: int = 25
age = 26
pi: const float = 3.14

scores: []int = [10, 20, 30]
grades: map[str]int = { "Alice": 90, "Bob": 95 }

# Pass-by-reference example for a primitive
pub class Counter {
    pub func increment(value: *int) {
        *value = *value + 1
    }
}
# Call: counter.increment(&age)
```
