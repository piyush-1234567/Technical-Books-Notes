# Chapter 01 – Getting Started with Rust

## 1. Introduction to Rust

Rust is a systems programming language designed to provide:

- Memory safety
- High performance
- Reliability
- Fearless concurrency
- Developer productivity
- Zero-cost abstractions

### Applications of Rust

- Operating systems
- Web services
- Command-line tools
- Embedded systems
- Machine learning
- Systems programming

---

## 2. Installing Rust

Rust is installed using `rustup`, a tool for managing Rust versions and associated tools.

### Installation on Linux/macOS

```bash
curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

### Verify Installation

```bash
rustc --version
cargo --version
```

### Essential Rust Tools

| Tool | Purpose |
|------|---------|
| rustc | Rust compiler |
| rustup | Rust toolchain manager |
| cargo | Package manager and build system |
| rustfmt | Code formatter |
| rust-analyzer | IDE language support |

### Updating Rust

```bash
rustup update
```

### Uninstalling Rust

```bash
rustup self uninstall
```

### Opening Offline Documentation

```bash
rustup doc
```

### Opening the Rust Book

```bash
rustup doc --book
```

---

## 3. Hello, World!

### Project Directory Setup

```bash
mkdir -p ~/projects/hello_world
cd ~/projects/hello_world
```

### Creating a Rust File

```bash
touch main.rs
```

### Source Code

```rust
fn main() {
    println!("Hello, world!");
}
```

### Output

```text
Hello, world!
```

---

## 4. Anatomy of a Rust Program

```rust
fn main() {
    println!("Hello, world!");
}
```

| Component | Description |
|-----------|-------------|
| `fn` | Keyword used to declare a function |
| `main` | Entry point of an executable program |
| `()` | Function parameter list |
| `{}` | Function body |
| `println!` | Macro that prints text to the terminal |
| `!` | Indicates a macro invocation |
| `"Hello, world!"` | String literal |
| `;` | Terminates the statement |

### Key Points

- Rust source files use the `.rs` extension.
- Every executable Rust program requires a `main` function.
- Macros are invoked using `!`.
- Most statements end with a semicolon.
- Rust follows snake_case naming conventions for functions and variables.

---

## 5. Compilation and Execution

Rust is an ahead-of-time (AOT) compiled language.

### Compilation

```bash
rustc main.rs
```

### Execution

```bash
./main
```

### Compilation Process

```text
Source Code (main.rs)
         |
         v
    Rust Compiler
       (rustc)
         |
         v
   Executable Binary
         |
         v
      Execution
```

### Generated Files

```text
hello_world/
├── main.rs
└── main
```

- `main.rs` – Source code.
- `main` – Compiled executable.

### Important Note

A compiled Rust executable can run on a compatible system without installing the Rust compiler.

---

## 6. Introduction to Cargo

Cargo is Rust's package manager and build system.

### Responsibilities of Cargo

- Project creation
- Code compilation
- Dependency management
- Testing
- Build automation
- Package publishing

### What are Dependencies?

External libraries required by a project.

### What are Crates?

A crate is a compilation unit in Rust.

Two primary types:

- **Binary crate:** Produces an executable.
- **Library crate:** Provides reusable functionality.

---

## 7. Creating a Cargo Project

```bash
cargo new hello_cargo
cd hello_cargo
```

### Project Structure

```text
hello_cargo/
├── .git/
├── .gitignore
├── Cargo.toml
└── src/
    └── main.rs
```

### Cargo.toml

```toml
[package]
name = "hello_cargo"
version = "0.1.0"
edition = "2024"

[dependencies]
```

### Configuration Fields

| Field | Purpose |
|-------|---------|
| `[package]` | Package metadata |
| `name` | Project name |
| `version` | Package version |
| `edition` | Rust edition |
| `[dependencies]` | External libraries |

Cargo uses TOML (Tom's Obvious, Minimal Language) for configuration.

### main.rs

```rust
fn main() {
    println!("Hello, world!");
}
```

---

## 8. Building and Running a Cargo Project

### Build the Project

```bash
cargo build
```

Generates a debug executable inside:

```text
target/debug/hello_cargo
```

### Run the Executable

```bash
./target/debug/hello_cargo
```

### Build and Run

```bash
cargo run
```

Cargo automatically recompiles the project when necessary.

### Check for Compilation Errors

```bash
cargo check
```

- Faster than a full build in many cases.
- Checks code without generating the final executable.
- Useful during development.

---

## 9. Debug vs Release Build

### Debug Build

```bash
cargo build
```

### Release Build

```bash
cargo build --release
```

| Feature | Debug | Release |
|---------|-------|---------|
| Compilation speed | Generally faster | Generally slower |
| Runtime performance | Generally slower | Generally faster |
| Optimization | Minimal by default | Enabled by default |
| Purpose | Development | Production |
| Output directory | `target/debug/` | `target/release/` |

### Running a Release Build

```bash
cargo run --release
```

Use release builds when benchmarking performance.

---

## 10. Cargo Project Files

```text
hello_cargo/
├── Cargo.toml
├── Cargo.lock
├── src/
│   └── main.rs
└── target/
    └── debug/
```

| File/Directory | Purpose |
|----------------|---------|
| `Cargo.toml` | Project configuration |
| `Cargo.lock` | Exact resolved dependency versions |
| `src/` | Source code |
| `main.rs` | Binary entry point |
| `target/` | Generated build artifacts |
| `.gitignore` | Git exclusion rules |

Cargo automatically manages `Cargo.lock`.

---

## 11. Working Offline

Download dependencies in advance:

```bash
cargo new get-dependencies
cd get-dependencies
cargo add rand@0.10.1 trpl@0.2.0
```

Use cached dependencies:

```bash
cargo build --offline
```

---

## 12. Rustc vs Cargo

| rustc | Cargo |
|-------|-------|
| Rust compiler | Build system and package manager |
| Compiles source files | Manages complete projects |
| Manual dependency handling | Automatic dependency management |
| Suitable for simple programs | Suitable for real-world applications |

---

## 13. Essential Command Cheat Sheet

| Command | Description |
|---------|-------------|
| `rustc --version` | Check compiler version |
| `cargo --version` | Check Cargo version |
| `rustup update` | Update Rust |
| `rustup doc` | Open documentation |
| `cargo new project` | Create a project |
| `cargo init` | Initialize an existing directory |
| `cargo build` | Compile the project |
| `cargo run` | Compile and execute |
| `cargo check` | Check compilation errors |
| `cargo build --release` | Optimized build |
| `cargo fmt` | Format source code |
| `cargo test` | Run tests |
| `cargo add` | Add a dependency |

---

## 14. Key Takeaways

- Rust provides performance, safety, and reliability.
- `rustup` manages Rust toolchains.
- `rustc` compiles Rust source code.
- Cargo manages projects, dependencies, and builds.
- Rust uses `.rs` source files.
- `main()` is the executable entry point.
- `println!()` is a macro, not a function.
- Debug builds prioritize development speed.
- Release builds prioritize runtime performance.
- Cargo is preferred for real-world Rust projects.

---

## References

- [The Rust Programming Language](https://doc.rust-lang.org/book/)
- [Chapter 01 – Getting Started](https://doc.rust-lang.org/book/ch01-00-getting-started.html)
- [Cargo Documentation](https://doc.rust-lang.org/cargo/)
