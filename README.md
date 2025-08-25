# Simple C Shell

A lightweight custom shell implemented in C. It supports basic built-in commands like `cd`, `help`, and `exit`, as well as executing external system commands using `fork()` and `execvp()`.

## 📋 Features

- Built-in Commands:
  - `cd <dir>` – Change directory
  - `help` – Show available commands
  - `exit` – Exit the shell
- External command execution (e.g., `ls`, `pwd`, `gcc`, etc.)
- Command parsing with whitespace delimiters
- Dynamic memory allocation for input parsing
- Proper process management using `fork()`, `execvp()`, and `waitpid()`

---

## 🛠️ Build Instructions

You need a C compiler (like `gcc`) and a Unix-like environment (Linux or macOS).

### 🔧 Compile

```bash
gcc -o myshell shell.c
