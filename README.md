# **🧠 SimpleLang Compiler - Vicharak Assignment**
## 📘 Overview

This project implements a simple compiler structure for the Vicharak Assignment.
It simulates the key phases of compilation — Lexical Analysis, Parsing, and Code Generation — using the C language.

## 🧩 Modules
| File        | Description                                                        |
| ----------- | ------------------------------------------------------------------ |
| `lexer.c`   | Performs lexical analysis and prints tokens from the input source. |
| `parser.c`  | Simulates syntax checking (mock parser).                           |
| `codegen.c` | Represents the code generation process.                            |
| `main.c`    | Integrates all compiler modules and executes them sequentially.    |
| `input.txt` | Input source code used by the lexer.                               |

## ⚙️ How to Compile and Run

gcc lexer.c -o lexer.exe
gcc parser.c -o parser.exe
gcc codegen.c -o codegen.exe
gcc main.c -o main.exe

./lexer.exe
./parser.exe
./codegen.exe
./main.exe


## 🖥️ Sample Output
SimpleLang Compiler starting...
Lexer module running successfully!
Parser module running successfully!
Code generation module running successfully!
Compilation process completed successfully!


## 👤 Author
Subba Raju Nadapana
🎓 B.Tech – Computer Science and Engineering (2023)
📘 Assignment submitted to Vicharak Computers LLP

## 🏷️ Technologies Used

C Programming

GCC Compiler

VS Code / Windows Terminal