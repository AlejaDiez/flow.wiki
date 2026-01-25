# Welcome to the Flow Wiki

**Flow** is a statically typed, compiled programming language developed to explore compiler design, parsing techniques, and code generation.

🚧 **Project Status**: _Active Development / Pre-Alpha This compiler is currently a Work in Progress. Syntax and features are subject to change._

## ⚡ At a Glance

Here is what **Flow** looks like:

```flow
# Example: Fibonacci Sequence
fun main() {
    var a: int = 0;
    var b: int = 1;
    var count: int = 0;

    loop (count < 10) {
        print(a);

        var temp: int = a + b;

        a = b;
        b = temp;
        count += 1;
    }
}
```

## 📚 Documentation Index

1. Getting Started
2. Language Syntax
3. Internals

## ✅ Current Features

- [x] Basic Arithmetic Expressions (+, -, \*, /, //, %, \*\*)
- [x] Var Declarations
- [x] Basic Types (int, bool)
- [x] Basic Comparision Expressions (==, !=, <, >, <=, >=)
- [x] Basic Logical Expressions (&&, ||, !)
- [ ] Control Flow (if, match, loop)
- [ ] Functions

## 🤝 Contributing

This is a personal learning project, but suggestions are welcome! Please check the Issues tab for current bugs or the Roadmap to see what's coming next.
