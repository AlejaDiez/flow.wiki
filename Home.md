# Welcome to the Flow Wiki

**Flow** is a statically typed, compiled programming language developed to explore compiler design, parsing techniques, and code generation.

🚧 **Project Status**: _Active Development / Pre-Alpha This compiler is currently a Work in Progress. Syntax and features are subject to change._

## ⚡ At a Glance

Here is what **Flow** looks like:

```flow
# Example: Fibonacci Sequence
fun printFibonacci(lim: int): void {
    var num: int;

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

1. Getting Started
2. Language Syntax
3. Internals

## ✅ Current Features

- [x] Basic Arithmetic Expressions (+, -, \*, /, %, \*\*)
- [x] Var and Const Declarations
- [x] Basic Types (int, bool)
- [x] Basic Comparision Expressions (==, !=, <, >, <=, >=)
- [x] Basic Logical Expressions (&&, ||, !)
- [x] Control Flow (if, match, loop)
- [x] Functions

## 🤝 Contributing

This is a personal learning project, but suggestions are welcome! Please check the Issues tab for current bugs or the Roadmap to see what's coming next.
