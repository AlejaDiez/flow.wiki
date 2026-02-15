# Welcome to the Flow Wiki

![Version](https://img.shields.io/badge/version-0.0.0--dev-blue) ![License](https://img.shields.io/badge/license-GPL# 3.0-orange)

**Flow** is a statically typed, compiled programming language developed to explore compiler design, parsing techniques, and code generation.


## ⚡ At a Glance

Here is what **Flow** looks like:

```flow
# Example: Fibonacci Sequence
fun printFibonacci(lim: int): void {
    fun fibonacci(n: int): int {
        if (n > 2) 
            return fibonacci(n - 1) + fibonacci(n - 2);
        else {
            match (n) {
                2: return 1;
                1: return 1;
                0: return 0;
            }
        }
    }

    loop (var i: int = 0; i <= lim; i += 1) {
        print(fibonacci(i));
    }
}
```

## 📚 Documentation Index

This wiki serves as both the user manual and the developer documentation for the compiler internals.

### 🚀 Getting Started

* **[Installation](Installation):** How to build the compiler from source.
* **[Compiler CLI](Compiler-CLI):** Usage of the command-line tool (flags, options).
* **[Roadmap](Roadmap):** Current status and future features.

### 📖 Language Reference

* **[Variables](Variables) & [Data Types](Data-Types):** Strong static typing, mutability rules, and primitive memory layout.
* **[Operators](Operators):** Arithmetic, logical, and bitwise operations including precedence rules.
* **[Comments](Comments):** Syntax for comments and documentation blocks.
* **[Control Flow](Control-Flow):** Conditionals, pattern matching, and iteration loops.
* **[Functions](Functions):** Function signatures, parameter passing conventions, return types, and scope.
* **[Objects](Objects):** Struct definitions, associated methods, memory alignment, and composition/inheritance.
* **[Concurrency](Concurrency):** Thread management, synchronization primitives, and async execution models.
* **[Libraries & Imports](Libraries-and-Imports) & [Standard Libraries](Standard-Libraries):** Module system organization, import syntax, and core API documentation.

### ⚙️ Compiler Internals

* **[Architecture](Architecture):** The pipeline from Source -> Lexer -> Parser -> AST -> CodeGen.
* **[Grammar (EBNF)](Grammar):** The formal definition of the language syntax.
* **[AST Structure](AST-Structure):** How the Abstract Syntax Tree is organized.

## 🤝 Contributing

This is a personal learning project, but suggestions are welcome! Please check the Issues tab for current bugs or the Roadmap to see what's coming next.
