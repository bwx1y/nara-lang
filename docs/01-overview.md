> [← Table of Contents](README.md) · Nara Specification v0.1.0

# 1. Architecture Overview

* **Language Name & Extension:** **Nara** (`.nara`)
* **Purpose:** General-purpose programming language
* **Paradigm:** **Strict Object-Oriented Programming (Strict OOP)** — all program logic must be wrapped inside a `class` (or an `interface` contract), with 4-level encapsulation (`pub`, `priv`, `protected`, `mod`), inheritance & polymorphism (`virtual`, `override`, *method overloading*), `companion object`, and no *top-level functions* or global variables.
* **Type System:** Static Typing — the **Nara Semantic Analyzer (`internal/sema`)** is the single *source of truth* for all type, visibility, *overloading*, and symbol-resolution validation. The Go compiler acts only as the *backend* that compiles to a native binary.
* **Memory Management:** Automatic, via the *Garbage Collector* (Go runtime).
* **Execution Target:** Transpilation to **Go source (`.go`)** in a temporary directory, then compilation straight into a single native binary file (`Single Binary`).
