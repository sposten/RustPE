# The "Pro Enough" Guide to Rust

**By Sam Posten, ProEnough LLC** · [proenough.com](https://proenough.com) · Edition 1.0 (December 2026) · Free under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

Welcome! If you're a student or an early-career engineer, you've probably heard Rust described in one of two ways: as the language that finally makes systems programming safe, or as the language where you spend your first week arguing with a compiler that refuses to let your perfectly reasonable code run. Both are a little bit true. This guide is here to make the second part short and the first part yours.

Rust matters because it fixes a problem the industry has lived with for fifty years: fast languages like C and C++ let you corrupt memory by accident, and memory bugs are where a huge share of security holes come from. Rust gives you the same speed and the same low-level control, but it checks your use of memory **at compile time**, so whole families of crashes and exploits simply can't be written. That's why it now ships inside the Linux kernel, Windows, Android, browsers, and a lot of the cloud.

You don't need to master every corner of the language to use it well. You need to be **Pro Enough**: comfortable enough to read a compiler error without flinching, model ownership in your head, pick the right crate, write tests, and ship a real tool or service. Everything past that (custom allocators, procedural macros, `unsafe` wizardry) you can learn when a project actually calls for it.

The guide is laid out the way you'll actually learn it. **Part 1** covers why Rust exists and gets your toolchain running. **Parts 2 and 3** teach the language core and the big idea, ownership and borrowing, with the borrow checker explained kindly. **Part 4** is the everyday toolbelt: errors, collections, iterators, traits, modules and tests. **Part 5** is one running project: you'll build a real log-analyzer CLI, then turn it into a small web service with tests. **Part 6** covers concurrency, async, macros, `unsafe`, performance, the ecosystem, and a "Something broke, now what?" playbook. The appendices are a cheat sheet, a glossary of every term, and where to learn more.

*Last updated: December 2026. Rust ships a new stable release every six weeks and popular crates move faster than that, so double-check crate versions and any feature described as "new" against crates.io and the official release notes.*

---

## Part 1: The Foundations

### 1. Why Rust? (And the 90-Second History Lesson)

#### The Problem Rust Solves
Every program juggles memory. Python, Java, JavaScript, Go and C# hand that job to a **garbage collector (GC)**: a background helper that periodically finds unused memory and frees it. Safe and convenient, but it costs speed, memory and unpredictable pauses. Fine for most apps, painful for a kernel, a game engine or a database.

C and C++ make **you** manage memory by hand. That's fast, but humans are bad at it: leaks, double frees, use-after-free, buffer overruns and data races are exactly the bugs attackers love. Both Microsoft and Google's Chrome team have publicly reported that roughly 70% of their serious security bugs were memory-safety bugs. That's not a skill issue; it's a tooling issue.

Rust's pitch is a third option: **memory safety without a garbage collector.** Instead of cleaning up at runtime, the compiler proves at build time that every piece of memory has exactly one owner, that nobody uses it after it's gone, and that nobody mutates it while someone else is reading it. When the owner goes out of scope, the memory is freed right there, automatically, with zero runtime bookkeeping. You get C-like speed, and a whole class of bugs becomes a compile error instead of a 2 AM incident.

Think of it like a library with a very strict librarian. In C, you can walk out with any book, scribble in it, and leave it anywhere. In a garbage-collected language, a janitor sweeps up abandoned books every so often. In Rust, the librarian checks every loan at the desk: one person owns the book, you can lend it out to many readers *or* one editor at a time, and it goes back on the shelf the moment its owner is done. The checks happen before you leave the building, so there's no janitor and no mess.

#### Why You'll Actually Want to Use It
- **Speed:** Rust compiles to native machine code through LLVM, the same backend Clang uses. Well-written Rust runs in the same league as C and C++.
- **Reliability:** No null pointer surprises (Rust has no null; it has `Option`), no forgotten error checks (errors are values you must handle), and data races between threads are compile errors.
- **Tooling that's actually nice:** One official tool, `cargo`, builds, tests, documents and publishes, and the compiler's error messages often suggest the exact fix.
- **Range:** The same language runs in a microcontroller, a kernel driver, a command-line tool, a web backend, and the browser (via WebAssembly).

#### The 90-Second Origin Story

```mermaid
flowchart LR
    A["2006: Graydon Hoare's side project"] --> B["2009-2010: Mozilla sponsors it"]
    B --> C["2015: Rust 1.0"]
    C --> D["2021: Rust Foundation"]
    D --> E["2022: Rust lands in Linux 6.1"]
    E --> F["2025: Rust 2024 edition; kernel experiment ends"]
```

1. **2006, a broken elevator:** Graydon Hoare, a programmer at Mozilla, started Rust as a personal project. The story he's told is that the elevator in his apartment building kept crashing because of a software bug, and he was tired of systems software that fell over from memory errors. The name comes from rust fungi, which are famously hardy.
2. **2009–2010, Mozilla adopts it:** Mozilla sponsored the project and announced it publicly, hoping to build a safer, more parallel browser engine. That research engine, **Servo**, drove a lot of the language's design, and pieces of it later shipped in Firefox.
3. **May 2015, Rust 1.0:** The first stable release, with a promise that still holds: code that compiles on stable Rust keeps compiling on future stable releases.
4. **2021, the Rust Foundation:** After Mozilla's 2020 layoffs hit the Rust team, AWS, Google, Huawei, Microsoft and Mozilla founded the independent **Rust Foundation** to fund the project's infrastructure. The language itself is still designed in the open by community teams.
5. **2022 onward, Rust goes everywhere:** Rust support was merged into Linux 6.1. At the end of 2025 the kernel maintainers declared the "Rust experiment" over: Rust is a permanent part of the kernel. Rust 1.85 (February 2025) shipped the **Rust 2024 edition**, which is what `cargo new` gives you today.

#### Who Uses It Now (and Why It Stuck)
- **Operating systems:** Linux kernel drivers (including GPU driver work), Microsoft shipping Rust components inside Windows, and Google writing new Android system code in Rust. Google has reported that as the share of new memory-unsafe code in Android went down, so did memory-safety vulnerabilities.
- **Cloud infrastructure:** AWS built **Firecracker**, the micro-VM engine behind Lambda and Fargate, in Rust. Cloudflare built its **Pingora** proxy in Rust. Plenty of databases, message queues and observability agents are Rust under the hood.
- **Developer tools:** Many fast modern tools you may already use are Rust: `ripgrep`, `fd`, `bat`, the Python tools `uv` and `ruff`, and the Zed editor.
Developers like it, too: Rust has topped Stack Overflow's "most admired language" list for years running.

> [!NOTE]
> **Is Rust right for every project?** No. For a quick script, Python wins. For a CRUD web app with a big team, Go, TypeScript, Java or C# might ship faster. Rust shines when you need speed, low memory use, long-running reliability, or safety at a system boundary (parsers, network services, drivers, CLIs that get run millions of times).

> **Try It Yourself (2 mins):** Open the official Rust Playground at `play.rust-lang.org` in a browser. Replace the code with `fn main() { let v = vec![1, 2, 3]; println!("{}", v[10]); }` and press **Run**. Read the panic message: Rust stopped the out-of-bounds read with a clear error instead of silently reading garbage memory, which is exactly what C would have let you do.

---

### 2. Installing Rust with `rustup`

Every Rust developer installs Rust the same way: with **`rustup`**, the official toolchain manager. Don't install Rust from your Linux distro's package manager or Homebrew for development work; those copies are often old, and you can't easily add components or switch versions. `rustup` gives you the current stable compiler, keeps it updated, and lets you install extra targets (like WebAssembly) and tools (like `clippy`) with one command.

#### What You Get
`rustup` installs a **toolchain**: a matched set of tools.

| Tool | What it does |
| :--- | :--- |
| `rustc` | The compiler. You'll rarely call it directly. |
| `cargo` | The build tool and package manager. You'll use it constantly. |
| `rustfmt` | The official code formatter (`cargo fmt`). |
| `clippy` | The official linter with hundreds of helpful checks (`cargo clippy`). |

#### Install It
**macOS and Linux:**
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```
Accept the default install. It puts everything in `~/.cargo` and `~/.rustup` (no `sudo` needed) and adds `~/.cargo/bin` to your `PATH`. Open a new terminal, or run `. "$HOME/.cargo/env"`, so your shell picks it up.

Rust needs a **linker** from your platform's C toolchain:

- **macOS:** `xcode-select --install` (the Command Line Tools, not the full Xcode).
- **Ubuntu/Debian:** `sudo apt install build-essential`.
- **Fedora:** `sudo dnf install gcc`.

**Windows:** Download and run `rustup-init.exe` from `rustup.rs` (or `winget install Rustlang.Rustup`). It needs the **Microsoft C++ Build Tools**; the installer offers to set them up for you. If you work inside WSL2, follow the Linux instructions inside WSL instead.

> [!CAUTION]
> **`curl ... | sh` runs a script from the internet.** This one is the official Rust installer over HTTPS. Only pipe scripts to `sh` when you know exactly who published them.

#### Check It
```bash
rustc --version
cargo --version
rustup show
```
```text
$ rustc --version
rustc 1.100.0 (... 2026-11-xx)
```
Your exact version will differ; any recent stable release works with this guide.

#### Everyday `rustup` Commands
```bash
rustup update                          # Update every installed toolchain to the latest
rustup component add rust-analyzer     # Install an extra component
rustup target add wasm32-unknown-unknown   # Add a compile target (WebAssembly here)
rustup toolchain install nightly       # Install nightly alongside stable
cargo +nightly build                   # Use nightly for one command only
rustup doc --std                       # Open the standard library docs offline
```

**Stable, beta and nightly:** Stable is what you use. Beta is next release's stable, for testing. Nightly has unfinished experimental features behind `#![feature(...)]` flags. Some tutorials still assume nightly; in 2026 you almost never need it for real work.

You can also pin a project to a specific toolchain by putting a `rust-toolchain.toml` file in its root:
```toml
[toolchain]
channel = "stable"
components = ["clippy", "rustfmt"]
```
Anyone who clones the repo gets the same setup automatically the first time they run `cargo`.

> **Try It Yourself (5 mins):** Install Rust, then run `rustup show` and `rustup doc --std`. In the docs that open, search for `Vec` and skim the method list. Get used to these docs early; they're some of the best in any language, and every example in them is tested.

---

### 3. Cargo: The Hub for Everything

In C and C++ you pick a build system, a package manager, a test runner, a formatter and a doc generator, and then argue with your team about the choices. In Rust, **Cargo** is all of them. If you remember one tool from this section, make it `cargo`.

#### Your First Project
```bash
cargo new hello
cd hello
```
Cargo creates:
```text
hello/
├── Cargo.toml      # The manifest: name, version, edition, dependencies
├── .gitignore      # Ignores /target
└── src/
    └── main.rs     # Your program
```
It also runs `git init` for you. `src/main.rs` already contains a working program:
```rust
fn main() {
    println!("Hello, world!");
}
```
`println!` ends with `!` because it's a **macro**, not a function (Section 35 explains why). Run it:
```bash
cargo run
```
```text
   Compiling hello v0.1.0 (/home/sam/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.48s
     Running `target/debug/hello`
Hello, world!
```

#### `Cargo.toml`, the Manifest
```toml
[package]
name = "hello"
version = "0.1.0"
edition = "2024"

[dependencies]
```
Dependencies are **crates** from **crates.io**, the public registry. `cargo add` edits `Cargo.toml` for you:
```bash
cargo add rand
```
Cargo also writes **`Cargo.lock`**, recording the exact version of every crate it picked; commit it so everyone builds the same thing. Versions use **semantic versioning (SemVer)**: `serde = "1"` means "any 1.x," so `cargo update` picks up compatible fixes but never a breaking major version.

#### The Commands You'll Use Every Day

| Command | What it does | When to use it |
| :--- | :--- | :--- |
| `cargo check` | Type-checks without producing a binary | Constantly. It's much faster than `build`. |
| `cargo build` | Compiles a debug build into `target/debug/` | When you need the binary |
| `cargo run` | Builds then runs (`cargo run -- args` passes args) | Trying things out |
| `cargo test` | Builds and runs all tests, including doc examples | Before every commit |
| `cargo build --release` | Optimized build into `target/release/` | Benchmarks and shipping |
| `cargo doc --open` | Builds HTML docs for your code and every dependency | Learning a crate's API |
| `cargo add <crate>` | Adds a dependency (`--dev` for test-only) | Pulling in libraries |
| `cargo fmt` / `cargo clippy` | Format / lint (Section 5) | Before every commit |
| `cargo tree` / `cargo install` | Dependency tree / install a Rust CLI tool | "Why is this crate here?" / tools like `ripgrep` |

```mermaid
flowchart LR
    A["src/*.rs + Cargo.toml"] --> B["cargo check (fast type-check)"]
    A --> C["cargo build (debug)"]
    A --> D["cargo build --release"]
    A --> E["cargo test"]
    C --> F["target/debug/app"]
    D --> G["target/release/app"]
    H["crates.io"] -->|"cargo add / build"| A
```

> [!TIP]
> **Debug builds are slow on purpose.** `cargo build` skips optimizations so compiles are fast. If your program seems sluggish, try `cargo run --release` before you go hunting for a performance bug. The difference is often 10x or more for number-crunching code.

#### Binaries vs Libraries
`cargo new hello` makes a **binary crate** (it has `main.rs` and produces an executable). `cargo new --lib mathy` makes a **library crate** (it has `lib.rs` and is meant to be used by other code). One package can contain both, which is exactly what we'll build in Part 5.

> **Try It Yourself (5 mins):** In your `hello` project, run `cargo add rand`, then replace `main.rs` with:
> ```rust
> fn main() {
>     let roll: u8 = rand::random_range(1..=6);
>     println!("You rolled a {roll}");
> }
> ```
> Run `cargo run` a few times, then `cargo tree` to see what `rand` pulled in, and `cargo doc --open` to browse its docs. (If `cargo add` picked an older `rand` that lacks `random_range`, the compiler will tell you; `cargo add rand@0.9` fixes it.)

---

### 4. Editions: Rust 2015, 2018, 2021 and 2024

Languages evolve, and sometimes a change would break old code (a new keyword, say). Rust's answer is **editions**. Every crate declares an edition in its `Cargo.toml` (`edition = "2024"`), and the compiler applies that edition's rules to that crate only.

The clever bit: **crates of different editions link together seamlessly.** Your 2024-edition app can depend on a library written in 2015-edition Rust, and everything just works. Editions are like house rules for one board game table, not a new game: the pieces (types, traits, compiled code) are all compatible, only the surface syntax and a few defaults change. So the ecosystem never splits the way Python 2 and 3 did.

| Edition | Shipped with | Highlights you'll notice |
| :--- | :--- | :--- |
| 2015 | Rust 1.0 | The original |
| 2018 | Rust 1.31 | `async`/`await` keywords reserved, simpler module paths, `dyn Trait` syntax |
| 2021 | Rust 1.56 | Closures capture individual fields, `IntoIterator` for arrays |
| 2024 | Rust 1.85 | `unsafe extern` blocks, `unsafe` attributes like `#[unsafe(no_mangle)]`, `std::env::set_var` becomes `unsafe`, tighter temporary lifetimes in `if let` and tail expressions, `gen` reserved as a keyword, `Future` in the prelude |

#### What This Means for You
- New projects from `cargo new` use **2024** automatically. Use it.
- Old tutorials may show 2018 or 2021 code. It nearly always still works; when it doesn't, the compiler error usually mentions the edition.
- Upgrading an older project is mostly automated:
```bash
cargo fix --edition        # Rewrites code that would break under the next edition
# then change edition = "2021" to "2024" in Cargo.toml
cargo build && cargo test
```

> [!NOTE]
> **Editions are not versions.** Rust the compiler updates every six weeks (1.98, 1.99, 1.100 …). Editions come every three years or so. A brand-new compiler still compiles 2015-edition code.

---

### 5. Your Editor and the Two Tools That Keep You Honest

In Rust your editor matters: the compiler knows a lot (types, lifetimes, which trait a method comes from), and a good editor shows it as you type.

#### rust-analyzer: The Language Server
**rust-analyzer** is the official **language server**: a background program your editor talks to (via the **Language Server Protocol, LSP**) for autocomplete, go-to-definition, inline type hints, rename, and live errors. Every serious Rust setup uses it.

| Editor | How to get rust-analyzer |
| :--- | :--- |
| **VS Code** | Install the "rust-analyzer" extension (from the rust-lang publisher). Skip the old "Rust" extension. |
| **Zed** | Built in; it's also written in Rust. |
| **RustRover** | JetBrains' dedicated Rust IDE with its own engine; free for non-commercial use. |
| **Neovim / Helix / Emacs** | `rustup component add rust-analyzer`, then point your LSP config at it. |

Learn three features on day one: **inlay hints** (grey type annotations next to `let` bindings), **hover** (docs and signatures for anything), and **quick fixes** (the lightbulb, Ctrl+. or Cmd+., often offers the exact fix: add `mut`, import this, fill in missing match arms).

For breakpoints, VS Code needs the **CodeLLDB** extension; RustRover has a debugger built in.

#### rustfmt: Stop Arguing About Style
```bash
cargo fmt           # Reformat the whole project in place
cargo fmt --check   # Just report; fails if anything would change (use in CI)
```
There is one Rust style, and nobody debates it. Set your editor to format on save and forget about tabs vs spaces forever.

#### Clippy: A Senior Engineer in a Box
```bash
cargo clippy                    # Lint the project
cargo clippy -- -D warnings     # Treat every warning as an error (common in CI)
cargo clippy --fix              # Apply the suggestions it's confident about
```
Clippy has hundreds of lints (`correctness`, `style`, `complexity`, `perf` on by default; `pedantic` opt-in), and every warning links to an explanation page. Reading those pages is one of the fastest ways to learn idiomatic Rust.


> [!TIP]
> **The Pro Enough pre-commit ritual:** `cargo fmt && cargo clippy -- -D warnings && cargo test`. If all three pass, push. Put the same three lines in your CI pipeline (the Pro Enough Guide to DevSecOps covers pipelines).

> **Try It Yourself (5 mins):** Install your editor's rust-analyzer support. In the `hello` project, write `let x = 5; x = 6;` inside `main` and watch the error appear before you save. Use the quick fix to add `mut`. Then add `let v = vec![1, 2, 3]; if v.len() == 0 { }` and run `cargo clippy` to see what it suggests.

---

## Part 2: The Language Core

This part is the vocabulary: variables, types, functions, structs, enums and the two enums you'll use every single day, `Option` and `Result`. If you've written Python, JavaScript, Java or C, most of it will feel familiar with a few sharp twists. Type the examples into a scratch project (`cargo new scratch`) as you go; Rust is learned through the fingers.

### 6. Variables, Mutability & Shadowing

**Why it matters:** Rust flips the usual default. In most languages variables can change unless you say otherwise; in Rust they **can't** change unless you say so. That one decision removes a surprising number of bugs, and it's the first thing that trips up newcomers.

#### Immutable by Default
```rust
fn main() {
    let x = 5;
    println!("x is {x}");
    // x = 6;  // error[E0384]: cannot assign twice to immutable variable `x`
}
```
To allow changes, add `mut`:
```rust
fn main() {
    let mut count = 0;
    count += 1;
    println!("count is {count}");
}
```
Think of `let` as writing in pen and `let mut` as writing in pencil. Pen is the default because most values never need to change, and when you read `mut` in someone's code, it's a flag that says "watch this one, it moves."

#### Type Inference (and When to Annotate)
Rust is **statically typed** (every value's type is known at compile time), but you rarely have to write types because the compiler **infers** them:
```rust
let name = "Ada";          // &str (a string slice, Section 15)
let year = 1843;           // i32, the default integer type
let pi = 3.14159;          // f64, the default float type
let ready: bool = true;    // explicit annotation, allowed but not needed here
let parsed: u16 = "8080".parse().unwrap();  // annotation needed: parse into WHAT?
```
The last line is the classic case where you must annotate: `parse` can produce many types, and the compiler needs you to pick one.

#### Constants
```rust
const MAX_RETRIES: u32 = 3;
const TIMEOUT_SECS: u64 = 30;
```
`const` values are always immutable, need a type annotation, and are computed at compile time. Use them for magic numbers.

#### Shadowing: Reusing a Name
You can declare a new variable with the same name as an old one. The new one **shadows** the old:
```rust
fn main() {
    let input = "  42  ";           // &str
    let input = input.trim();       // still &str, but trimmed
    let input: i32 = input.parse().unwrap();  // now an i32!
    println!("{}", input + 1);      // 43
}
```
This isn't mutation: each `let` creates a brand-new variable, and the type can change. It's idiomatic when you're transforming a value step by step and the old versions are no longer useful. It saves you from names like `input_str`, `input_trimmed`, `input_num`.

**Naming:** `snake_case` for variables, functions and modules; `UpperCamelCase` for types, traits and enum variants; `SCREAMING_SNAKE_CASE` for constants. The compiler warns if you break these. Prefix a variable with `_` to say "I know this is unused."

> **Try It Yourself (3 mins):** In a scratch project, declare `let score = 10;` and try `score += 5;`. Read the error, including the `help:` line. Fix it two ways: once with `mut`, once with shadowing (`let score = score + 5;`). Which one reads better to you here?

---

### 7. Types: Scalars and Compounds

**Why it matters:** Rust makes you be precise about numbers. That feels fussy until the day it stops an integer overflow or a lossy conversion from sneaking into production.

#### Scalar Types
| Kind | Types | Notes |
| :--- | :--- | :--- |
| Signed integers | `i8`, `i16`, `i32`, `i64`, `i128`, `isize` | `i32` is the default |
| Unsigned integers | `u8`, `u16`, `u32`, `u64`, `u128`, `usize` | `usize` is for indexes and lengths |
| Floats | `f32`, `f64` | `f64` is the default |
| Boolean | `bool` | `true` / `false` |
| Character | `char` | One Unicode scalar value (4 bytes): `'a'`, `'é'`, `'中'` |

`isize` and `usize` match your CPU's pointer size (64 bits on most machines). Anything that's a length or an index into a collection is a `usize`, which is why `vec.len()` returns one.

Literals can carry readability underscores and type suffixes: `1_000_000`, `255u8`, `0xff`, `0b1010`, `2.5e3`.

#### No Silent Conversions
Rust never converts between numeric types behind your back:
```rust
let small: u8 = 200;
let big: u32 = 70_000;
// let total = small + big;           // error: mismatched types
let total = small as u32 + big;       // explicit conversion with `as`
let safe: u32 = u32::from(small);     // lossless conversion, can't fail
let maybe: Result<u8, _> = u8::try_from(big);   // might not fit: returns a Result
println!("{total} {safe} {maybe:?}");
```
Prefer `from` and `try_from` over `as`: `as` silently truncates (`300_u32 as u8` is `44`), while `try_from` tells you when a value doesn't fit.

#### Integer Overflow
In debug builds, overflowing an integer **panics** (crashes with a clear message). In release builds it wraps around silently for speed. When overflow is a real possibility, say what you want:
```rust
let a: u8 = 250;
println!("{:?}", a.checked_add(10));    // None: would overflow
println!("{}", a.wrapping_add(10));      // 4: wraps around on purpose
println!("{}", a.saturating_add(10));    // 255: clamps at the max
```

#### Compound Types: Tuples and Arrays
A **tuple** groups a fixed number of values of possibly different types:
```rust
let point: (i32, i32, &str) = (3, -7, "origin-ish");
let (x, y, label) = point;          // destructuring
println!("{} {} {}", x, y, point.2); // or access by index
```
The empty tuple `()` is called **unit**. It's what functions return when they return "nothing."

An **array** is a fixed number of values of the same type, stored inline:
```rust
let days = ["Mon", "Tue", "Wed", "Thu", "Fri"];
let zeros = [0u8; 1024];            // 1024 zero bytes
println!("{} has {} days", days[0], days.len());
```
Array indexing is bounds-checked. `days[10]` panics instead of reading random memory. When you need a growable list (which is most of the time), use `Vec` (Section 18).

> **Try It Yourself (3 mins):** Print `i32::MAX`, `u64::MAX` and `f64::EPSILON`. Then write `let mut x: u8 = 255; x += 1;` and run it with `cargo run` (debug) to see the runtime overflow panic (if you write `let x: u8 = 255; let y = x + 1;`, the compiler catches the constant overflow even earlier as a compile error!). Try `cargo run --release` to see it wrap to `0`, then switch to `x.checked_add(1)` and print the result.

---

### 8. Functions, Expressions & Control Flow

**Why it matters:** Rust is an **expression-oriented** language: almost everything, including `if` and `match` and whole blocks, produces a value. Once that clicks, Rust code starts to look compact and clean instead of strange.

#### Functions
```rust
fn area(width: f64, height: f64) -> f64 {
    width * height
}

fn greet(name: &str) {
    println!("Hello, {name}!");
}

fn main() {
    greet("Sam");
    println!("{}", area(3.0, 4.5));
}
```

- Parameter types are **always** required. Inference stops at function boundaries on purpose, so signatures double as documentation.
- The return type goes after `->`. No arrow means the function returns `()`.
- Function order in a file doesn't matter.

#### Statements vs Expressions
Notice `area` has no `return` and no semicolon on its last line. The **last expression** in a block is the block's value. Adding a semicolon turns an expression into a **statement**, which produces `()`:
```rust
fn double(n: i32) -> i32 {
    n * 2      // expression: this is the return value
    // n * 2;  // with a semicolon: error[E0308], expected `i32`, found `()`
}
```
That's probably the most common beginner error in Rust, and the compiler even suggests "remove this semicolon." You can still use `return` for early exits:
```rust
fn safe_divide(a: i32, b: i32) -> Option<i32> {
    if b == 0 {
        return None;
    }
    Some(a / b)
}
```

#### `if` Is an Expression
```rust
let temp = 31;
let label = if temp > 30 { "hot" } else { "fine" };
```
No ternary operator needed: `if` already returns a value. Both branches must have the same type. Also note: conditions must be real `bool`s. `if 1 { }` is an error, not "truthy."

Blocks are expressions too:
```rust
let total = {
    let base = 100;
    let tax = 8;
    base + tax      // the block evaluates to 108
};
```

#### Loops
```rust
// for: the workhorse. Iterates over anything iterable.
for i in 0..5 { print!("{i} "); }          // 0 1 2 3 4  (.. excludes the end)
for i in (1..=3).rev() { print!("{i} "); } // 3 2 1      (..= includes it)

let names = vec!["ann", "bo", "cy"];
for (index, name) in names.iter().enumerate() {
    println!("{index}: {name}");
}

// while: loop while a condition holds
let mut n = 3;
while n > 0 { n -= 1; }

// loop: forever, until you break. It can return a value!
let mut attempts = 0;
let result = loop {
    attempts += 1;
    if attempts == 3 {
        break attempts * 10;   // the loop evaluates to 30
    }
};
println!("{result}");
```
You'll notice there's no C-style `for (i = 0; i < n; i++)`. Ranges and iterators replace it, and they're bounds-safe by construction. `match`, the most powerful control-flow tool in Rust, gets its own section next door (Section 10).

> **Try It Yourself (5 mins):** Write `fn fizzbuzz(n: u32) -> String` that returns `"Fizz"`, `"Buzz"`, `"FizzBuzz"` or the number as a string (`n.to_string()`), using `if`/`else if` as an expression with no `return` keyword. Call it in a `for` loop over `1..=15`.

---

### 9. Structs & `impl` Blocks

**Why it matters:** Structs are how you model your program's data: a user, a config, a log line. Rust has no classes and no inheritance; you get structs for data, `impl` blocks for behavior, and traits (Section 20) for shared interfaces. It's simpler than it sounds, and it keeps data and behavior easy to reason about.

#### Defining and Creating Structs
```rust
struct User {
    name: String,
    email: String,
    active: bool,
    logins: u32,
}

fn main() {
    let mut user = User {
        name: String::from("alex"),
        email: String::from("alex@example.com"),
        active: true,
        logins: 0,
    };
    user.logins += 1;   // the whole binding must be `mut` to change a field
    println!("{} has logged in {} times", user.name, user.logins);
}
```
Two shorthands you'll see everywhere:
```rust
fn new_user(name: String, email: String) -> User {
    User { name, email, active: true, logins: 0 }   // field init shorthand
}

let other = User { email: String::from("bo@example.com"), ..user };  // struct update syntax
```
(Careful: `..user` moves `user`'s `String` fields into `other`, so `user.name` is no longer usable afterward. Part 3 explains moves.)

There are also **tuple structs** with unnamed fields, great for giving a distinct type to a plain value, and **unit structs** with no fields:
```rust
struct Meters(f64);
struct UserId(u64);       // can't accidentally pass a UserId where a count is expected
struct Marker;
```
This "newtype" pattern is cheap (zero runtime cost) and catches real bugs.

#### Methods with `impl`
```rust
#[derive(Debug, Clone, PartialEq)]
struct Rect {
    width: f64,
    height: f64,
}

impl Rect {
    // An associated function (no self): called as Rect::new(...). Like a constructor.
    fn new(width: f64, height: f64) -> Self {
        Self { width, height }
    }

    fn square(size: f64) -> Self {
        Self::new(size, size)
    }

    // A method that reads self
    fn area(&self) -> f64 {
        self.width * self.height
    }

    // A method that changes self
    fn scale(&mut self, factor: f64) {
        self.width *= factor;
        self.height *= factor;
    }

    // A method that consumes self (takes ownership)
    fn into_tuple(self) -> (f64, f64) {
        (self.width, self.height)
    }
}

fn main() {
    let mut r = Rect::new(3.0, 4.0);
    r.scale(2.0);
    println!("{:?} has area {}", r, r.area());
    println!("{:#?}", Rect::square(1.5));   // pretty-printed Debug
    let (w, h) = r.into_tuple();             // r is gone after this
    println!("{w} x {h}");
}
```
The three flavors of `self` are the whole story of Part 3 in miniature: `&self` borrows to read, `&mut self` borrows to change, `self` takes ownership. `Self` (capital S) is shorthand for "the type this `impl` is for."

#### `#[derive]`: Free Implementations
`#[derive(Debug, Clone, PartialEq)]` asks the compiler to write common behavior for you:

- `Debug` enables `{:?}` printing (you'll put this on nearly every type).
- `Clone` adds `.clone()` for explicit deep copies.
- `PartialEq` enables `==`.
- Others you'll meet: `Copy`, `Eq`, `Hash`, `PartialOrd`, `Ord`, `Default`, and serde's `Serialize`/`Deserialize` (Section 26).

> **Try It Yourself (5 mins):** Make a `struct Temperature { celsius: f64 }` with `#[derive(Debug)]`, an associated function `from_fahrenheit(f: f64) -> Self`, and a method `fn fahrenheit(&self) -> f64`. Print one with `{:?}`. Then remove `#[derive(Debug)]` and read the error you get.

---

### 10. Enums & Pattern Matching

**Why it matters:** If ownership is Rust's most famous feature, enums plus `match` are its most loved. Rust enums can carry data, and `match` forces you to handle every case. Together they let you make invalid states impossible to represent, which deletes whole categories of `if` checks and bugs.

#### Enums That Carry Data
In C or Java, an enum is a list of named constants. In Rust, each variant can hold its own data:
```rust
#[derive(Debug)]
enum Shape {
    Circle { radius: f64 },
    Rect { w: f64, h: f64 },
    Triangle(f64, f64, f64),
    Point,
}
```
A `Shape` is exactly one of these at a time. (Computer scientists call this a **sum type** or **tagged union**.) Compare that with a struct that has `kind: String` plus every possible field, half of them unused at any given moment. The enum makes nonsense like "a circle with a width" impossible to construct.

#### `match`: Exhaustive by Law
```rust
impl Shape {
    fn area(&self) -> f64 {
        match self {
            Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
            Shape::Rect { w, h } => w * h,
            Shape::Triangle(a, b, c) => {
                let s = (a + b + c) / 2.0;                 // Heron's formula
                (s * (s - a) * (s - b) * (s - c)).sqrt()
            }
            Shape::Point => 0.0,
        }
    }
}
```
If you add a new variant (say `Hexagon`) and forget to handle it, **every** `match` on `Shape` stops compiling until you do. That's the compiler acting as a to-do list during refactors, and it's wonderful.

#### Patterns Are Everywhere
`match` patterns can do a lot more than name a variant:
```rust
fn describe(n: i32) -> &'static str {
    match n {
        0 => "zero",
        1 | 2 | 3 => "small",            // several options
        4..=9 => "medium",               // inclusive range
        x if x < 0 => "negative",        // a guard condition
        _ => "big",                      // catch-all wildcard
    }
}
```
Patterns also destructure tuples and structs:
```rust
let pair = (0, -2);
match pair {
    (0, y) => println!("on the y axis at {y}"),
    (x, 0) => println!("on the x axis at {x}"),
    _ => println!("somewhere else"),
}
```

#### `if let`, `let else` and `matches!`
When you only care about one case, `match` is wordy. Use these instead:
```rust
let shape = Shape::Circle { radius: 2.0 };

// if let: run code only if the pattern matches
if let Shape::Circle { radius } = shape {
    println!("circle with radius {radius}");
}

// let else: bind or bail out early (the else block must exit: return, break, panic...)
fn radius_of(shape: &Shape) -> Option<f64> {
    let Shape::Circle { radius } = shape else {
        return None;
    };
    Some(*radius)
}

// matches!: a quick bool
let is_round = matches!(shape, Shape::Circle { .. });
```
`let else` is a favorite for keeping the "happy path" un-indented.

> **Try It Yourself (5 mins):** Model a traffic light as `enum Light { Red, Yellow, Green }` with a method `fn next(self) -> Light` that uses `match`. Then add a `FlashingRed` variant and watch the compiler point at the `match` you now need to update.

---

### 11. `Option`, `Result` and the `?` Operator

**Why it matters:** Rust has **no null** and **no exceptions**. Instead, "might be missing" and "might fail" are ordinary enums in the standard library. Because they're types, the compiler makes sure you handle them. This is the single biggest reason Rust programs tend to "just work" once they compile.

#### `Option<T>`: Something or Nothing
```rust
enum Option<T> {
    Some(T),
    None,
}
```
(It's already defined for you, and `Some`/`None` are in scope everywhere.) A function that might not find something returns an `Option`:
```rust
fn find_user(id: u32) -> Option<String> {
    if id == 1 { Some(String::from("alex")) } else { None }
}

fn main() {
    match find_user(2) {
        Some(name) => println!("found {name}"),
        None => println!("no such user"),
    }
    // You CAN'T accidentally use it as a String:
    // let len = find_user(1).len();   // error: no method `len` on `Option<String>`
}
```
Tony Hoare, who invented null references, famously called them his "billion-dollar mistake." `Option` is the fix: the possibility of absence is written into the type, so you can't forget it.

#### `Result<T, E>`: Success or Error
```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```
Anything that can fail returns a `Result`:
```rust
use std::fs;

fn main() {
    match fs::read_to_string("config.toml") {
        Ok(text) => println!("read {} bytes", text.len()),
        Err(e) => eprintln!("could not read config: {e}"),
    }
}
```
If you ignore a `Result` entirely, the compiler warns you (`unused Result that must be used`).

#### The Handy Methods
You'll rarely `match` on these by hand. The methods cover most needs:

| Method | On | What it does |
| :--- | :--- | :--- |
| `unwrap()` | both | Value, or **panic**. Fine in tests and quick experiments. |
| `expect("msg")` | both | Like `unwrap`, with your message in the panic. Better. |
| `unwrap_or(default)` | both | Value, or a fallback |
| `unwrap_or_default()` | both | Value, or the type's default (`0`, `""`, empty `Vec`) |
| `map(f)` | both | Transform the inside value if present/ok |
| `and_then(f)` | both | Chain another fallible step |
| `ok_or(err)` | `Option` | Turn `None` into an `Err` |
| `map_err(f)` | `Result` | Transform the error |

```rust
let port: u16 = std::env::var("PORT")
    .ok()                              // Result -> Option
    .and_then(|s| s.parse().ok())      // parse, ignore errors
    .unwrap_or(8080);                  // default
```

#### The `?` Operator: Propagate Errors in One Character
Inside a function that returns a `Result`, `?` means "if this is `Err`, return it from my function right now; otherwise give me the `Ok` value":
```rust
use std::fs;
use std::num::ParseIntError;

fn read_number(text: &str) -> Result<i64, ParseIntError> {
    let n: i64 = text.trim().parse()?;   // bail out on error
    Ok(n * 2)
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let text = fs::read_to_string("number.txt")?;   // io::Error bubbles up
    let doubled = read_number(&text)?;              // ParseIntError bubbles up
    println!("{doubled}");
    Ok(())
}
```
Three things to notice:

1. `main` can return a `Result`. If it returns `Err`, the program prints the error and exits with a non-zero code.
2. `?` also converts the error type using the `From` trait, which is why both an `io::Error` and a `ParseIntError` can flow into `Box<dyn std::error::Error>`, a "any error" box (Section 22 explains `dyn`).
3. `?` works on `Option` too, in functions that return `Option`.

> [!IMPORTANT]
> **`unwrap()` is a promise, not a plan.** Every `unwrap()` says "I'm certain this can't fail, and if I'm wrong, crash." That's fine in tests, prototypes, and cases you've truly proven (like parsing a hard-coded constant). In real code paths, use `?`, a fallback, or `expect("why this can't fail")`. Section 17 shows the professional way to design error types.

> **Try It Yourself (5 mins):** Write `fn parse_pair(s: &str) -> Option<(i32, i32)>` that splits `"3,4"` on a comma (`s.split_once(',')?`) and parses both halves with `.parse().ok()?`. Test it with `"3,4"`, `"3"`, and `"x,4"`. Notice how `?` keeps it to three lines.

---

## Part 3: The Big Idea: Ownership and Borrowing

Here's the part everyone warns you about. Take it slowly, type the examples, and read the compiler errors in full. Ownership isn't hard so much as *unfamiliar*: you've been managing memory all along in other languages, they just never asked you to say who's responsible. Once you can predict what the borrow checker will say, Rust stops feeling like a fight and starts feeling like pair programming with someone very picky and very helpful.

### 12. Ownership: One Owner at a Time

**Why it matters:** Ownership is how Rust frees memory without a garbage collector. Every value has exactly one owner, and when the owner goes away, so does the value. Three rules, enforced at compile time, and you never write `free()` again.

#### The Three Rules
1. Each value has **one owner** (a variable, a struct field, a collection slot).
2. There can be **only one owner at a time**.
3. When the owner goes **out of scope**, the value is **dropped** (its memory is freed, files closed, locks released).

```rust
fn main() {
    {
        let s = String::from("hello");   // s owns a heap-allocated string
        println!("{s}");
    }                                    // s goes out of scope: the String is freed here
    // println!("{s}");                  // error: cannot find value `s` in this scope
}
```

#### The Stack and the Heap (Just Enough)
Your program keeps data in two places:

- **The stack:** fast, fixed-size slots that are pushed and popped as functions are called and return. Integers, floats, `bool`, `char`, and fixed-size arrays and tuples of them live here.
- **The heap:** a big pool for data whose size isn't known at compile time or that needs to outlive a function call. A `String` or `Vec` keeps a small header on the stack (a pointer, a length and a capacity) that points at its contents on the heap.

```mermaid
flowchart LR
    subgraph Stack
        S1["s1: ptr, len 5, cap 5 (moved, unusable)"]
        S2["s2: ptr, len 5, cap 5 (owner)"]
    end
    subgraph Heap
        H["h e l l o"]
    end
    S2 --> H
    S1 -.->|"after move: no longer valid"| H
```

#### Moves
Here's the twist that surprises everyone coming from other languages:
```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;                 // ownership MOVES from s1 to s2
    // println!("{s1}");         // error[E0382]: borrow of moved value: `s1`
    println!("{s2}");
}
```
Assigning `s1` to `s2` copies only the small stack header (pointer, length, capacity) and marks `s1` as invalid. If both stayed valid, both would try to free the same heap memory when they went out of scope: a classic **double free**. Instead, exactly one owner remains. It's like handing someone your house keys: you don't both get to sell the house.

Passing a value to a function moves it too:
```rust
fn shout(text: String) {
    println!("{}!", text.to_uppercase());
}   // text is dropped here

fn main() {
    let msg = String::from("hi");
    shout(msg);           // msg moves into the function
    // shout(msg);        // error[E0382]: use of moved value: `msg`
}
```
And returning a value moves it out to the caller, which is how you hand ownership back.

#### `Copy`: Small Values Just Get Copied
```rust
let a = 5;
let b = a;          // a is copied, not moved
println!("{a} {b}");  // both fine
```
Simple stack-only types implement the **`Copy`** trait: all the integer and float types, `bool`, `char`, shared references (`&T`), and tuples and arrays made only of `Copy` types. Copying them is as cheap as moving, so Rust just does it. Types that own heap memory (like `String` and `Vec`) can never be `Copy`. You can derive `Copy` for your own small structs: `#[derive(Clone, Copy)] struct Point { x: i32, y: i32 }`.

#### `Clone`: An Explicit Deep Copy
When you actually want two independent copies of heap data, say so:
```rust
let s1 = String::from("hello");
let s2 = s1.clone();         // allocates a second heap buffer
println!("{s1} {s2}");       // both valid
```
`.clone()` is visible on purpose: it might be expensive, so Rust makes you write it. Cloning is a perfectly good way to get unstuck while you learn. Later, Section 37 shows when to avoid it.

#### `Drop`: Cleanup That Always Happens
When a value is dropped, Rust runs its cleanup code, defined by the `Drop` trait. This is how files close, network sockets shut, and mutex locks release, automatically, even if a function returns early. (C++ programmers call this pattern **RAII**, Resource Acquisition Is Initialization.)
```rust
struct Noisy(&'static str);

impl Drop for Noisy {
    fn drop(&mut self) {
        println!("dropping {}", self.0);
    }
}

fn main() {
    let _a = Noisy("a");
    let _b = Noisy("b");
    println!("end of main");
}   // prints "dropping b" then "dropping a": reverse order of creation
```

> **Try It Yourself (4 mins):** Run the `Noisy` example. Then add `let c = Noisy("c"); drop(c);` in the middle of `main` and see that `c` is dropped immediately. Finally, try `let d = Noisy("d"); let e = d; println!("{}", d.0);` and read the move error.

---

### 13. Borrowing & References

**Why it matters:** Moving values in and out of every function would be exhausting. **Borrowing** lets code use a value without taking ownership of it. It's the everyday way Rust functions share data, and it's where the borrow checker's rules live.

#### Shared References: `&T`
```rust
fn count_words(text: &String) -> usize {
    text.split_whitespace().count()
}

fn main() {
    let essay = String::from("the quick brown fox");
    let n = count_words(&essay);     // lend it out
    println!("{essay} has {n} words"); // still ours
}
```
`&essay` creates a **reference**: a pointer that's guaranteed to point at a valid `String`. Lending it out doesn't transfer ownership, so `essay` is still usable afterward. (Section 15 will improve this signature to take `&str`.)

#### Mutable References: `&mut T`
```rust
fn add_exclamation(text: &mut String) {
    text.push('!');
}

fn main() {
    let mut greeting = String::from("hello");
    add_exclamation(&mut greeting);
    println!("{greeting}");   // hello!
}
```
Both the variable (`let mut`) and the reference (`&mut`) must say `mut`. Reading `&mut` in a call is a nice signal: "this function might change my value."

#### The One Rule to Remember
At any given moment, for any value, you can have **either**:

- **any number of shared references (`&T`)**, or
- **exactly one mutable reference (`&mut T`)**,

but **never both at once.** And every reference must always point at something that's still alive.

The classic analogy is a shared document. Any number of people can *read* it at once. If someone wants to *edit* it, everyone else has to stop reading first, or they'd see it change under them. Rust enforces this at compile time, and it's exactly the rule that prevents **data races** between threads (Section 33) and **iterator invalidation** bugs in single-threaded code.

```mermaid
flowchart TD
    A["I need to use a value I don't own"] --> B{"Do I need to change it?"}
    B -->|"No"| C["Borrow it: &T (share with many)"]
    B -->|"Yes"| D["Borrow it: &mut T (exclusive)"]
    A --> E{"Do I need to keep it after the owner is done?"}
    E -->|"Yes"| F["Take ownership (move) or .clone()"]
    E -->|"No"| B
```

#### Borrows End When They're Last Used
Modern Rust uses **non-lexical lifetimes (NLL)**: a borrow lasts until its last use, not until the end of the block. So this is fine:
```rust
let mut scores = vec![10, 20, 30];
let first = &scores[0];           // shared borrow starts
println!("first is {first}");     // ...and ends here, its last use
scores.push(40);                  // mutable borrow is OK now
```
Move the `println!` after `push` and it fails, because then the shared borrow is still alive while you mutate. That's not pedantry: `push` might reallocate the vector's heap buffer, leaving `first` pointing at freed memory. In C++ that's a real, common bug. In Rust it doesn't compile.

This is also why methods take `&self` or `&mut self` (Section 9). Rust adds the `&` or `&mut` for you when you call `r.area()`; that's **auto-referencing**.

> **Try It Yourself (4 mins):** Create `let mut v = vec![1, 2, 3];`, take `let r = &v;`, then call `v.push(4);` and *then* `println!("{:?}", r);`. Read the error (E0502) carefully: it labels where the immutable borrow starts, where the mutable borrow happens, and where the immutable borrow is used later. Fix it by moving the `println!` up.

---

### 14. The Borrow Checker, Explained Kindly

**Why it matters:** Every Rust developer goes through a phase of "fighting the borrow checker." The way out isn't memorizing tricks; it's recognizing a handful of error shapes and knowing the idiomatic fix for each. Here they are.

First, a mindset shift: **the borrow checker is not saying your code is wrong; it's saying it can't prove your code is right.** Sometimes your code really has a bug (it would read freed memory). Sometimes it's fine but the compiler can't see why, and you restructure it so the safety is obvious. Either way, the fix is usually small.

#### How to Read a Rust Error
```text
error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
 --> src/main.rs:4:5
  |
3 |     let r = &v;
  |             -- immutable borrow occurs here
4 |     v.push(4);
  |     ^^^^^^^^^ mutable borrow occurs here
5 |     println!("{:?}", r);
  |                      - immutable borrow later used here
```

- The **code** (`E0502`) can be looked up with `rustc --explain E0502` for a full explanation with examples.
- The **labels** tell a story in order: where a borrow starts, where the conflict is, where the first borrow is still needed.
- Look for **`help:`** lines at the bottom. They're often the exact fix.

#### The Classic Six

**1. E0382: use of moved value.** You gave a value away and then tried to use it.
```rust
let names = vec![String::from("a")];
let moved = names;
println!("{:?}", names);   // error
```
**Fixes, in order of preference:** borrow instead of moving (`let view = &names;`), or restructure so you use it before moving it, or `.clone()` if you truly need two copies. In loops, `for n in names` *consumes* the vector; `for n in &names` borrows it.

**2. E0502: mutable borrow while a shared borrow is alive.** (The one above.) **Fix:** finish using the shared reference before mutating, or copy out what you need first:
```rust
let first = v[0];          // copy the i32 out instead of borrowing it
v.push(4);
println!("{first}");
```

**3. E0499: two mutable borrows at once.**
```rust
let mut s = String::new();
let a = &mut s;
let b = &mut s;   // error
a.push('x');
```
**Fix:** let the first borrow end before the second starts. For two different elements of a slice, use `split_at_mut` or swap with `v.swap(i, j)`. For two different *fields* of a struct, borrow the fields directly (`&mut self.a` and `&mut self.b` is fine; two calls to `&mut self` methods is not).

**4. E0505 / E0507: moving out of something that's borrowed.** Typical form: trying to take a `String` out of a `&Vec<String>` or a `&self`.
```rust
fn first_name(names: &Vec<String>) -> String {
    names[0]        // error[E0507]: cannot move out of index of `Vec<String>`
}
```
**Fixes:** return a reference (`-> &String`, better `-> &str`), or clone (`names[0].clone()`), or if you own the container mutably and want to take the value, use `std::mem::take(&mut v[0])` (leaves an empty `String` behind) or `Option::take()`.

**5. E0597: borrowed value does not live long enough.** A reference outlives the thing it points to.
```rust
let r;
{
    let x = 5;
    r = &x;       // error: `x` does not live long enough
}
println!("{r}");
```
**Fix:** make the owner live longer (declare it in the outer scope) or store an owned value instead of a reference. The same error appears when you return a reference to a local variable from a function; the fix there is to **return the owned value** (`String`, not `&str`).

**6. E0106: missing lifetime specifier.** You returned a reference from a function and the compiler can't tell which input it's borrowed from. Section 16 explains; often the right fix is to return an owned value instead.

#### The "Mutate While Iterating" Pattern
```rust
let mut items = vec![1, 2, 3];
for x in &items {
    if *x == 2 {
        items.push(4);    // error[E0502]: you can't change a Vec while iterating it
    }
}
```
**Fixes:** collect changes first and apply them after (`let extra: Vec<i32> = items.iter().filter(...).map(...).collect(); items.extend(extra);`), use `retain` to remove items in place, or iterate by index (`for i in 0..items.len()`) when you really must.

#### Your Escape Hatches (Use Wisely)
| Situation | Idiomatic tool |
| :--- | :--- |
| Need two copies, data is small or it's a prototype | `.clone()` |
| Value must be shared by several owners | `Rc<T>` (one thread) / `Arc<T>` (many threads), Section 32 |
| Need to mutate through a shared reference | `RefCell<T>` / `Mutex<T>`, Sections 32–33 |
| Need to take a value out of a `&mut` | `std::mem::take`, `std::mem::replace`, `Option::take` |
| Struct holding references is getting painful | Store owned data (`String`, `Vec`) or indexes instead |

> [!TIP]
> **When in doubt, own your data.** Beginners often reach for references inside structs (`struct Config<'a> { name: &'a str }`) to "avoid copies." It's legal but it spreads lifetimes everywhere. Use `String` in structs until a profiler tells you otherwise. Borrow in function *parameters*, own in *structs*: that rule of thumb removes most borrow checker fights.

> **Try It Yourself (5 mins):** Write each of the six classic errors on purpose in a scratch file, one at a time. For each, run `cargo check`, read the labels, run `rustc --explain` on the code, and apply the fix. Ten minutes of deliberately breaking things now saves hours of confusion later.

---

### 15. Slices, `String` vs `&str`

**Why it matters:** "Why are there two string types?" is the most-asked beginner question in Rust. The answer is ownership, and once you see it, you'll know which one to use every time.

#### Slices: A View Into Something
A **slice** is a reference to a contiguous run of elements owned by something else. It's a "fat pointer": a pointer plus a length.
```rust
let numbers = [10, 20, 30, 40, 50];
let middle: &[i32] = &numbers[1..4];   // [20, 30, 40]
let all: &[i32] = &numbers;            // the whole array as a slice
println!("{:?} has {} items", middle, middle.len());
```
A slice doesn't own anything; it's a window. Functions that only need to *read* a list should take `&[T]`, because then callers can pass an array, a `Vec`, or part of either:
```rust
fn total(values: &[i32]) -> i32 {
    values.iter().sum()
}

fn main() {
    let v = vec![1, 2, 3];
    let a = [4, 5];
    println!("{} {} {}", total(&v), total(&a), total(&v[1..]));
}
```

#### `String` vs `&str`
| | `String` | `&str` |
| :--- | :--- | :--- |
| What | An **owned**, growable, heap-allocated UTF-8 string | A **borrowed** slice of UTF-8 text |
| Analogy | Your own notebook | A bookmark pointing at someone else's page |
| Can grow / change | Yes (`push_str`, `push`, `+`) | No |
| Comes from | `String::from`, `.to_string()`, `format!`, reading files | String literals, slicing a `String`, `&my_string` |
| Use in | Struct fields, return values you build | Function parameters that just read |

String literals like `"hello"` are `&'static str`: slices of text baked into your program's binary, valid for the whole run (`'static` is a lifetime; see the next section).

The golden rule: **take `&str` in parameters, return or store `String`.** A `&String` automatically converts to `&str` when passed to a function (this is **deref coercion**), so `&str` parameters accept both:
```rust
fn shout(text: &str) -> String {
    text.to_uppercase()
}

fn main() {
    let owned = String::from("hello");
    println!("{}", shout(&owned));    // &String -> &str automatically
    println!("{}", shout("literal")); // &'static str
}
```

#### Converting Between Them
```rust
let s: String = "hi".to_string();     // &str -> String (also String::from, .to_owned(), .into())
let r: &str = &s;                     // String -> &str (or s.as_str())
let joined = format!("{s} there");    // build Strings with format!
let mut log = String::new();
log.push_str("line one\n");           // append
```

#### UTF-8 Gotcha: No Indexing by Position
```rust
let word = "naïve";
// let c = word[2];             // error: strings can't be indexed by integer
let third = word.chars().nth(2);  // Some('ï')
let bytes = word.len();           // 6, not 5: 'ï' takes 2 bytes in UTF-8
```
Rust strings are always valid UTF-8, where one character can be 1 to 4 bytes. Indexing by byte could land in the middle of a character, so Rust makes you choose: `.chars()` for Unicode scalar values, `.bytes()` for raw bytes. Slicing with byte ranges (`&word[0..2]`) is allowed but **panics** if the range splits a character, so use it only on boundaries you know (like ASCII text or positions returned by `find`).

> **Try It Yourself (4 mins):** Write `fn first_word(s: &str) -> &str` that returns everything up to the first space (hint: `s.split(' ').next().unwrap_or("")`, or `s.find(' ')` plus slicing). Call it with a `String` and with a literal. Then try returning `String` instead, and notice the call sites don't change.

---

### 16. Lifetimes: When You Write Them and When Elision Does

**Why it matters:** Lifetimes have a scary reputation, but they're just names for "how long a reference is valid." The compiler infers them almost everywhere. You'll write them by hand mostly in two places: functions that return references derived from several inputs, and structs that hold references.

#### What a Lifetime Annotation Means
Lifetime names start with an apostrophe: `'a`, `'b`, `'static`. An annotation doesn't change how long anything lives. It **describes a relationship** so the compiler can check it:
```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() >= y.len() { x } else { y }
}
```
Read it as: "the returned reference is valid for as long as **both** `x` and `y` are valid." Without the annotation, the compiler can't know whether the result borrows from `x` or `y`, so it can't check callers. That's error E0106.

Now the compiler can catch misuse:
```rust
fn main() {
    let a = String::from("a long string");
    let result;
    {
        let b = String::from("short");
        result = longest(&a, &b);
    }                          // b dropped here
    // println!("{result}");   // error[E0597]: `b` does not live long enough
}
```
It might return `&b`, and `b` is gone, so the compiler refuses. It's the same rule as Section 14, now spelled out across a function boundary.

#### Lifetime Elision: Why You Rarely Write Them
For common patterns the compiler fills lifetimes in for you, following three **elision rules**:

1. Each reference parameter gets its own lifetime.
2. If there's exactly **one** input reference, the output gets its lifetime.
3. If one of the inputs is `&self` or `&mut self`, the output gets **self's** lifetime.

So these need no annotations:
```rust
fn first_word(s: &str) -> &str { s.split(' ').next().unwrap_or("") }  // rule 2

struct Doc { title: String }
impl Doc {
    fn title(&self) -> &str { &self.title }                              // rule 3
}
```
You only write lifetimes when the rules can't decide, which in practice means "several reference inputs and a reference output."

#### Structs That Hold References
```rust
struct Highlight<'a> {
    text: &'a str,
}

impl<'a> Highlight<'a> {
    fn new(text: &'a str) -> Self {
        Self { text }
    }
    fn len(&self) -> usize {
        self.text.len()
    }
}
```
`Highlight<'a>` says "a `Highlight` can't outlive the text it points into." That's useful for zero-copy parsers that slice into a big input buffer. For ordinary app code, remember the tip from Section 14: **store a `String` instead** and the lifetime disappears.

#### `'static`
`'static` means "valid for the entire program." String literals are `&'static str`. You'll also see `T: 'static` as a **bound** (for example on `std::thread::spawn`), which means "this type contains no short-lived borrows": it owns all its data. That's why you `move` owned values into threads (Section 33).

> **Try It Yourself (4 mins):** Remove the `<'a>` annotations from `longest` and read error E0106, including its suggested fix. Put them back. Then write `fn pick_first<'a>(x: &'a str, _y: &str) -> &'a str { x }` and confirm the earlier E0597 example now compiles when you call `pick_first(&a, &b)` instead, because the result only depends on `a`.

---

## Part 4: The Everyday Toolbelt

You can now read and write basic Rust. This part covers the tools you'll reach for in every real project: proper error types, collections, iterators and closures, traits and generics, code organization, and tests. It's the bread and butter of the crates you'll read on GitHub.

### 17. Error Handling for Real: Apps vs Libraries

**Why it matters:** Section 11 showed `Result` and `?`. In a real codebase the question becomes: *what type goes in the `Err`?* The Rust community has settled on a clear, simple answer that depends on whether you're writing a **library** (code other people call) or an **application** (the program at the top).

```mermaid
flowchart TD
    A["What am I writing?"] --> B["A library: callers need to react to specific failures"]
    A --> C["An application: I mostly need to report failures well"]
    B --> D["Define an error enum, derive it with thiserror"]
    C --> E["Use anyhow::Result and add .context(...)"]
    D --> F["Apps wrap library errors with ?"]
    E --> F
```

#### Libraries: Precise Error Enums with `thiserror`
Callers of a library may want to handle "file not found" differently from "bad format." So libraries expose an error **enum** with one variant per failure kind. Writing the boilerplate (`Display`, `std::error::Error`, `From` conversions) by hand is tedious; the **`thiserror`** crate derives it:
```bash
cargo add thiserror
```
```rust
use thiserror::Error;

#[derive(Debug, Error)]
pub enum ConfigError {
    #[error("config file not found: {0}")]
    NotFound(String),

    #[error("invalid port {port}: must be 1-65535")]
    BadPort { port: u32 },

    #[error("could not read config")]
    Io(#[from] std::io::Error),
}

pub fn check_port(port: u32) -> Result<u16, ConfigError> {
    u16::try_from(port)
        .ok()
        .filter(|p| *p != 0)
        .ok_or(ConfigError::BadPort { port })
}
```

- `#[error("...")]` writes the `Display` message, with fields interpolated.
- `#[from]` generates a `From<std::io::Error>` impl, so `?` on an I/O call automatically wraps it in `ConfigError::Io`.
- Callers can `match` on the variants.

#### Applications: `anyhow` and Context
At the top of an app, you rarely match on error kinds. You want to stop, and tell the human *what you were trying to do* when it failed. The **`anyhow`** crate gives you one catch-all error type plus `.context()`:
```bash
cargo add anyhow
```
```rust
use anyhow::{Context, Result, bail};
use std::fs;

fn load_port(path: &str) -> Result<u16> {
    let text = fs::read_to_string(path)
        .with_context(|| format!("reading {path}"))?;
    let port: u16 = text.trim().parse()
        .context("config should contain a port number")?;
    if port < 1024 {
        bail!("port {port} needs root; pick 1024 or higher");
    }
    Ok(port)
}

fn main() -> Result<()> {
    let port = load_port("port.txt")?;
    println!("listening on {port}");
    Ok(())
}
```
If `port.txt` is missing, the user sees a readable chain:
```text
Error: reading port.txt

Caused by:
    No such file or directory (os error 2)
```
`anyhow::Result<T>` is shorthand for `Result<T, anyhow::Error>`, and any error type that implements `std::error::Error` (including your `thiserror` enums) converts into it with `?`. `bail!` returns an error immediately; `ensure!(cond, "msg")` is the assert-style version.

#### Panics Are for Bugs
`panic!` (and `unwrap`, `expect`, out-of-bounds indexing) is for "this should be impossible; the program has a bug." It unwinds the stack and, in the main thread, ends the program. Expected failures (missing files, bad input, network timeouts) are `Result`s. A good test: *could a user cause this?* If yes, it's a `Result`.

> **Try It Yourself (5 mins):** In a scratch project, `cargo add anyhow`, paste the `load_port` example, and run it without a `port.txt`. Then create the file with `80` in it, then with `hello`, and compare the three error messages. Notice that you wrote zero error-formatting code.

---

### 18. Collections: `Vec`, `HashMap`, `HashSet`, `BTreeMap`

**Why it matters:** Nearly every program stores a bunch of things and looks them up. Rust's standard collections are fast, well documented, and cover almost every need. Knowing which to pick is half the battle.

| Collection | What it is | Pick it when |
| :--- | :--- | :--- |
| `Vec<T>` | Growable array | The default. Ordered list, fast push/pop at the end, fast indexing. |
| `VecDeque<T>` | Double-ended queue | You push/pop at both ends (queues, sliding windows). |
| `HashMap<K, V>` | Key-value map, hashed | Fast lookup by key; order doesn't matter. |
| `BTreeMap<K, V>` | Key-value map, sorted | You need keys in sorted order or range queries. |
| `HashSet<T>` / `BTreeSet<T>` | Unique values | "Have I seen this?" and deduplication. |
| `BinaryHeap<T>` | Priority queue | Always grab the largest (or smallest) item next. |

#### `Vec<T>`
```rust
let mut langs = vec!["rust", "go"];       // the vec! macro
langs.push("zig");
langs.insert(0, "c");
let last = langs.pop();                   // Some("zig")
// let oops = langs[99];                  // panics: out of bounds
langs.sort();
langs.dedup();
langs.retain(|l| *l != "go");             // keep only matching items
let second = langs.get(1);                // Some(&"rust"): safe, returns Option
println!("{langs:?} {last:?} {second:?}");
```
Prefer `.get(i)` when an index might be out of range; use `[i]` when you know it isn't.

#### `HashMap<K, V>` and the Entry API
```rust
use std::collections::HashMap;

let text = "the cat and the hat and the bat";
let mut counts: HashMap<&str, usize> = HashMap::new();
for word in text.split_whitespace() {
    *counts.entry(word).or_insert(0) += 1;
}
println!("the: {}", counts["the"]);                 // panics if missing
println!("dog: {:?}", counts.get("dog"));           // None: safe lookup
if let Some(n) = counts.get_mut("cat") { *n += 10; }
```
The **entry API** (`entry(key).or_insert(default)`) is the idiomatic "insert if missing, then update" in one lookup. It's how you write counters, groupings and caches.

Keys must implement `Eq` and `Hash` (add `#[derive(PartialEq, Eq, Hash)]` to your own types). Iteration order is **unspecified** and changes between runs; that's deliberate (it resists hash-flooding attacks). If you need stable output, sort the results or use a `BTreeMap`.

#### `BTreeMap<K, V>`
Same API as `HashMap`, but keys stay sorted:
```rust
use std::collections::BTreeMap;

let mut scores = BTreeMap::new();
scores.insert("zoe", 91);
scores.insert("adam", 78);
scores.insert("mia", 85);
for (name, score) in &scores {
    println!("{name}: {score}");      // adam, mia, zoe: always sorted
}
```
Reports, deterministic JSON output and tests all love `BTreeMap`. We'll use it in Part 5 for exactly that reason.

> **Try It Yourself (5 mins):** Read a paragraph of text into a `&str`, count words with a `HashMap` and the entry API, then copy the counts into a `Vec<(&str, usize)>`, sort it by count descending (`v.sort_by(|a, b| b.1.cmp(&a.1))`), and print the top five.

---

### 19. Iterators & Closures

**Why it matters:** Idiomatic Rust uses iterator chains (`filter`, `map`, `sum`, `collect`) instead of hand-written index loops. They're shorter, harder to get wrong, and compile down to the same machine code as the loop you would have written. The Rust folks call this a **zero-cost abstraction**.

#### Closures: Functions You Write Inline
```rust
let add = |a: i32, b: i32| a + b;
let threshold = 10;
let is_big = |n: &i32| *n > threshold;   // captures `threshold` from the environment
println!("{} {}", add(2, 3), is_big(&42));
```
A **closure** is an anonymous function that can **capture** variables from where it's defined. Types are usually inferred. Closures capture in the least demanding way that works: by shared reference, by mutable reference, or by value. To force capture by value (needed for threads and async tasks), write `move |x| ...`.

Under the hood every closure implements one or more of three traits, which you'll see in function signatures:
| Trait | Means | Example |
| :--- | :--- | :--- |
| `Fn` | Only reads what it captured; callable many times | `|x| x + offset` |
| `FnMut` | Changes what it captured; callable many times | `|x| { total += x; }` |
| `FnOnce` | Consumes what it captured; callable once | `move || drop(buffer)` |

#### Iterators
An **iterator** is anything that implements the `Iterator` trait, whose core is one method: `next()`, returning `Some(item)` until it returns `None`. Three ways to get one from a collection:
```rust
let v = vec![1, 2, 3];
for x in v.iter() { }        // yields &i32 (borrow)
let mut w = vec![1, 2, 3];
for x in w.iter_mut() { *x *= 2; }   // yields &mut i32
for x in v.into_iter() { }   // yields i32, consumes v
```
(`for x in &v` is shorthand for `v.iter()`, and `for x in v` for `v.into_iter()`.)

#### Adapters and Consumers
**Adapters** transform an iterator into another iterator. They're **lazy**: nothing happens until a **consumer** pulls items through.
```rust
let orders = vec![120, 45, 300, 15, 80];

let big_total: i32 = orders.iter()
    .filter(|&&amount| amount >= 50)    // adapter: keep some
    .map(|amount| amount * 2)           // adapter: transform
    .sum();                             // consumer: drive it and add up
println!("{big_total}");                // (120 + 300 + 80) * 2 = 1000
```
The most-used tools:

| Adapters (lazy) | Consumers (do the work) |
| :--- | :--- |
| `map`, `filter`, `filter_map` | `collect`, `sum`, `count`, `product` |
| `enumerate`, `zip`, `chain` | `min`, `max`, `min_by_key`, `max_by_key` |
| `take`, `skip`, `take_while`, `skip_while` | `any`, `all`, `find`, `position` |
| `rev`, `peekable`, `flat_map`, `flatten` | `fold`, `for_each`, `last`, `nth` |
| `cloned`, `copied`, `windows` (slices), `chunks` (slices) | `partition`, `unzip`, `reduce` |

#### `collect()`: Into Whatever You Want
`collect` builds any collection; you pick which by annotating the type:
```rust
use std::collections::{HashMap, HashSet};

let words = ["apple", "bob", "apple", "cat"];
let lengths: Vec<usize> = words.iter().map(|w| w.len()).collect();
let unique: HashSet<&str> = words.iter().copied().collect();
let by_len: HashMap<&str, usize> = words.iter().map(|w| (*w, w.len())).collect();

// Collecting Results: stops at the first error
let nums: Result<Vec<i32>, _> = ["1", "2", "x"].iter().map(|s| s.parse::<i32>()).collect();
println!("{lengths:?} {} {} {nums:?}", unique.len(), by_len.len());
```
That last trick, collecting an iterator of `Result`s into a `Result<Vec<_>, _>`, is worth memorizing. The `::<i32>` syntax is the **turbofish**: it tells a generic function which type to use.

> [!TIP]
> **Ampersand soup.** In `.filter(|&&amount| ...)`, `iter()` yields `&i32`, and `filter` passes a reference *to that*, so the closure receives `&&i32`. The `&&amount` pattern strips both. If that's confusing, write `.filter(|amount| **amount >= 50)` or use `.copied()` first: `orders.iter().copied().filter(|a| *a >= 50)`. rust-analyzer's inlay hints show you exactly what type each closure gets.

> **Try It Yourself (5 mins):** Given `let temps = vec![18.5, 22.1, 30.4, 15.0, 27.9];`, use one iterator chain each to find: the count above 20.0, the max (hint: `.copied().fold(f64::MIN, f64::max)`), and a `Vec<String>` of labels like `"30.4 hot"` for values above 25.

---

### 20. Traits: Shared Behavior

**Why it matters:** Traits are Rust's version of interfaces. They're how the standard library makes `println!`, `==`, `for` loops, `?` and `+` work for your types, and how crates like serde plug into everything. Understanding traits is the difference between reading Rust and *really* reading Rust.

#### Defining and Implementing a Trait
```rust
trait Summary {
    fn author(&self) -> String;

    // A default method: implementors get it for free, but can override it
    fn summarize(&self) -> String {
        format!("(Read more from {}...)", self.author())
    }
}

struct Post { user: String, body: String }
struct Commit { sha: String, message: String }

impl Summary for Post {
    fn author(&self) -> String { format!("@{}", self.user) }
}

impl Summary for Commit {
    fn author(&self) -> String { String::from("git") }
    fn summarize(&self) -> String {
        format!("{}: {}", &self.sha[..7], self.message)
    }
}
```
A type opts into a trait with an explicit `impl Trait for Type` block. There's no inheritance: types don't extend other types, they implement behaviors.

#### The Standard Traits You'll Implement or Derive
| Trait | Gives you | Usually |
| :--- | :--- | :--- |
| `Debug` | `{:?}` formatting | Derive |
| `Display` | `{}` formatting, `.to_string()` | Implement by hand |
| `Clone`, `Copy` | `.clone()`, implicit copies | Derive |
| `PartialEq`, `Eq` | `==`, `!=` | Derive |
| `PartialOrd`, `Ord` | `<`, `>`, sorting | Derive |
| `Hash` | Use as `HashMap` key | Derive |
| `Default` | `Type::default()` | Derive or implement |
| `From` / `Into` | Conversions; `?` uses `From` for errors | Implement `From`; you get `Into` free |
| `Iterator` | Works with `for` and all adapters | Implement `next` |
| `Drop` | Custom cleanup | Implement (rarely) |

Implementing `Display` is something you'll do often:
```rust
use std::fmt;

struct Celsius(f64);

impl fmt::Display for Celsius {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{:.1}°C", self.0)
    }
}

fn main() {
    let t = Celsius(21.456);
    println!("It's {t}");               // It's 21.5°C
    let s: String = t.to_string();      // free, because of Display
    println!("{s}");
}
```

#### The Orphan Rule
You can implement a trait for a type only if **either the trait or the type is defined in your crate**. You can implement `Display` for your `Celsius`, or your `Summary` for `Vec<i32>`, but not the standard `Display` for the standard `Vec`. This keeps two crates from conflicting. The workaround is the newtype pattern from Section 9: wrap it (`struct Lines(Vec<String>)`) and implement on the wrapper.

> **Try It Yourself (4 mins):** Implement `Display` for a `struct Money { cents: i64 }` so that `println!("{}", Money { cents: 12345 })` prints `$123.45` and `Money { cents: -50 }` prints `-$0.50` (hint: check `self.cents < 0` for the sign, then use `let abs = self.cents.unsigned_abs();` with `abs / 100` and `abs % 100` formatted as `{:02}`—plain `cents / 100` and `cents % 100` breaks on negative values like `$-123.-45`). Then call `.to_string()` on one.

---

### 21. Generics & Trait Bounds

**Why it matters:** Generics let you write one function or type that works with many types, and trait bounds say *what those types must be able to do*. This is how `Vec<T>`, `Option<T>` and `HashMap<K, V>` work, and it's how you avoid copy-pasting code for `i32`, `f64` and friends.

#### Generic Functions
```rust
fn largest<T: PartialOrd + Copy>(items: &[T]) -> Option<T> {
    let mut iter = items.iter().copied();
    let mut best = iter.next()?;
    for item in iter {
        if item > best { best = item; }
    }
    Some(best)
}

fn main() {
    println!("{:?}", largest(&[3, 9, 2]));       // Some(9)
    println!("{:?}", largest(&[1.5, 0.2]));      // Some(1.5)
    println!("{:?}", largest::<char>(&[]));      // None
}
```
`T: PartialOrd + Copy` is a **trait bound**: "`T` can be any type that can be compared with `>` and copied." Without the bound, `item > best` wouldn't compile, because the compiler can't assume every type is comparable. Bounds are how generic code tells the compiler what it's allowed to do.

#### Three Ways to Write Bounds
```rust
use std::fmt::Display;

// 1. Inline
fn show<T: Display>(item: T) { println!("[{item}]"); }

// 2. `impl Trait` in argument position (shorthand for the same thing)
fn show2(item: impl Display) { println!("[{item}]"); }

// 3. A `where` clause, for when bounds get long
fn report<K, V>(pairs: &[(K, V)])
where
    K: Display,
    V: Display + PartialOrd,
{
    for (k, v) in pairs { println!("{k} = {v}"); }
}
```
And `impl Trait` in **return** position means "I return some specific type that implements this trait; you don't need to know which":
```rust
fn evens(limit: u32) -> impl Iterator<Item = u32> {
    (0..limit).filter(|n| n % 2 == 0)
}
```
That's how you return iterator chains and closures without spelling out their (unspellable) types.

Structs and `impl` blocks can be generic too: `struct Pair<T> { a: T, b: T }` with `impl<T: PartialOrd> Pair<T> { ... }`.

#### How Generics Run So Fast
Rust uses **monomorphization**: at compile time it generates a separate copy of `largest` for `i32`, one for `f64`, and so on, each fully optimized. You pay nothing at runtime. The trade-off is compile time and binary size, which is one reason big generic-heavy crates build slowly (Section 39 has fixes).

> **Try It Yourself (4 mins):** Write `fn print_all<T: std::fmt::Debug>(items: &[T])` that prints each item with its index. Call it with a slice of numbers and a slice of strings. Then remove the `Debug` bound and read the error: the compiler suggests the exact bound to add.

---

### 22. Trait Objects: `dyn Trait`

**Why it matters:** Generics pick the concrete type at compile time. Sometimes you don't know the type until runtime: a list of different shapes, a plugin chosen from a config file, "some kind of error." **Trait objects** handle that.

```rust
trait Shape {
    fn area(&self) -> f64;
    fn name(&self) -> String;
}

struct Circle(f64);
struct Square(f64);

impl Shape for Circle {
    fn area(&self) -> f64 { std::f64::consts::PI * self.0 * self.0 }
    fn name(&self) -> String { "circle".into() }
}
impl Shape for Square {
    fn area(&self) -> f64 { self.0 * self.0 }
    fn name(&self) -> String { "square".into() }
}

fn main() {
    let shapes: Vec<Box<dyn Shape>> = vec![
        Box::new(Circle(1.0)),
        Box::new(Square(2.0)),
    ];
    for s in &shapes {
        println!("{} has area {:.2}", s.name(), s.area());
    }
}
```
`Box<dyn Shape>` means "a heap-allocated value of *some* type that implements `Shape`." A `Vec<T>` normally holds one type; boxing them behind the trait lets one vector hold circles and squares together. You can also use `&dyn Shape` when you're just borrowing.

#### How It Works: The vtable
A trait object is a **fat pointer**: a pointer to the data plus a pointer to a **vtable** (a small table of function pointers for that type's trait methods). Calling `s.area()` looks the function up in the vtable at runtime. That's **dynamic dispatch**, versus generics' **static dispatch**.

| | Generics (`T: Trait`, `impl Trait`) | Trait objects (`dyn Trait`) |
| :--- | :--- | :--- |
| Type chosen | At compile time | At runtime |
| Speed | Fastest; calls can be inlined | One pointer lookup per call (usually negligible) |
| Mixed types in one collection | No | Yes |
| Binary size | Bigger (one copy per type) | Smaller (one copy) |
| Typical use | Library APIs, hot loops | Plugins, heterogeneous lists, `Box<dyn Error>` |

**Default to generics; reach for `dyn` when you need a mix of types.** You've already used one: `Box<dyn std::error::Error>` in Section 11 is a trait object that holds any error.

#### Object Safety (Dyn Compatibility)
Not every trait can be made into a `dyn` object. Roughly: its methods can't be generic and can't return `Self`, because the vtable needs one concrete function per method. If you hit "the trait cannot be made into an object," that's why; the error message lists the offending method.

> **Try It Yourself (3 mins):** Add a `Triangle { base: f64, height: f64 }` that implements `Shape` and push it into the `shapes` vector. Then write `fn total_area(shapes: &[Box<dyn Shape>]) -> f64` using `.iter().map(...).sum()`.

---

### 23. Modules, Crates, Workspaces & Visibility

**Why it matters:** A 50-line program fits in `main.rs`. A real project needs folders, public APIs, and maybe several crates that build together. Rust's module system is strict and explicit, which confuses people for a day and then makes large codebases easy to navigate.

#### The Vocabulary
- **Package:** what `cargo new` makes; one `Cargo.toml`.
- **Crate:** one compilation unit, either a **binary** (`src/main.rs`) or a **library** (`src/lib.rs`). A package has at most one library crate and any number of binaries (`src/bin/*.rs`).
- **Module:** a namespace inside a crate, declared with `mod`.
- **Workspace:** several packages sharing one `Cargo.lock` and one `target/` folder.

#### Modules Map to Files
You **declare** a module with `mod name;` in its parent, and Cargo looks for `name.rs` (or `name/mod.rs`):
```text
src/
├── main.rs          // mod config; mod net;
├── config.rs        // the `config` module
└── net/
    ├── mod.rs       // (or src/net.rs) the `net` module: pub mod http;
    └── http.rs      // the `net::http` module
```
Files are *not* modules automatically. If you create `utils.rs` and forget `mod utils;`, it's silently ignored. That's the #1 module surprise.

```mermaid
flowchart TD
    R["crate (src/main.rs)"] --> C["config (src/config.rs)"]
    R --> N["net (src/net.rs)"]
    N --> H["net::http (src/net/http.rs)"]
    R --> T["tests module (cfg(test))"]
```

#### Visibility: Private by Default
Everything is **private** to its module unless marked `pub`:
```rust
// src/config.rs
pub struct Config {
    pub port: u16,       // public field
    secret: String,      // private: only code in this module can touch it
}

impl Config {
    pub fn new(port: u16) -> Self {
        Self { port, secret: String::from("fake-dev-secret") }
    }
    fn rotate(&mut self) { }   // private helper
}
```
Finer-grained options: `pub(crate)` (visible anywhere in this crate, not to outside users) and `pub(super)` (visible to the parent module). Use `pub(crate)` freely in applications; save plain `pub` for what's genuinely your public API in libraries.

#### Paths and `use`
```rust
// src/main.rs
mod config;
mod net;

use config::Config;                 // bring a name into scope
use std::collections::{HashMap, HashSet};   // nested imports
use std::io::{self, Write};         // `self` imports the module itself too

fn main() {
    let c = Config::new(8080);
    net::http::get("http://example.com");   // or a full path
}
```
Paths start with `crate::` (this crate's root), `super::` (the parent module), `self::` (this module), or a crate name (`std::`, `serde::`). Libraries often **re-export** their important items at the top (`pub use crate::parser::parse;`) so users can write `mylib::parse`.

#### Workspaces
When one repo holds several related crates (a core library, a CLI and a server, say), make a workspace. A root `Cargo.toml`:
```toml
[workspace]
resolver = "3"
members = ["crates/app-core", "crates/app-cli", "crates/app-server"]

[workspace.dependencies]
serde = { version = "1", features = ["derive"] }
```
Each member can then write `serde = { workspace = true }` to share one version. `cargo build` and `cargo test` at the root operate on everything; `cargo test -p app-cli` targets one member. Members depend on each other by path: `app-core = { path = "../app-core" }`. (Avoid naming a crate plain `core` or `std`: it shadows Rust's built-in `::core` crate and breaks macros like `serde` and `thiserror` that expand to `::core::...` paths.)

> [!TIP]
> **Start with one package, split later.** A single package with `lib.rs` plus `main.rs` (which is what Part 5 builds) covers most projects. Split into a workspace when compile times hurt or when parts need to be published or reused separately.

> **Try It Yourself (5 mins):** In a scratch project, move a function into `src/math.rs`, declare `mod math;` in `main.rs`, and call it as `math::double(4)`. Read the "function `double` is private" error, add `pub`, and try again. Then create `src/unused.rs` without declaring it and confirm `cargo build` doesn't even look at it.

---

### 24. Testing: Unit, Integration & Doc Tests

**Why it matters:** Testing is built into the language and into Cargo, with no framework to choose and no config. Because it's so easy, Rust projects tend to be well tested, and the compiler plus a test suite gives you real confidence to refactor.

#### Unit Tests: Next to the Code
By convention, unit tests live at the bottom of the file they test, in a `tests` module that's only compiled for `cargo test`:
```rust
pub fn slugify(title: &str) -> String {
    title
        .to_lowercase()
        .split_whitespace()
        .collect::<Vec<_>>()
        .join("-")
}

#[cfg(test)]
mod tests {
    use super::*;      // bring the parent module's items into scope

    #[test]
    fn spaces_become_dashes() {
        assert_eq!(slugify("Hello Rust World"), "hello-rust-world");
    }

    #[test]
    fn extra_whitespace_is_ignored() {
        assert_eq!(slugify("  Pro   Enough "), "pro-enough");
    }

    fn divide(a: i32, b: i32) -> i32 {
        a / b
    }

    #[test]
    #[should_panic(expected = "divide by zero")]
    fn panics_are_testable() {
        divide(1, 0);
    }
}
```
Unit tests can test private functions, because they're inside the module.

Assertion macros: `assert!(cond)`, `assert_eq!(left, right)`, `assert_ne!`, all with optional custom messages: `assert!(x > 0, "x was {x}")`. A test can also return `Result<(), E>` so you can use `?` inside it.

#### Integration Tests: From the Outside
Files in a top-level `tests/` folder are compiled as separate crates that can only use your library's **public** API, just like a real user:
```text
my_crate/
├── src/lib.rs
└── tests/
    └── api.rs      // use my_crate::slugify; #[test] fn ... { }
```
Each file in `tests/` is its own test binary. Integration tests need a library crate (`lib.rs`) to import from, which is one more reason to put your logic in `lib.rs` and keep `main.rs` thin.

#### Doc Tests: Examples That Can't Rot
Code blocks in `///` doc comments are compiled and run by `cargo test`:
````rust
/// Turns a title into a URL slug.
///
/// ```
/// assert_eq!(my_crate::slugify("Hi There"), "hi-there");
/// ```
pub fn slugify(title: &str) -> String {
    // ...
}
````
If someone changes the function and the example breaks, the test fails. That's why Rust documentation examples are so reliable.

#### Running Tests
```bash
cargo test                       # everything: unit, integration, doc tests
cargo test slugify               # only tests whose name contains "slugify"
cargo test --test api            # only tests/api.rs
cargo test -- --nocapture        # show println! output from passing tests
cargo test -- --test-threads=1   # run serially (tests run in parallel by default)
cargo test --release             # test optimized code
```
Mark slow tests `#[ignore]` and run them with `cargo test -- --ignored`.

Popular extras when you outgrow the basics: **`cargo-nextest`** (a faster, nicer test runner), **`insta`** (snapshot testing), **`proptest`** (property-based testing that generates random inputs), and **`criterion`** for benchmarks.

> **Try It Yourself (5 mins):** `cargo new --lib slugs`, paste `slugify` and its tests into `src/lib.rs`, add the doc comment (changing `my_crate` to `slugs`), and run `cargo test`. You'll see separate groups of results for unit tests and doc tests. Break `slugify` on purpose (remove `.to_lowercase()`) and read how `assert_eq!` reports left vs right.

---

## Part 5: Hands-On: Build `loglens`, a Log Analyzer CLI and Web Service

Here's a job you'll meet early in your career: your team's services write **JSON-lines** logs (one JSON object per line), and nobody can answer simple questions like "what's our error rate?" or "which requests were slowest?" without grepping by hand. You'll build **`loglens`**: first a command-line tool, then a small HTTP service that accepts logs and serves a report, with tests for both.

Each section starts with the **problem**, shows complete code, and calls out **which Rust ideas team up**. Every file is shown in full, so by Section 31 you'll have a working project. Type it in rather than pasting if you can; the compiler errors you hit along the way are part of the lesson.

```mermaid
flowchart LR
    F["app.jsonl file"] --> CLI["main.rs: clap CLI (analyze)"]
    H["HTTP POST /logs"] --> SRV["server.rs: axum routes"]
    CLI --> P["entry.rs: parse with serde"]
    SRV --> P
    P --> S["stats.rs: summarize into a Report"]
    S --> OUT1["Text or JSON report on stdout"]
    S --> OUT2["GET /report as JSON"]
```

### 25. The Plan and the Project Skeleton

**The problem:** You want one codebase that serves two front ends (a CLI and a web API) without duplicating the parsing and statistics logic.

**The design:** one Cargo package with a **library crate** (`src/lib.rs`) holding the logic, and a thin **binary crate** (`src/main.rs`) for the CLI. Integration tests in `tests/` can then use the library directly (Section 24).
```bash
cargo new loglens
cd loglens
cargo add serde --features derive
cargo add serde_json thiserror anyhow
cargo add clap --features derive
cargo add axum
cargo add tokio --features full
cargo add --dev tower --features util
cargo add --dev http-body-util
```
Your `Cargo.toml` should now look like this (`cargo add` may pick newer compatible versions; that's fine):
```toml
[package]
name = "loglens"
version = "0.1.0"
edition = "2024"

[dependencies]
anyhow = "1"
axum = "0.8"
clap = { version = "4", features = ["derive"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
thiserror = "2"
tokio = { version = "1", features = ["full"] }

[dev-dependencies]
http-body-util = "0.1"
tower = { version = "0.5", features = ["util"] }
```
The final layout:
```text
loglens/
├── Cargo.toml
├── sample.jsonl         # test data
├── src/
│   ├── lib.rs           # declares modules, re-exports the public API
│   ├── entry.rs         # LogEntry, Level, ParseError, parsing
│   ├── stats.rs         # Report and summarize()
│   ├── server.rs        # the axum web service
│   └── main.rs          # the clap CLI
└── tests/
    ├── cli.rs           # runs the real binary
    └── api.rs           # exercises the HTTP routes in memory
```
Create `sample.jsonl` in the project root:
```text
{"ts":"2026-12-01T09:00:00Z","level":"INFO","service":"api","msg":"GET /","latency_ms":12}
{"ts":"2026-12-01T09:00:01Z","level":"INFO","service":"api","msg":"GET /users","latency_ms":48}
{"ts":"2026-12-01T09:00:02Z","level":"WARN","service":"db","msg":"slow query","latency_ms":910}
{"ts":"2026-12-01T09:00:03Z","level":"ERROR","service":"api","msg":"upstream timeout","latency_ms":3000}
{"ts":"2026-12-01T09:00:04Z","level":"INFO","service":"auth","msg":"login ok","latency_ms":95}
{"ts":"2026-12-01T09:00:05Z","level":"DEBUG","service":"auth","msg":"cache warm"}
oops: not json
{"ts":"2026-12-01T09:00:06Z","level":"ERROR","service":"db","msg":"connection reset","latency_ms":15}
```
(The broken line is on purpose: real logs are messy.) And the library root, `src/lib.rs`:
```rust
//! loglens: parse and summarize JSON-lines logs.

pub mod entry;
pub mod server;
pub mod stats;

pub use entry::{Level, LogEntry, ParseError, parse_all, parse_line};
pub use stats::{Report, summarize};
```
**Works with:** modules and re-exports (Section 23), so callers write `loglens::parse_all` instead of `loglens::entry::parse_all`.

### 26. Model the Data: serde and a Real Error Type

**The problem:** Each line must become a typed Rust value, and bad lines must produce errors that say *which line* failed, without stopping the whole run.

**The fix:** **serde** (SERialize/DEserialize) turns JSON into your structs via a derive, and **thiserror** gives you a precise error enum (Section 17). Create `src/entry.rs`:
```rust
use serde::{Deserialize, Serialize};
use thiserror::Error;

/// Severity of a log line. Serialized as "INFO", "WARN", etc.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, Serialize, Deserialize)]
#[serde(rename_all = "UPPERCASE")]
pub enum Level {
    Trace,
    Debug,
    Info,
    Warn,
    Error,
}

/// One parsed log line.
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct LogEntry {
    pub ts: String,
    pub level: Level,
    pub service: String,
    pub msg: String,
    #[serde(default)]
    pub latency_ms: Option<u64>,
}

#[derive(Debug, Error)]
pub enum ParseError {
    #[error("line {line}: invalid JSON: {source}")]
    Json {
        line: usize,
        #[source]
        source: serde_json::Error,
    },
    #[error("line {line}: empty service name")]
    EmptyService { line: usize },
}

/// Parses one line. `line_no` is 1-based and only used in error messages.
///
/// ```
/// use loglens::{Level, parse_line};
/// let line = r#"{"ts":"t","level":"WARN","service":"api","msg":"slow"}"#;
/// let entry = parse_line(line, 1).unwrap();
/// assert_eq!(entry.level, Level::Warn);
/// assert_eq!(entry.latency_ms, None);
/// ```
pub fn parse_line(line: &str, line_no: usize) -> Result<LogEntry, ParseError> {
    let entry: LogEntry = serde_json::from_str(line)
        .map_err(|source| ParseError::Json { line: line_no, source })?;
    if entry.service.trim().is_empty() {
        return Err(ParseError::EmptyService { line: line_no });
    }
    Ok(entry)
}

/// Parses every non-blank line, keeping good entries and errors separately.
pub fn parse_all(text: &str) -> (Vec<LogEntry>, Vec<ParseError>) {
    let mut entries = Vec::new();
    let mut errors = Vec::new();
    for (i, line) in text.lines().enumerate() {
        if line.trim().is_empty() {
            continue;
        }
        match parse_line(line, i + 1) {
            Ok(entry) => entries.push(entry),
            Err(err) => errors.push(err),
        }
    }
    (entries, errors)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn parses_a_good_line() {
        let line = r#"{"ts":"2026-12-01T09:00:00Z","level":"INFO","service":"api","msg":"ok","latency_ms":12}"#;
        let entry = parse_line(line, 1).unwrap();
        assert_eq!(entry.level, Level::Info);
        assert_eq!(entry.latency_ms, Some(12));
    }

    #[test]
    fn reports_the_line_number_on_bad_json() {
        let err = parse_line("not json", 7).unwrap_err();
        assert!(err.to_string().starts_with("line 7:"));
    }

    #[test]
    fn rejects_unknown_levels() {
        let line = r#"{"ts":"t","level":"LOUD","service":"api","msg":"?"}"#;
        assert!(parse_line(line, 1).is_err());
    }

    #[test]
    fn skips_blank_lines() {
        let text = "\n{\"ts\":\"t\",\"level\":\"ERROR\",\"service\":\"db\",\"msg\":\"down\"}\n\n";
        let (entries, errors) = parse_all(text);
        assert_eq!(entries.len(), 1);
        assert!(errors.is_empty());
    }
}
```
**What to notice:**

- `#[serde(rename_all = "UPPERCASE")]` maps the JSON strings `"INFO"`, `"WARN"` onto your enum variants. An unknown level like `"LOUD"` is a parse error for free: the enum makes invalid states unrepresentable (Section 10).
- `Option<u64>` for `latency_ms` means "this field may be missing." serde fills in `None`.
- `r#"..."#` is a **raw string**: no escaping needed for the quotes inside.
- `map_err` plus `?` converts serde's error into your own variant and adds the line number (Section 11).
- The `Level` derives include `Ord` and `Hash`, so it can be a `BTreeMap` or `HashMap` key in the next section.

Run `cargo test` now: four unit tests and one doc test should pass (if you're building file-by-file, create empty `src/stats.rs` and `src/server.rs` and temporarily comment out `pub use stats::{Report, summarize};` in `src/lib.rs` until Section 27).

### 27. Crunch the Numbers: Iterators and Collections

**The problem:** Turn a pile of entries into a report: counts per level and per service, the error rate, average latency, and the slowest requests.

**The fix:** collections from Section 18 and iterator chains from Section 19. Create `src/stats.rs`:
```rust
use std::collections::{BTreeMap, HashMap};

use serde::Serialize;

use crate::entry::{Level, LogEntry};

/// A summary of a set of log entries.
#[derive(Debug, PartialEq, Serialize)]
pub struct Report {
    pub total: usize,
    pub by_level: BTreeMap<Level, usize>,
    pub by_service: BTreeMap<String, usize>,
    pub error_rate: f64,
    pub avg_latency_ms: Option<f64>,
    pub slowest: Vec<LogEntry>,
}

/// Builds a report. `top` is how many of the slowest entries to keep.
pub fn summarize(entries: &[LogEntry], top: usize) -> Report {
    let total = entries.len();

    let mut by_level: BTreeMap<Level, usize> = BTreeMap::new();
    let mut by_service: HashMap<&str, usize> = HashMap::new();
    for entry in entries {
        *by_level.entry(entry.level).or_insert(0) += 1;
        *by_service.entry(entry.service.as_str()).or_default() += 1;
    }

    let errors = by_level.get(&Level::Error).copied().unwrap_or(0);
    let error_rate = if total == 0 {
        0.0
    } else {
        errors as f64 / total as f64
    };

    let latencies: Vec<u64> = entries.iter().filter_map(|e| e.latency_ms).collect();
    let avg_latency_ms = if latencies.is_empty() {
        None
    } else {
        Some(latencies.iter().sum::<u64>() as f64 / latencies.len() as f64)
    };

    let mut timed: Vec<&LogEntry> = entries.iter().filter(|e| e.latency_ms.is_some()).collect();
    timed.sort_by_key(|e| std::cmp::Reverse(e.latency_ms));
    let slowest = timed.into_iter().take(top).cloned().collect();

    Report {
        total,
        by_level,
        by_service: by_service
            .into_iter()
            .map(|(name, count)| (name.to_string(), count))
            .collect(),
        error_rate,
        avg_latency_ms,
        slowest,
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    fn entry(level: Level, service: &str, latency: Option<u64>) -> LogEntry {
        LogEntry {
            ts: "2026-12-01T00:00:00Z".to_string(),
            level,
            service: service.to_string(),
            msg: "test".to_string(),
            latency_ms: latency,
        }
    }

    #[test]
    fn counts_and_rates() {
        let entries = vec![
            entry(Level::Info, "api", Some(10)),
            entry(Level::Error, "api", Some(30)),
            entry(Level::Info, "db", None),
            entry(Level::Error, "db", Some(50)),
        ];
        let report = summarize(&entries, 2);
        assert_eq!(report.total, 4);
        assert_eq!(report.by_level[&Level::Error], 2);
        assert_eq!(report.by_service["api"], 2);
        assert_eq!(report.error_rate, 0.5);
        assert_eq!(report.avg_latency_ms, Some(30.0));
        assert_eq!(report.slowest.len(), 2);
        assert_eq!(report.slowest[0].latency_ms, Some(50));
    }

    #[test]
    fn empty_input_is_fine() {
        let report = summarize(&[], 5);
        assert_eq!(report.total, 0);
        assert_eq!(report.error_rate, 0.0);
        assert_eq!(report.avg_latency_ms, None);
        assert!(report.slowest.is_empty());
    }
}
```
**What to notice:**

- `summarize` takes `&[LogEntry]`, a borrowed slice, so callers keep their data (Sections 13 and 15).
- The service counter uses `HashMap<&str, usize>`: its keys **borrow** from the entries, so counting allocates no new strings. Only at the end do we convert to an owned, sorted `BTreeMap<String, usize>` for stable output.
- `filter_map(|e| e.latency_ms)` skips missing latencies in one step.
- Sorting `Vec<&LogEntry>` (references) instead of cloning everything first means we only `.cloned()` the few entries we keep.
- `empty_input_is_fine` guards the divide-by-zero case. Edge-case tests like this are where bugs actually live.

### 28. The Command Line: clap and anyhow

**The problem:** Users need `loglens analyze app.jsonl`, with `--help`, a `--json` flag, and friendly errors when a file is missing.

**The fix:** **clap**'s derive API turns a struct into a full argument parser, and **anyhow** (Section 17) handles app-level errors. Replace `src/main.rs`:
```rust
use std::fs;
use std::path::{Path, PathBuf};

use anyhow::{Context, Result};
use clap::{Parser, Subcommand};
use loglens::{Report, parse_all, summarize};

/// Summarize JSON-lines log files.
#[derive(Parser)]
#[command(version, about)]
struct Cli {
    #[command(subcommand)]
    command: Command,
}

#[derive(Subcommand)]
enum Command {
    /// Analyze a log file and print a report
    Analyze {
        /// Path to a JSON-lines log file
        file: PathBuf,
        /// How many of the slowest entries to show
        #[arg(long, default_value_t = 5)]
        top: usize,
        /// Print JSON instead of a text report
        #[arg(long)]
        json: bool,
    },
    /// Run the HTTP API
    Serve {
        /// Address to listen on
        #[arg(long, default_value = "127.0.0.1:3000")]
        addr: String,
    },
}

fn main() -> Result<()> {
    let cli = Cli::parse();
    match cli.command {
        Command::Analyze { file, top, json } => analyze(&file, top, json),
        Command::Serve { addr } => serve(&addr),
    }
}

fn analyze(file: &Path, top: usize, json: bool) -> Result<()> {
    let text = fs::read_to_string(file)
        .with_context(|| format!("could not read {}", file.display()))?;
    let (entries, errors) = parse_all(&text);
    for err in &errors {
        eprintln!("warning: {err}");
    }
    let report = summarize(&entries, top);
    if json {
        println!("{}", serde_json::to_string_pretty(&report)?);
    } else {
        print_report(&report);
    }
    Ok(())
}

fn print_report(report: &Report) {
    println!("Entries:     {}", report.total);
    println!("Error rate:  {:.1}%", report.error_rate * 100.0);
    match report.avg_latency_ms {
        Some(avg) => println!("Avg latency: {avg:.1} ms"),
        None => println!("Avg latency: n/a"),
    }
    println!("\nBy level:");
    for (level, count) in &report.by_level {
        println!("  {level:?}: {count}");
    }
    println!("\nBy service:");
    for (service, count) in &report.by_service {
        println!("  {service}: {count}");
    }
    println!("\nSlowest:");
    for entry in &report.slowest {
        let ms = entry.latency_ms.unwrap_or(0);
        println!("  {ms:>6} ms  {:<6} {}", entry.service, entry.msg);
    }
}

fn serve(addr: &str) -> Result<()> {
    let runtime = tokio::runtime::Runtime::new()?;
    runtime.block_on(loglens::server::run(addr))
}
```
Try it (you'll need Section 29's `server.rs` before this compiles; if you're following along strictly in order, either add a temporary stub `pub async fn run(_addr: &str) -> anyhow::Result<()> { todo!() }` in `src/server.rs`, or comment out both the `Serve` match arm and `fn serve`):
```bash
cargo run -- analyze sample.jsonl --top 3
```
```text
warning: line 7: invalid JSON: expected value at line 1 column 1
Entries:     7
Error rate:  28.6%
Avg latency: 680.0 ms

By level:
  Debug: 1
  Info: 3
  Warn: 1
  Error: 2

By service:
  api: 3
  auth: 2
  db: 2

Slowest:
    3000 ms  api    upstream timeout
     910 ms  db     slow query
      95 ms  auth   login ok
```
And the other paths:
```bash
cargo run -- --help                          # generated from your doc comments
cargo run -- analyze sample.jsonl --json     # machine-readable output
cargo run -- analyze missing.jsonl           # Error: could not read missing.jsonl / Caused by: ...
```
**What to notice:** the `///` doc comments *are* the help text. Levels print in severity order because `Level` derives `Ord` in declaration order and `BTreeMap` sorts by key. Warnings go to **stderr** (`eprintln!`) and the report to **stdout**, so `loglens analyze x --json > report.json` captures clean JSON. And `serve` builds a tokio runtime only when needed: the CLI path stays plain synchronous code (more on that choice in Section 34).

### 29. Turn It Into a Web Service with axum

**The problem:** Other services want to push logs over HTTP and fetch a live report, instead of copying files around.

**The fix:** **axum**, the web framework from the tokio team, on top of the **tokio** async runtime. Three routes:

| Method and path | Does |
| :--- | :--- |
| `GET /health` | Returns `ok` (for load balancers and uptime checks) |
| `POST /logs` | Body is JSON-lines text; parses and stores entries; returns accepted/rejected counts |
| `GET /report?top=N` | Returns the `Report` as JSON |

Create `src/server.rs`:
```rust
use std::sync::{Arc, Mutex};

use axum::{
    Json, Router,
    extract::{Query, State},
    http::StatusCode,
    routing::{get, post},
};
use serde::{Deserialize, Serialize};

use crate::entry::{LogEntry, parse_all};
use crate::stats::{Report, summarize};

/// Shared state: every request handler gets a cheap clone of this.
#[derive(Clone, Default)]
pub struct AppState {
    entries: Arc<Mutex<Vec<LogEntry>>>,
}

#[derive(Debug, PartialEq, Serialize, Deserialize)]
pub struct IngestResult {
    pub accepted: usize,
    pub rejected: usize,
}

#[derive(Debug, Deserialize)]
pub struct ReportParams {
    top: Option<usize>,
}

/// Builds the router with fresh, empty state.
pub fn app() -> Router {
    Router::new()
        .route("/health", get(health))
        .route("/logs", post(ingest))
        .route("/report", get(report))
        .with_state(AppState::default())
}

async fn health() -> &'static str {
    "ok"
}

async fn ingest(State(state): State<AppState>, body: String) -> (StatusCode, Json<IngestResult>) {
    let (entries, errors) = parse_all(&body);
    let result = IngestResult {
        accepted: entries.len(),
        rejected: errors.len(),
    };
    state.entries.lock().unwrap().extend(entries);
    let status = if result.accepted == 0 && result.rejected > 0 {
        StatusCode::BAD_REQUEST
    } else {
        StatusCode::OK
    };
    (status, Json(result))
}

async fn report(
    State(state): State<AppState>,
    Query(params): Query<ReportParams>,
) -> Json<Report> {
    let entries = state.entries.lock().unwrap();
    Json(summarize(&entries, params.top.unwrap_or(5)))
}

/// Binds to `addr` and serves until the process is stopped.
pub async fn run(addr: &str) -> anyhow::Result<()> {
    let listener = tokio::net::TcpListener::bind(addr).await?;
    println!("loglens listening on http://{}", listener.local_addr()?);
    axum::serve(listener, app()).await?;
    Ok(())
}
```

```mermaid
sequenceDiagram
    participant C as Client (curl)
    participant A as axum Router
    participant H as ingest handler
    participant S as AppState (Arc Mutex Vec)
    C->>A: POST /logs (JSON lines)
    A->>H: State + body String
    H->>H: parse_all(body)
    H->>S: lock, extend entries
    H-->>C: 200 {"accepted":2,"rejected":1}
    C->>A: GET /report?top=1
    A-->>C: 200 Report as JSON
```

**What to notice:**

- **Extractors:** a handler's parameters say what it needs from the request. `State(state)` gets shared state, `Query(params)` parses the query string with serde, `body: String` reads the body (the body extractor must come last). Return types like `Json<T>` and `(StatusCode, Json<T>)` become responses.
- **Shared state** is `Arc<Mutex<Vec<LogEntry>>>`: `Arc` lets every request share one vector across threads, `Mutex` makes sure only one handler changes it at a time (Section 33 explains both). Each lock is held briefly and never across an `.await`, which is the rule that keeps a standard `Mutex` safe in async code.
- `.lock().unwrap()` panics only if another thread panicked while holding the lock ("poisoning"). That's a bug, so `unwrap` is the honest choice here.
- The router is built in `app()`, separate from `run()`, so tests can drive it without opening a network port.

Run it and poke it with `curl` from a second terminal:
```bash
cargo run -- serve
```
```bash
curl -s localhost:3000/health
curl -s -X POST --data-binary @sample.jsonl localhost:3000/logs
curl -s 'localhost:3000/report?top=2'
```
```text
ok
{"accepted":7,"rejected":1}
{"total":7,"by_level":{"DEBUG":1,"INFO":3,"WARN":1,"ERROR":2},"by_service":{"api":3,...
```
(`--data-binary` keeps the newlines; plain `-d` would strip them and glue the lines together.) Stop the server with `Ctrl+C`. It binds to `127.0.0.1` by default, so only your machine can reach it; use `--addr 0.0.0.0:3000` deliberately when you mean to expose it.

> [!WARNING]
> **This server is a learning scaffold, not production-hardened.** Before exposing an ingest service on `0.0.0.0`, add authentication, bound the stored state (right now `Vec<LogEntry>` grows without limit, so repeated `POST /logs` requests can exhaust RAM), add graceful shutdown, and avoid holding a `std::sync::Mutex` across `summarize()` sorting once the log buffer grows large.

### 30. Test the Whole Thing: Integration Tests

**The problem:** Unit tests prove the pieces work. You also want proof that the **real binary** and the **real HTTP routes** behave, so a refactor can't quietly break them.

**The fix:** two integration test files (Section 24). First, `tests/cli.rs` runs the compiled binary. Cargo sets `CARGO_BIN_EXE_<name>` for integration tests, so no extra crates are needed:
```rust
use std::process::Command;

#[test]
fn analyze_prints_json_report() {
    let dir = std::env::temp_dir().join("loglens-cli-test");
    std::fs::create_dir_all(&dir).unwrap();
    let file = dir.join("one.jsonl");
    std::fs::write(
        &file,
        "{\"ts\":\"t\",\"level\":\"ERROR\",\"service\":\"api\",\"msg\":\"x\",\"latency_ms\":5}\n",
    )
    .unwrap();

    let output = Command::new(env!("CARGO_BIN_EXE_loglens"))
        .args(["analyze", "--json"])
        .arg(&file)
        .output()
        .unwrap();

    assert!(output.status.success());
    let report: serde_json::Value = serde_json::from_slice(&output.stdout).unwrap();
    assert_eq!(report["total"], 1);
    assert_eq!(report["error_rate"], 1.0);
}

#[test]
fn missing_file_fails_with_a_message() {
    let output = Command::new(env!("CARGO_BIN_EXE_loglens"))
        .args(["analyze", "does-not-exist.jsonl"])
        .output()
        .unwrap();

    assert!(!output.status.success());
    let stderr = String::from_utf8_lossy(&output.stderr);
    assert!(stderr.contains("could not read"));
}
```
Second, `tests/api.rs` sends requests straight into the router **in memory** using tower's `oneshot`, with no network port and no flakiness:
```rust
use axum::{
    body::Body,
    http::{Request, StatusCode},
};
use http_body_util::BodyExt; // for .collect()
use loglens::server::{IngestResult, app};
use tower::ServiceExt; // for .oneshot()

const SAMPLE: &str = r#"{"ts":"2026-12-01T09:00:00Z","level":"INFO","service":"api","msg":"ok","latency_ms":12}
{"ts":"2026-12-01T09:00:01Z","level":"ERROR","service":"api","msg":"boom","latency_ms":250}
this line is garbage
"#;

#[tokio::test]
async fn health_says_ok() {
    let response = app()
        .oneshot(Request::get("/health").body(Body::empty()).unwrap())
        .await
        .unwrap();
    assert_eq!(response.status(), StatusCode::OK);
    let bytes = response.into_body().collect().await.unwrap().to_bytes();
    assert_eq!(&bytes[..], b"ok");
}

#[tokio::test]
async fn ingest_then_report() {
    let app = app();

    let response = app
        .clone()
        .oneshot(Request::post("/logs").body(Body::from(SAMPLE)).unwrap())
        .await
        .unwrap();
    assert_eq!(response.status(), StatusCode::OK);
    let bytes = response.into_body().collect().await.unwrap().to_bytes();
    let result: IngestResult = serde_json::from_slice(&bytes).unwrap();
    assert_eq!(result, IngestResult { accepted: 2, rejected: 1 });

    let response = app
        .oneshot(Request::get("/report?top=1").body(Body::empty()).unwrap())
        .await
        .unwrap();
    assert_eq!(response.status(), StatusCode::OK);
    let bytes = response.into_body().collect().await.unwrap().to_bytes();
    let report: serde_json::Value = serde_json::from_slice(&bytes).unwrap();
    assert_eq!(report["total"], 2);
    assert_eq!(report["by_level"]["ERROR"], 1);
    assert_eq!(report["slowest"][0]["latency_ms"], 250);
}
```
Run everything:
```bash
cargo test
```
You should see unit tests from `entry.rs` and `stats.rs`, both integration files, and the doc test, all green.

**What to notice:** `app.clone()` shares state with the original because `AppState` holds an `Arc` (cloning an `Arc` copies the pointer, not the data), so the second request sees what the first stored. `#[tokio::test]` gives each async test its own runtime. And `serde_json::Value` lets tests poke at JSON without defining a struct for it.

### 31. Ship It: Lint, Release Build, and the Whole Picture

**The problem:** It works on your machine. Now make it clean, fast and easy to hand to someone else.

**Step 1: the pre-commit ritual** (Section 5):
```bash
cargo fmt
cargo clippy --all-targets -- -D warnings
cargo test
```
`--all-targets` lints tests too. If clippy suggests something, read the linked explanation before applying it; that's free mentoring.

**Step 2: a release build:**
```bash
cargo build --release
ls -lh target/release/loglens
./target/release/loglens analyze sample.jsonl
```
The release binary is a single native executable with no language runtime to install. On macOS and Windows, copying it to another machine with the same OS and CPU architecture usually just works. On Linux, the default target dynamically links against `glibc`, so a binary built on a newer distro can fail on an older distro or on Alpine Linux (which uses `musl`); for a fully static Linux binary, build against the `musl` target (e.g., `rustup target add x86_64-unknown-linux-musl` and `cargo build --release --target x86_64-unknown-linux-musl`). To make it smaller and a bit faster, add a release profile to `Cargo.toml`:
```toml
[profile.release]
lto = true          # link-time optimization across crates
codegen-units = 1   # slower build, better optimization
strip = true        # drop debug symbols from the binary
```

**Step 3: install it like any Rust tool:**
```bash
cargo install --path .     # copies the binary into ~/.cargo/bin
loglens --version
```

To containerize the server, a multi-stage Dockerfile builds with the official `rust` image and copies just the binary into a matching slim image (use a Debian slim runtime matching the builder's `glibc`, or compile for a `musl` target if copying into `alpine` or `scratch`; the Pro Enough Guide to VMs, Docker & Kubernetes covers the pattern).

#### The Whole Picture
| Need | Rust tool or idea | Section |
| :--- | :--- | :--- |
| Typed data from JSON | serde derives, enums with `rename_all` | 26 |
| Precise library errors | `thiserror` enum + `map_err` | 17, 26 |
| Friendly app errors | `anyhow` + `.with_context` | 17, 28 |
| Counting and sorting | `HashMap` with borrowed keys, `BTreeMap`, iterator chains | 18, 19, 27 |
| A real CLI | `clap` derive, doc comments as help | 28 |
| An HTTP API | `axum` extractors, `Json`, shared `Arc<Mutex<_>>` state | 29, 33 |
| Confidence | unit, integration, doc tests; in-memory router tests | 24, 30 |
| Shipping | `clippy`, `fmt`, `--release`, `cargo install` | 5, 31 |

> **Try It Yourself (20 mins):** Extend `loglens` with one feature end to end: a `--level warn` filter on `analyze` that only counts entries at or above a level (hint: derive `clap::ValueEnum` on `Level` and compare with `>=`, which works because `Level` derives `Ord`), plus a matching `GET /report?min_level=WARN` query parameter. Add a unit test and an API test. When `cargo clippy --all-targets -- -D warnings && cargo test` is green, you've done real Rust work.

---

## Part 6: Real-World Rust

You've built something real. This part covers the topics that come up as soon as projects grow: shared ownership, threads, async, macros, `unsafe`, performance, the wider ecosystem, and what to do when things break. Each section is a "pro enough" tour: enough to use the tool well and know where the deep end is.

### 32. Smart Pointers: `Box`, `Rc`, `RefCell`, `Arc`

**Why it matters:** Plain ownership covers most code, but some shapes don't fit "one owner": recursive types, graphs, shared caches, state touched by many threads. **Smart pointers** are structs that own data and add a capability. You met two already: `String` and `Vec`.

| Type | Adds | Typical use |
| :--- | :--- | :--- |
| `Box<T>` | Puts `T` on the heap, single owner | Recursive types, trait objects (`Box<dyn Trait>`), moving big values cheaply |
| `Rc<T>` | Shared ownership via a reference count, **one thread** | Trees and graphs where several nodes point at one child |
| `RefCell<T>` | Borrow rules checked at **runtime** instead of compile time | Mutating something behind a shared `Rc` |
| `Arc<T>` | Like `Rc`, but the count is atomic, so it's **thread-safe** | Sharing data across threads or async tasks |
| `Mutex<T>` / `RwLock<T>` | Thread-safe interior mutability (Section 33) | `Arc<Mutex<T>>` for shared, changing state |

```rust
use std::cell::RefCell;
use std::rc::Rc;

// Box: a recursive type needs a known size, so the inner list goes on the heap
#[derive(Debug)]
enum List {
    Cons(i32, Box<List>),
    Nil,
}

fn main() {
    let list = List::Cons(1, Box::new(List::Cons(2, Box::new(List::Nil))));
    println!("{list:?}");

    // Rc: two owners of one String; freed when the last one goes away
    let config = Rc::new(String::from("shared settings"));
    let also_config = Rc::clone(&config);       // bumps a counter, no deep copy
    println!("{} owners of {also_config}", Rc::strong_count(&config));

    // Rc<RefCell<T>>: shared AND mutable, checked at runtime
    let log = Rc::new(RefCell::new(Vec::new()));
    let writer = Rc::clone(&log);
    writer.borrow_mut().push("started");
    println!("{:?}", log.borrow());
}
```
`RefCell` enforces the same "many readers or one writer" rule from Section 13, but at runtime: break it (call `borrow_mut()` while a `borrow()` is alive) and the program **panics**. Use it when you know the access pattern is safe but the compiler can't see it.

```mermaid
flowchart TD
    A["Need something beyond plain ownership?"] --> B{"Shared by several owners?"}
    B -->|"No"| C{"Recursive type or dyn Trait?"}
    C -->|"Yes"| D["Box T"]
    C -->|"No"| E["Plain value or reference"]
    B -->|"Yes"| F{"Across threads?"}
    F -->|"No"| G["Rc T, add RefCell to mutate"]
    F -->|"Yes"| H["Arc T, add Mutex or RwLock to mutate"]
```

> [!CAUTION]
> **`Rc` cycles leak.** If two `Rc`s point at each other, their counts never reach zero and the memory is never freed. For parent links in trees, use `Weak<T>` (from `Rc::downgrade`), which doesn't keep the value alive.

> **Try It Yourself (3 mins):** Run the example, then add `let _b1 = log.borrow(); let _b2 = log.borrow_mut();` at the end and read the runtime panic. That's `RefCell` enforcing borrow rules at runtime.

---

### 33. Fearless Concurrency: Threads, Channels, `Arc<Mutex>`, `Send`/`Sync`, rayon

**Why it matters:** Multithreaded bugs (data races, use-after-free across threads) are some of the nastiest in software because they're intermittent. Rust's ownership rules extend to threads, so **data races are compile errors.** The community calls this "fearless concurrency," and it's earned.

#### Threads
```rust
use std::thread;

fn main() {
    let handles: Vec<_> = (1..=4)
        .map(|i| thread::spawn(move || i * i))
        .collect();
    let squares: Vec<i32> = handles.into_iter().map(|h| h.join().unwrap()).collect();
    println!("{squares:?}");   // [1, 4, 9, 16]

    // Scoped threads can borrow local data, because they're guaranteed to finish first
    let data = vec![1, 2, 3, 4];
    let (left, right) = data.split_at(2);
    thread::scope(|s| {
        s.spawn(|| println!("left: {left:?}"));
        s.spawn(|| println!("right: {right:?}"));
    });
}
```
`thread::spawn` needs `move` and owned data (the `'static` bound from Section 16) because the thread might outlive the function that started it. `thread::scope` lifts that restriction for threads that end inside the scope.

#### Channels: Share by Communicating
```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();
    for id in 0..3 {
        let tx = tx.clone();
        thread::spawn(move || {
            tx.send(format!("worker {id} done")).unwrap();
        });
    }
    drop(tx);                    // close our copy so the loop below can end
    for msg in rx {
        println!("{msg}");
    }
}
```
`mpsc` means **multi-producer, single-consumer**. Sending moves the value into the channel, so the sender can't touch it afterward: no sharing, no race.

#### Shared State: `Arc<Mutex<T>>`
```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = Vec::new();
    for _ in 0..8 {
        let counter = Arc::clone(&counter);
        handles.push(thread::spawn(move || {
            for _ in 0..1000 {
                *counter.lock().unwrap() += 1;
            }
        }));
    }
    for h in handles {
        h.join().unwrap();
    }
    println!("{}", *counter.lock().unwrap());   // always 8000
}
```
The data lives *inside* the `Mutex`, so you physically can't touch it without locking. The lock releases automatically when the guard is dropped (Section 12). For read-heavy data, `RwLock` allows many readers at once; for simple counters, `std::sync::atomic::AtomicU64` skips the lock entirely.

#### `Send` and `Sync`: The Secret Sauce
Two marker traits the compiler implements automatically:

- **`Send`:** safe to *move* to another thread. Most types are; `Rc` is not (its counter isn't atomic).
- **`Sync`:** safe to *share* `&T` between threads. `Mutex<T>` is; `RefCell<T>` is not.

Try to send an `Rc` into `thread::spawn` and you get `` `Rc<String>` cannot be sent between threads safely `` at compile time. Swap it for `Arc` and it compiles. That's the whole trick: thread safety is a type property, checked like any other.

#### rayon: Parallelism in One Word
For CPU-heavy work on collections, **rayon** turns `iter()` into `par_iter()` and spreads the work across all cores:
```rust
use rayon::prelude::*;

fn main() {
    let total: u64 = (1..=10_000_000u64)
        .into_par_iter()
        .filter(|n| n % 3 == 0)
        .map(|n| n * 2)
        .sum();
    println!("{total}");
}
```
(`cargo add rayon` first.) Because closures passed to rayon must be `Send`/`Sync`, the compiler guarantees this parallel version has no data races.

> [!WARNING]
> **Data-race-free does not mean bug-free.** Safe Rust rules out *data races* (unsynchronized concurrent memory access), not **deadlocks** or **logic race conditions**. Two threads locking `Mutex` A then B in opposite orders—or one thread locking the same `Mutex` twice before dropping the first guard—will still hang forever, and checking a value under one lock then acting under a second lock can still race. Keep lock scopes short and always acquire multiple locks in a consistent order.

> **Try It Yourself (4 mins):** In the `Arc<Mutex>` example, replace `Arc` with `std::rc::Rc` and read the error. Then remove the `Mutex` (use `Arc<i32>` and try `*counter += 1`) and read that error too. Both mistakes would be silent races in C.

---

### 34. Async Rust with tokio

**Why it matters:** A web server might hold 10,000 connections that spend most of their time *waiting* for the network. One OS thread per connection wastes memory. **Async** lets one thread juggle thousands of waiting tasks. It's how axum, reqwest and most Rust network code work.

#### The Model
- An `async fn` returns a **future**: a value representing work that hasn't finished yet. Calling it does **nothing** until it's awaited. Futures are lazy.
- `.await` pauses the current task until the future is ready, letting the thread run other tasks meanwhile.
- Rust's standard library defines `Future` but ships **no runtime** to run them. You pick one; **tokio** is the de facto standard. (Others exist, like `smol` and Embassy for embedded.)

Think of a restaurant: threads are waiters, tasks are tables. A waiter doesn't stand at one table while the kitchen cooks; they take another order and come back when the food's ready. `.await` is "I'll come back when it's ready."

```rust
use std::time::Duration;
use tokio::time::sleep;

async fn fetch(id: u64) -> String {
    sleep(Duration::from_millis(100 * id)).await;   // pretend network call
    format!("result {id}")
}

#[tokio::main]
async fn main() {
    // Run two futures concurrently on this task: ~200 ms total, not 300
    let (a, b) = tokio::join!(fetch(1), fetch(2));
    println!("{a}, {b}");

    // Spawn an independent task (like a lightweight thread)
    let handle = tokio::spawn(fetch(3));
    println!("{}", handle.await.unwrap());
}
```
`#[tokio::main]` is a macro that builds a runtime and runs your async `main` on it. That's exactly what `loglens`'s `serve` did by hand in Section 28.

A real HTTP call with **reqwest** looks the same: `let body = reqwest::get("https://example.com").await?.text().await?;`.

#### The Rules That Bite
1. **Don't block the runtime.** `std::thread::sleep`, heavy CPU loops, or blocking file and database calls inside async code freeze every task on that thread. Use `tokio::time::sleep`, async libraries, or move blocking work to `tokio::task::spawn_blocking`.
2. **Don't hold a `std::sync::Mutex` guard across `.await`.** Lock, do the work, drop the guard, then await (like `loglens` does). If you truly must hold a lock across an await, use `tokio::sync::Mutex`.
3. **"Future cannot be sent between threads safely"** means something non-`Send` (often an `Rc` or a `MutexGuard`) is alive across an `.await` in a spawned task. Shrink its scope or switch to `Arc`.

#### When *Not* to Use Async
Async adds complexity: colored functions (async can call sync easily, but not the reverse), bigger compile times, and harder stack traces. Skip it for CLIs, batch jobs, and CPU-bound work; plain code plus threads or rayon is simpler and often faster. Use async when you have **lots of concurrent I/O**: servers, crawlers, chat, proxies. `loglens` uses it only for the server, which is exactly the right split.

> **Try It Yourself (4 mins):** Run the `fetch` example and time it (`time cargo run --release`). Then replace `tokio::join!` with two sequential awaits (`let a = fetch(1).await; let b = fetch(2).await;`) and see it take longer. Finally swap `tokio::time::sleep(...).await` for `std::thread::sleep(...)` inside `fetch` and notice concurrency disappears.

---

### 35. Macros: Using Them, `macro_rules!` Basics, and Derive

**Why it matters:** Macros are code that writes code at compile time. You've used them since line one (`println!`, `vec!`, `#[derive]`). You rarely need to write one, but knowing how they work removes the mystery.

#### Why `println!` Is a Macro
A function has a fixed number of typed arguments. `println!("{a} and {}", b)` takes any number of arguments and checks the format string **at compile time**: a missing argument is a compile error, not a runtime surprise. Only a macro can do that. The `!` tells you a macro is being called.

#### Two Kinds of Macros
| Kind | Looks like | Written with | Examples |
| :--- | :--- | :--- | :--- |
| **Declarative** | `name!(...)` | `macro_rules!` pattern matching | `vec!`, `println!`, `assert_eq!` |
| **Procedural** | `#[derive(X)]`, `#[attr]`, `name!(...)` | A separate crate of Rust code that transforms tokens | `#[derive(Serialize)]`, `#[tokio::main]`, `#[test]`-like attributes |

#### Writing a `macro_rules!` Macro
```rust
macro_rules! square_all {
    ($($x:expr),* $(,)?) => {
        vec![$({ let v = $x; v * v }),*]
    };
}

fn main() {
    let v = square_all![1, 2, 3];
    println!("{v:?}");                // [1, 4, 9]
}
```
Read the pattern like a regex for code: `$x:expr` captures an expression, `$(...),*` repeats with commas between, `$(,)?` allows an optional trailing comma. The right side is the code to generate, with the same repetition syntax. Binding `let v = $x` inside a block ensures each argument is evaluated **once** (writing `$x * $x` directly would evaluate a function call like `next()` twice and multiply two different values!). Other fragment types include `ident`, `ty`, `tt` (any token tree) and `literal`.

#### Derive Macros
`#[derive(Debug, Serialize)]` runs a **procedural macro** that reads your struct's definition and generates an `impl` block. Writing your own derive uses the `syn` and `quote` crates and is a weekend project for later. To see what any macro expands to, install `cargo-expand` (`cargo install cargo-expand`) and run `cargo expand`.

> [!TIP]
> **Reach for a function or generic first.** Macros are harder to read, debug and document. Write one when you need something functions can't do: variable argument counts, generating many similar `impl` blocks, or compile-time checks.

---

### 36. Unsafe Rust and FFI with C

**Why it matters:** At the bottom of every safe abstraction (`Vec`, `Mutex`, the file system) is code the compiler can't verify: raw memory, hardware, and C libraries. `unsafe` is how Rust lets you write that code in small, clearly marked boxes, so the rest of your program stays safe.

#### What `unsafe` Actually Permits
`unsafe` does **not** turn off the borrow checker or type checking. Inside an `unsafe` block you get exactly these extra abilities:

1. Dereference a **raw pointer** (`*const T`, `*mut T`).
2. Call an `unsafe` function (including foreign C functions).
3. Read or write a mutable `static` variable.
4. Implement an `unsafe` trait (like `Send` for a type the compiler can't prove is safe).
5. Access fields of a `union`.

That's it. By writing `unsafe`, you're promising the compiler you've upheld the rules it can't check (the pointer is valid, aligned, and not aliased mutably). If you're wrong, you get **undefined behavior**, just like in C.
```rust
fn main() {
    let x = 42;
    let p = &x as *const i32;    // creating a raw pointer is safe
    let y = unsafe { *p };       // dereferencing it is not
    println!("{y}");
}
```
The idiom is to wrap unsafe code in a **safe API** that makes misuse impossible, and to document every block with a `// SAFETY:` comment explaining why it's sound. Clippy can require those comments (`clippy::undocumented_unsafe_blocks`).

#### Calling C from Rust
```rust
use std::ffi::{CString, c_char, c_double};

unsafe extern "C" {
    safe fn fabs(x: c_double) -> c_double;   // defined for every f64 (even NaN/Inf): truly safe
    fn strlen(s: *const c_char) -> usize;    // this one needs a valid C string: stays unsafe
}

fn main() {
    println!("{}", fabs(-7.5));              // 7.5, no unsafe block needed
    let text = CString::new("hello").unwrap();   // adds the trailing NUL byte C expects
    // SAFETY: `text` is a valid NUL-terminated string that outlives the call.
    let n = unsafe { strlen(text.as_ptr()) };
    println!("{n}");                         // 5
}
```
In the 2024 edition, `extern` blocks must be written `unsafe extern` (declaring a foreign function is itself a promise), and individual items can be marked `safe` **only** when every possible input is defined in C—for example, C's `abs(c_int)` looks harmless, but `abs(c_int::MIN)` is signed-overflow undefined behavior in C, so marking it `safe` would be unsound. `CString` and `CStr` convert between Rust strings and C's NUL-terminated ones.

For real C libraries you won't hand-write declarations: **`bindgen`** generates them from a C header, and the **`cc`** crate compiles C source files as part of `cargo build` via a `build.rs` script.

#### Calling Rust from C
```rust
#[unsafe(no_mangle)]
pub extern "C" fn add(a: i32, b: i32) -> i32 {
    a + b
}
```
Set `crate-type = ["cdylib"]` (shared library) or `["staticlib"]` under `[lib]` in `Cargo.toml`, and **`cbindgen`** can write the matching C header. This is how teams replace one risky C module at a time with Rust, which is how Rust gets into big existing codebases like Android and Windows. (The Pro Enough Guide to C covers the C side.)

> [!WARNING]
> **Test your unsafe code with Miri.** Miri is an interpreter that detects undefined behavior (out-of-bounds access, use-after-free, invalid aliasing) at runtime: `rustup +nightly component add miri` then `cargo +nightly miri test`. If your crate has any `unsafe`, run it.

---

### 37. Performance: Release Builds, Profiling, Avoiding Clones

**Why it matters:** Rust is fast by default, but "fast language" doesn't mean "fast program." The good news: a handful of habits cover most real-world wins, and the tools to find the rest are excellent.

#### The Checklist, In Order
1. **Measure in release mode.** `cargo run --release`. Debug builds can be 10–50x slower for tight loops. Never benchmark a debug build.
2. **Measure before optimizing.** For a CLI, **`hyperfine`** compares commands: `hyperfine './target/release/loglens analyze big.jsonl'`. For functions, **`criterion`** (or the newer **`divan`**) gives statistically sound microbenchmarks under `cargo bench`.
3. **Profile to find the hot spot.** **`samply`** (`cargo install --locked samply`, then `samply record ./target/profiling/app`) opens a Firefox Profiler view and works on Linux, macOS and Windows. **`cargo flamegraph`** draws a flame graph. On macOS, Instruments works too. To keep function names without editing `[profile.release]`—and without letting Section 31's `strip = true` strip your debug symbols back out—add a custom profile to `Cargo.toml` and build with `cargo build --profile profiling`:

   ```toml
   [profile.profiling]
   inherits = "release"
   debug = true
   strip = false
   ```
4. **Then fix the usual suspects:**

| Smell | Faster version |
| :--- | :--- |
| `.clone()` to dodge the borrow checker in a hot loop | Borrow (`&T`, `&str`, `&[T]`) |
| `fn f(s: String)` that only reads | `fn f(s: &str)` |
| `Vec::new()` then pushing a known number of items | `Vec::with_capacity(n)` |
| Building strings with repeated `+` and `format!` | One `String::with_capacity` plus `push_str` / `write!` |
| `println!` in a loop of 100k lines | Lock stdout once and wrap it in a `BufWriter` |
| Reading a big file line by line with no buffer | `BufReader::new(file).lines()` |
| `collect()` into a `Vec` just to iterate again | Keep the iterator chain going |
| `HashMap` with tiny integer keys in a hot path | A faster hasher (e.g. `rustc-hash`'s `FxHashMap`) for trusted input |

The buffered output fix in code:
```rust
use std::io::{self, BufWriter, Write};

fn main() -> io::Result<()> {
    let stdout = io::stdout();
    let mut out = BufWriter::new(stdout.lock());
    for i in 0..100_000 {
        writeln!(out, "line {i}")?;
    }
    out.flush()
}
```

5. **Go parallel** with rayon (Section 33) when the work is CPU-bound and splits naturally.

> [!NOTE]
> **`.clone()` is not evil.** Cloning a small `String` once at startup costs nothing you'd ever measure. Avoid clones in loops and on big data; elsewhere, clarity wins. Profilers, not guesses, decide what's slow.

---

### 38. The Ecosystem Tour (Plus WebAssembly and Embedded)

**Why it matters:** Rust's standard library is deliberately small. Real projects lean on a set of well-known crates that the community has largely converged on. Knowing the names saves you hours of searching.

| Job | Crate(s) | One-liner |
| :--- | :--- | :--- |
| Serialization | `serde`, `serde_json`, `toml` | Derive once, read and write JSON, TOML, YAML and more |
| CLI arguments | `clap` | Derive a full parser with help, subcommands, validation |
| Async runtime | `tokio` | Tasks, timers, TCP, channels; the default choice |
| HTTP client | `reqwest` | Simple async (or blocking) HTTP with JSON support |
| Web framework | `axum` (also `actix-web`) | Routers, extractors, middleware via `tower` |
| SQL | `sqlx` (also `diesel`, `sea-orm`) | Async SQL; `sqlx::query!` checks queries against a real database at compile time |
| Logging and tracing | `tracing`, `tracing-subscriber` | Structured, async-aware logs and spans |
| Errors | `thiserror`, `anyhow` | Library and app errors (Section 17) |
| Parallelism | `rayon` | `par_iter()` |
| Dates and times | `jiff`, `chrono` | Time zones and arithmetic done right |
| Regex | `regex` | Fast, safe regular expressions |
| Randomness, IDs | `rand`, `uuid` | Random numbers and UUIDs |
| Testing helpers | `insta`, `proptest`, `criterion` | Snapshots, property tests, benchmarks |

Structured logging with **tracing** is worth adopting early (`cargo add tracing tracing-subscriber`):
```rust
use tracing::{info, warn};

fn main() {
    tracing_subscriber::fmt::init();
    info!(port = 3000, "server starting");
    warn!(disk_free_pct = 4, "disk almost full");
}
```
Fields like `port = 3000` stay machine-readable, so log tools (or `loglens`!) can filter on them.

Finding crates: search **crates.io**, read the docs on **docs.rs**, and check **lib.rs** and **blessed.rs** for curated "what do people actually use" lists. Before depending on a crate, glance at recent releases, download counts and open issues. `cargo audit` (from RustSec) checks your `Cargo.lock` against known vulnerabilities; the Pro Enough Guide to DevSecOps covers supply-chain hygiene.

#### WebAssembly in Brief
**WebAssembly (Wasm)** is a portable bytecode that runs in browsers and in standalone runtimes. Rust is one of the best languages for it because it has no GC to ship along.
```bash
rustup target add wasm32-unknown-unknown   # for browsers
rustup target add wasm32-wasip2            # for WASI runtimes like Wasmtime
```
**`wasm-bindgen`** generates the glue between Rust and JavaScript. Full-stack frameworks such as **Leptos**, **Dioxus** and **Yew** let you write web front ends in Rust, and tools like **Trunk** bundle them. On the server side, WASI components let you run sandboxed Rust plugins. (The Pro Enough Guide to JavaScript covers the browser side.)

#### Embedded in Brief
Rust runs on microcontrollers with no operating system. You write `#![no_std]` to drop the standard library (keeping `core`, and optionally `alloc`), use a **HAL** (hardware abstraction layer) crate built on the **`embedded-hal`** traits, and flash with **`probe-rs`**. **Embassy** brings async/await to microcontrollers, which is a natural fit for "wait for a button or a timer." Popular starting boards include the Raspberry Pi Pico family, ESP32 chips (Espressif supports Rust officially), and STM32 boards. The free *Embedded Rust Book* and *Discovery* book are the place to start.

---

### 39. Something Broke, Now What? The Rust Troubleshooting Playbook

When `cargo build` turns red, don't start randomly adding `&`, `clone()` and `'a` until it compiles. Walk this loop:

1. **Read the first error, not the last.** Later errors are often consequences of the first. Run `cargo check 2>&1 | head -40` to focus.
2. **Read every label and the `help:` line.** The compiler tells a story: where a value was moved, borrowed, or expected. The fix is often printed verbatim.
3. **Look up the code.** `rustc --explain E0502` gives a full explanation with examples.
4. **Hover in your editor.** rust-analyzer shows what type each thing actually is. Half of all confusing errors are "this isn't the type I thought it was."
5. **Shrink it.** Reproduce the problem in a 15-line Rust Playground snippet. Often you'll find the bug while shrinking; if not, it's the perfect thing to paste into a forum, the Rust Discord, or an AI assistant.

#### Borrow Checker Fights and Their Idiomatic Fixes
| Error you see | What's really happening | Fix |
| :--- | :--- | :--- |
| E0382 *use of moved value* | You gave it away (assignment, function call, `for x in v`) | Pass `&v`, iterate `&v`, or `.clone()` deliberately |
| E0502 *cannot borrow as mutable because it is also borrowed as immutable* | A reader is still alive while you write | Finish reading first; copy the value out; split into two steps |
| E0499 *cannot borrow as mutable more than once* | Two writers at once | End the first borrow; `split_at_mut`; borrow fields separately |
| E0507 *cannot move out of ... which is behind a shared reference* | Taking ownership from something you only borrowed | Return `&T`, `.clone()`, or `std::mem::take` with `&mut` |
| Self-referential struct won't compile | A struct pointing into itself | Store indexes or owned data; restructure |

#### Lifetime Errors
| Error | Fix |
| :--- | :--- |
| E0106 *missing lifetime specifier* | Return an owned value, or add `<'a>` linking the output to the right input (Section 16) |
| E0597 *does not live long enough* | Move the owner to an outer scope, or store an owned value |
| E0515 *cannot return reference to local variable* | Return the owned value (`String`, `Vec`) instead |
| *borrowed data escapes outside of closure/function* or `'static` required by `thread::spawn` | `move` owned data in; use `Arc`; or `thread::scope` |

#### Trait-Bound Errors
| Error | Meaning | Fix |
| :--- | :--- | :--- |
| E0277 *`X` doesn't implement `Debug`* (or `Display`) | You printed something that can't be printed that way | `#[derive(Debug)]` or `impl Display` |
| E0277 *the trait bound `T: Trait` is not satisfied* | A generic needs a capability your type lacks | Implement/derive the trait, or add the bound to your own generic (`T: Clone`) |
| E0277 *`?` couldn't convert the error to `X`* | No `From` conversion between error types | `map_err`, `#[from]` in thiserror, or use `anyhow::Result` |
| *future cannot be sent between threads safely* | Something non-`Send` lives across an `.await` | Drop it before the await; `Rc` to `Arc`; `tokio::sync::Mutex` |
| E0599 *no method named `x` found* | Trait not in scope, or wrong type | `use` the trait (e.g. `use std::io::Write;`); check the type by hovering |
| Two versions of the same crate (*expected `serde::X`, found a different `serde::X`*) | Dependencies pulled in incompatible versions | `cargo tree -d` to find duplicates; align versions |

#### Slow Compiles
| Symptom | Fix |
| :--- | :--- |
| Waiting on full builds while editing | Use `cargo check` (and rust-analyzer) for the inner loop |
| Don't know what's slow | `cargo build --timings` writes an HTML report of every crate |
| Huge dependency tree | Disable default features you don't use (`default-features = false`); `cargo tree` to audit |
| One giant crate rebuilds every time | Split into a workspace so unchanged crates stay cached |
| Linking takes forever | Recent Rust uses the fast `lld` linker by default on x86-64 Linux; elsewhere try `lld` or `mold` |
| `target/` eating your disk | `cargo clean` (it's safe; it's all rebuildable) |

> [!CAUTION]
> **The golden rule for advice from the internet or an AI: never paste code you can't explain.** Suggestions to sprinkle `unsafe`, `'static`, `Box::leak` or `.unwrap()` everywhere usually make the error go away by hiding the real problem. If a fix adds `unsafe`, stop and understand why first. AI assistants are excellent Rust tutors, especially for explaining compiler errors, but they can be confidently wrong, and the compiler is the one that's always right.

---

## Appendix A: The "Pro Enough" Rust Cheat Sheet

Grouped by job. The section number tells you where the full story lives.

### Toolchain & Cargo
| Task | Command | Notes |
| :--- | :--- | :--- |
| New binary / library | `cargo new app` / `cargo new --lib lib` | Section 3 |
| Fast type-check | `cargo check` | Use constantly |
| Build / run | `cargo build` / `cargo run -- args` | Debug profile |
| Optimized | `cargo build --release` | `target/release/` |
| Add a dependency | `cargo add serde --features derive` | `--dev` for tests only |
| Test | `cargo test` / `cargo test name` | `-- --nocapture` shows prints |
| Format / lint | `cargo fmt` / `cargo clippy -- -D warnings` | Section 5 |
| Docs | `cargo doc --open` / `rustup doc --std` | Offline docs |
| Dependency tree | `cargo tree` / `cargo tree -d` | `-d` shows duplicates |
| Install a CLI tool | `cargo install ripgrep` | Into `~/.cargo/bin` |
| Explain an error | `rustc --explain E0502` | Section 39 |

### Ownership & Borrowing
| You want to | Write | Notes |
| :--- | :--- | :--- |
| Read without taking | `fn f(x: &T)` / `f(&x)` | Shared borrow |
| Change without taking | `fn f(x: &mut T)` / `f(&mut x)` | Exclusive borrow |
| Take ownership | `fn f(x: T)` | Caller can't use `x` after |
| Explicit copy | `x.clone()` | Can be expensive |
| String parameter | `&str` | Accepts `&String` too |
| List parameter | `&[T]` | Accepts `&Vec<T>`, arrays |

### Types, Errors & Patterns
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| Maybe a value | `Option<T>`: `Some(x)` / `None` | Section 11 |
| Maybe an error | `Result<T, E>`: `Ok(x)` / `Err(e)` | Section 11 |
| Propagate error | `let x = thing()?;` | Converts via `From` |
| Fallback | `.unwrap_or(d)`, `.unwrap_or_default()` | |
| Library error type | `#[derive(thiserror::Error)] enum` | Section 17 |
| App error type | `anyhow::Result<T>` + `.context("...")` | Section 17 |
| Match one case | `if let Some(x) = opt { }` | |
| Bind or bail | `let Some(x) = opt else { return; };` | Section 10 |
| Derive basics | `#[derive(Debug, Clone, PartialEq)]` | Section 9 |
| Convert numbers | `u32::from(x)`, `u8::try_from(y)?` | Avoid `as` truncation |

### Collections & Iterators
| Task | Code | Notes |
| :--- | :--- | :--- |
| New list | `vec![1, 2, 3]` / `Vec::with_capacity(n)` | |
| Safe index | `v.get(i)` | Returns `Option` |
| Count things | `*map.entry(k).or_insert(0) += 1;` | Entry API |
| Sorted map | `BTreeMap` | Stable output |
| Transform | `.iter().map(...).collect::<Vec<_>>()` | Turbofish |
| Filter | `.filter(\|x\| ...)` / `.filter_map(...)` | |
| Aggregate | `.sum()`, `.count()`, `.max()`, `.fold(...)` | |
| Results into one | `.collect::<Result<Vec<_>, _>>()` | Stops at first error |
| Index plus item | `.iter().enumerate()` | |

### Traits, Generics & Modules
| Task | Syntax | Notes |
| :--- | :--- | :--- |
| Generic with bound | `fn f(x: impl Display)` | Static dispatch |
| Mixed types | `Vec<Box<dyn Trait>>` | Dynamic dispatch |
| Module / visibility | `mod name;` / `pub(crate)` | Private by default |

### Concurrency & Async
| Task | Code | Notes |
| :--- | :--- | :--- |
| Spawn a thread | `thread::spawn(move \|\| ...)` | Needs owned data |
| Borrowing threads | `thread::scope(\|s\| { s.spawn(...); })` | |
| Channel | `let (tx, rx) = mpsc::channel();` | Drop `tx` to end `rx` loop |
| Shared mutable state | `Arc<Mutex<T>>` | `.lock().unwrap()` |
| Parallel iterator | `.par_iter()` (rayon) | |
| Async main | `#[tokio::main] async fn main()` | |
| Run concurrently | `tokio::join!(a, b)` / `tokio::spawn(f)` | |
| Blocking work in async | `tokio::task::spawn_blocking(...)` | |

---

## Appendix B: The "Pro Enough" Glossary

Every term, acronym and tool mentioned in this guide, in plain English.

### A
- **actix-web:** A mature, fast Rust web framework; an alternative to axum.
- **`alloc`:** The part of the standard library that needs a heap allocator (`Vec`, `String`, `Box`) but not an OS; usable in `no_std` code.
- **`anyhow`:** A crate providing one easy error type for applications, with `.context()` for readable error chains.
- **`Arc` (Atomically Reference Counted):** A thread-safe shared-ownership pointer.
- **Associated function:** A function in an `impl` block without `self`, called as `Type::name()`; `new` is the usual constructor.
- **async / await:** Syntax for writing code that waits on I/O without blocking a thread; `async fn` returns a future and `.await` waits for it.
- **Atomic types (`AtomicU64` etc.):** Integers that threads can update safely without a lock.
- **Auto-referencing:** The compiler adding `&` or `&mut` for you when you call a method.
- **axum:** A web framework built on tokio and tower.

### B
- **Binary crate:** A crate with a `main` function that compiles to an executable.
- **`BinaryHeap`:** A priority-queue collection that always yields the largest item next.
- **`bindgen`:** A tool that generates Rust declarations from C headers.
- **Borrow / borrowing:** Using a value through a reference without taking ownership.
- **Borrow checker:** The part of the compiler that enforces ownership and borrowing rules.
- **`Box`:** A pointer that owns a value on the heap.
- **`BTreeMap` / `BTreeSet`:** Sorted map and set collections.
- **`BufReader` / `BufWriter`:** Wrappers that batch reads or writes for speed.
- **`build.rs` (build script):** A Rust file Cargo runs before compiling your crate, e.g. to compile C code.

### C
- **`cargo audit` / RustSec:** A tool and advisory database for known vulnerabilities in crates.
- **`cargo-expand`:** A tool that shows the code macros expand to.
- **`Cargo.lock`:** The file recording the exact dependency versions chosen.
- **`cargo-nextest`:** A faster alternative test runner.
- **Cargo:** Rust's build tool and package manager.
- **`Cargo.toml`:** A package's manifest: name, edition, dependencies, profiles.
- **`cbindgen`:** A tool that generates C headers for Rust functions.
- **`cc` crate:** Compiles C/C++ code from a `build.rs` script.
- **cdylib / staticlib:** Crate types that build a C-compatible shared or static library.
- **`clap`:** The standard command-line argument parsing crate.
- **Clippy:** The official Rust linter.
- **`Clone`:** A trait providing explicit (possibly deep) copies via `.clone()`.
- **Closure:** An inline anonymous function that can capture variables from its environment.
- **CodeLLDB:** A VS Code extension for debugging Rust with breakpoints.
- **`Copy`:** A trait for small types that are duplicated by simple bit copy instead of moved.
- **`core`:** The dependency-free foundation of the standard library, available everywhere including `no_std`.
- **Crate:** A Rust compilation unit (a library or a binary); also what packages on crates.io are called.
- **crates.io:** The public registry of Rust packages.
- **`criterion` / `divan`:** Benchmarking crates.
- **`CString` / `CStr`:** Owned and borrowed NUL-terminated strings for talking to C.

### D
- **Data race:** Two threads accessing the same memory at once, at least one writing, without synchronization; impossible in safe Rust.
- **Deref coercion:** Automatic conversion like `&String` to `&str` or `&Vec<T>` to `&[T]` when calling functions.
- **Derive:** `#[derive(...)]`, which asks a macro to generate trait implementations.
- **Diesel / SeaORM:** Rust database libraries (an ORM and query builder); alternatives to sqlx.
- **Dioxus / Leptos / Yew:** Frameworks for building web (and, for Dioxus, desktop/mobile) front ends in Rust.
- **docs.rs:** The site that hosts documentation for every published crate.
- **Doc test:** A code example in a `///` doc comment that `cargo test` compiles and runs.
- **`Drop`:** The trait whose `drop` method runs when a value goes out of scope.
- **Dynamic dispatch:** Choosing which method to call at runtime via a vtable (`dyn Trait`).

### E
- **Edition:** A set of language rules (2015, 2018, 2021, 2024) chosen per crate; crates of different editions interoperate.
- **Elision (lifetime elision):** Rules that let the compiler infer lifetimes so you don't write them.
- **Embassy:** An async framework for embedded Rust.
- **`embedded-hal`:** Traits that let drivers work across different microcontrollers.
- **Entry API:** `map.entry(key)` methods for insert-or-update in one lookup.
- **Enum:** A type that is exactly one of several variants, each optionally holding data.
- **Expression:** Code that produces a value; most Rust constructs, including blocks and `if`, are expressions.

### F
- **Fat pointer:** A pointer plus extra data: a length (slices) or a vtable pointer (trait objects).
- **FFI (Foreign Function Interface):** Calling between Rust and other languages, usually C.
- **Firecracker:** AWS's Rust micro-VM monitor that runs Lambda and Fargate workloads.
- **`Fn` / `FnMut` / `FnOnce`:** Traits describing how a closure uses what it captured.
- **Future:** A value representing an async computation that hasn't finished.

### G
- **Garbage collector (GC):** A runtime system that finds and frees unused memory; Rust doesn't have one.
- **Generics:** Code written once for many types, using type parameters like `T`.

### H
- **HAL (Hardware Abstraction Layer):** A crate giving safe access to a specific chip's peripherals.
- **`HashMap` / `HashSet`:** Hash-based map and set collections with unspecified order.
- **Heap:** Memory for data whose size or lifetime isn't fixed at compile time.
- **`http-body-util`:** A helper crate for reading HTTP bodies, used in `loglens`'s tests.
- **`hyperfine`:** A command-line benchmarking tool.

### I
- **`if let` / `let else`:** Pattern-matching shortcuts for handling one case, or binding a value and bailing out otherwise.
- **`impl` block:** Where you define methods for a type or implement a trait for it.
- **`impl Trait`:** "Some type that implements this trait," in argument or return position.
- **`insta`:** A snapshot-testing crate.
- **Integration test:** A test in `tests/` that uses only a crate's public API.
- **Interior mutability:** Changing data through a shared reference, made safe by `RefCell`, `Mutex` and friends.
- **Iterator:** Anything with a `next()` method yielding items; the basis of `for` loops and adapter chains.

### J
- **JSON Lines (JSONL):** A text format with one JSON object per line, common for logs.
- **`jiff` / `chrono`:** Date and time crates.

### L
- **Library crate:** A crate (`lib.rs`) meant to be used by other code.
- **Lifetime:** The span during which a reference is valid; written `'a`.
- **Linker:** The tool that combines compiled code into a final executable (`lld`, `mold`, system linkers).
- **LLVM:** The compiler backend Rust uses to generate optimized machine code.
- **LSP (Language Server Protocol):** The standard way editors talk to language tools like rust-analyzer.
- **LTO (Link-Time Optimization):** Optimizing across crate boundaries at link time.

### M
- **Macro:** Code that generates code at compile time; declarative (`macro_rules!`) or procedural.
- **`matches!`:** A macro that returns `true` if a value matches a pattern.
- **Memory safety:** Freedom from bugs like use-after-free, double free and out-of-bounds access.
- **Microcontroller boards (Raspberry Pi Pico, ESP32, STM32):** Small chips/boards popular for embedded Rust.
- **Miri:** An interpreter that detects undefined behavior in Rust code, especially `unsafe` code.
- **Module:** A namespace inside a crate, declared with `mod`.
- **Monomorphization:** Generating a specialized copy of generic code for each concrete type used.
- **Move:** Transferring ownership of a value; the old binding becomes unusable.
- **Mozilla:** The nonprofit behind Firefox that sponsored Rust's early development.
- **`mpsc`:** Multi-producer, single-consumer channel in the standard library.
- **`Mutex`:** A lock that guarantees only one thread accesses the data inside at a time.
- **Mutex poisoning:** A `Mutex` marked broken because a thread panicked while holding it; `lock()` then returns an error.

### N
- **Newtype:** A tuple struct wrapping one value to give it a distinct type (`struct UserId(u64)`).
- **Nightly:** The daily Rust build with unstable features.
- **NLL (Non-Lexical Lifetimes):** Borrows end at their last use, not the end of the block.
- **`no_std`:** Code that doesn't use the standard library, for embedded and kernels.

### O
- **Object safety (dyn compatibility):** Whether a trait can be used as `dyn Trait`.
- **`Option`:** The enum for "a value or nothing" (`Some` / `None`); Rust's replacement for null.
- **Orphan rule:** You may implement a trait for a type only if your crate defines the trait or the type.
- **Ownership:** Rust's system where every value has one owner responsible for freeing it.

### P
- **Package:** A `Cargo.toml` plus the crates it builds.
- **Panic:** An unrecoverable error that unwinds the thread; for bugs, not expected failures.
- **Pattern matching:** Checking a value's shape and binding its parts, with `match`, `if let` and `let else`.
- **Pingora:** Cloudflare's Rust HTTP proxy framework.
- **`probe-rs`:** A tool for flashing and debugging microcontrollers.
- **Procedural macro:** A macro written as Rust code that transforms token streams (derives, attributes).
- **`proptest`:** A property-based testing crate.

### Q
- **Question mark operator (`?`):** Returns early with the error (or `None`) if a `Result`/`Option` failed; otherwise unwraps the value.

### R
- **RAII (Resource Acquisition Is Initialization):** Tying cleanup to a value's lifetime, which Rust does via `Drop`.
- **Raw pointer:** `*const T` / `*mut T`; unchecked pointers usable only in `unsafe`.
- **Raw string:** A literal like `r#"..."#` with no escape processing.
- **rayon:** A data-parallelism crate (`par_iter`).
- **`Rc` (Reference Counted):** A single-threaded shared-ownership pointer.
- **`RefCell`:** Interior mutability with borrow rules checked at runtime.
- **Reference:** A borrowed pointer, `&T` (shared) or `&mut T` (exclusive).
- **`regex` / `rand` / `uuid`:** Crates for regular expressions, random numbers and unique IDs.
- **reqwest:** A popular HTTP client crate.
- **`Result`:** The enum for success or failure (`Ok` / `Err`).
- **ripgrep / fd / bat / uv / ruff:** Popular developer tools written in Rust (search, find, file viewer, Python packaging, Python linting).
- **Runtime (async):** The library that schedules and polls futures, such as tokio.
- **rust-analyzer:** The official language server for Rust editors.
- **`rustc-hash`:** A crate with a fast, non-DoS-resistant hasher (`FxHashMap`) for trusted keys.
- **rustc:** The Rust compiler.
- **rustfmt:** The official code formatter.
- **Rust Foundation:** The nonprofit that supports Rust's infrastructure, founded in 2021.
- **Rust Playground:** The browser-based Rust editor at `play.rust-lang.org`.
- **RustRover:** JetBrains' IDE for Rust.
- **rust-toolchain.toml:** A file pinning a project's toolchain and components.
- **rustup:** The official toolchain installer and manager.
- **`RwLock`:** A lock allowing many readers or one writer.

### S
- **`samply` / `cargo flamegraph`:** Profilers that show where a program spends time.
- **`sccache`:** A shared compilation cache that speeds up repeated builds.
- **Scoped threads (`thread::scope`):** Threads guaranteed to finish inside a scope, so they may borrow local data.
- **Semantic versioning (SemVer):** `MAJOR.MINOR.PATCH` versioning that Cargo uses to pick compatible updates.
- **`Send` / `Sync`:** Marker traits for "safe to move to another thread" and "safe to share between threads."
- **serde:** The serialization framework (SERialize/DEserialize).
- **Servo:** Mozilla's experimental Rust browser engine that shaped early Rust.
- **Shadowing:** Declaring a new variable with an existing name.
- **Slice:** A borrowed view into a contiguous sequence (`&[T]`, `&str`).
- **Smart pointer:** A type that owns data and adds behavior (`Box`, `Rc`, `Arc`).
- **`smol`:** A small alternative async runtime.
- **`spawn_blocking`:** A tokio function that runs blocking code on a separate thread pool.
- **sqlx:** An async SQL crate with compile-time checked queries.
- **Stable / beta / nightly:** Rust's release channels: released, next release, and daily experimental builds.
- **Stack:** Fast, fixed-size memory for function-local values.
- **Static dispatch:** Method calls resolved at compile time (generics).
- **`'static`:** The lifetime of the whole program; as a bound, "owns all its data."
- **`String` / `&str`:** Owned, growable UTF-8 text vs a borrowed string slice.
- **Struct:** A type grouping named fields.
- **`syn` / `quote`:** Crates for parsing and generating Rust code inside procedural macros.

### T
- **Target:** A platform to compile for, like `wasm32-unknown-unknown`.
- **`thiserror`:** A crate that derives error types for libraries.
- **Thread:** An OS-scheduled unit of execution.
- **tokio:** The most widely used async runtime.
- **TOML / `toml`:** The config format used by `Cargo.toml`, and the crate that reads it.
- **Toolchain:** A matched set of `rustc`, `cargo` and components (stable, beta or nightly).
- **tower:** A library of reusable service and middleware building blocks that axum is built on.
- **tracing:** A structured logging and instrumentation crate.
- **Trait:** A named set of methods a type can implement; Rust's interfaces.
- **Trait bound:** A requirement that a generic type implement certain traits.
- **Trait object:** A `dyn Trait` value used through a pointer for runtime polymorphism.
- **Trunk:** A build and bundling tool for Rust WebAssembly web apps.
- **Turbofish:** The `::<T>` syntax for specifying a generic type, as in `parse::<i32>()`.

### U
- **Undefined behavior (UB):** Operations the language gives no guarantees about; safe Rust rules it out.
- **Unit (`()`):** The empty tuple, returned by functions that return nothing.
- **Unit test:** A test inside the module it tests, under `#[cfg(test)]`.
- **`unsafe`:** A keyword unlocking five extra abilities the compiler can't check.
- **`usize` / `isize`:** Pointer-sized integers; `usize` is used for lengths and indexes.
- **UTF-8:** The variable-width Unicode encoding all Rust strings use.

### V
- **`VecDeque`:** A double-ended queue collection.
- **`Vec`:** The growable array type.
- **VS Code (Visual Studio Code):** A popular free code editor; use it with the rust-analyzer extension.
- **vtable:** A table of function pointers used for dynamic dispatch.

### W
- **WASI (WebAssembly System Interface):** A standard for running Wasm outside browsers with system access.
- **`wasm-bindgen`:** Tool and crate for Rust-JavaScript interop in WebAssembly.
- **Wasmtime:** A standalone WebAssembly runtime that supports WASI.
- **`Weak`:** A non-owning pointer from an `Rc`/`Arc` that doesn't keep the value alive; used to break cycles.
- **WebAssembly (Wasm):** A portable bytecode format that runs in browsers and sandboxed runtimes.
- **Workspace:** Several packages sharing one lock file and build directory.

### Z
- **Zed:** A fast code editor written in Rust, with built-in rust-analyzer support.
- **Zero-cost abstraction:** A high-level feature (iterators, generics) that compiles to code as fast as the hand-written low-level version.

---

## Appendix C: Where to Learn More

You're Pro Enough to build real things now. Here's where to go next.

### Books
- ***The Rust Programming Language* (Steve Klabnik, Carol Nichols and Chris Krycho, No Starch Press):** "The Book." The official, friendly, complete introduction, also free at `doc.rust-lang.org/book`.
- ***Programming Rust* (Jim Blandy, Jason Orendorff and Leonora Tindall, O'Reilly):** The deep, precise companion for when you want to know exactly how things work.
- ***Rust for Rustaceans* (Jon Gjengset, No Starch Press):** The best "second book," covering idiomatic API design, unsafe, and the type system in depth.
- ***Rust in Action* (Tim McNamara, Manning):** Learn by building systems-flavored projects.
- ***Command-Line Rust* (Ken Youens-Clark, O'Reilly):** Rebuild classic Unix tools in Rust; a perfect follow-up to Part 5.
- ***Zero To Production In Rust* (Luca Palmieri):** A full backend web service, built the professional way.
- ***Rust Atomics and Locks* (Mara Bos, O'Reilly):** Concurrency from first principles by a Rust library team lead; free to read online.
- ***Hands-on Rust* (Herbert Wolverson, Pragmatic Bookshelf):** Learn Rust by building games.

### Official Docs
- **Rust by Example (`doc.rust-lang.org/rust-by-example`):** Every concept as a runnable snippet.
- **The Cargo Book, The Rust Reference, The Rustonomicon:** Cargo in depth, the language spec-in-practice, and the dark arts of `unsafe`.
- **The standard library docs (`doc.rust-lang.org/std`):** Searchable, example-rich, and available offline via `rustup doc`.
- **The Async Book and the tokio tutorial (`tokio.rs`):** Async from the ground up.
- **The Embedded Rust Book:** The starting point for microcontrollers.
- **Comprehensive Rust (`google.github.io/comprehensive-rust`):** Google's free multi-day Rust course, used to train Android engineers.

### Sites and News
- **This Week in Rust (`this-week-in-rust.org`):** A weekly roundup of releases, articles and jobs.
- **The Rust Blog (`blog.rust-lang.org`):** Release announcements every six weeks.
- **lib.rs and blessed.rs:** Curated guides to which crates people actually use.

### YouTube
- **Jon Gjengset:** "Crust of Rust" episodes dig into one concept for an hour or two; superb for intermediate learners.
- **Let's Get Rusty:** Approachable walkthroughs of the Book and the ecosystem.
- **No Boilerplate:** Short, fast-paced videos on why Rust works the way it does.
- **Chris Biscardi:** Practical videos on Bevy, web and tooling.

### Communities
- **The Rust Users Forum (`users.rust-lang.org`):** Friendly, searchable help for beginners.
- **r/rust and the official Rust Discord:** Lively discussion and quick answers.

### Hands-On Practice
- **Rustlings:** Small exercises that teach you to read compiler errors; start here.
- **Exercism's Rust track:** Exercises with optional human mentoring.
- **Advent of Code:** December puzzles that are a great excuse to practice iterators and collections.
- **The Rust Playground (`play.rust-lang.org`):** Try snippets and share them when asking for help.

### One Final Rule of Being "Pro Enough"
The compiler is on your side. Every red squiggle is a bug you didn't ship. Read the errors, keep your data owned and your functions borrowing, write the test, and build something you actually want to use. That's the whole secret.
