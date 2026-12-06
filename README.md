# RustPE — The "Pro Enough" Guide to Rust

A friendly, practical, zero-gatekeeping introduction to Rust for students and early-career engineers: from "why does this exist?" to shipping a tested CLI and web service.

## Files in This Repository

- **[`pro-enough-rust-guide.md`](pro-enough-rust-guide.md)** — Full Markdown source (with Mermaid diagrams, tables, and exercises).
- **[`pro-enough-rust-guide.html`](pro-enough-rust-guide.html)** — Standalone, offline, print-ready HTML handout.
- **[`pro-enough-rust-guide.pdf`](pro-enough-rust-guide.pdf)** — Ready-to-share PDF version.

## What's Inside

1. **Part 1: The Foundations** — Why Rust exists (memory safety without a GC, the 90-second history from Graydon Hoare's side project through Mozilla to the Rust Foundation, Rust in Linux, Windows, Android and the cloud), installing with `rustup`, Cargo as the hub, editions (Rust 2024), rust-analyzer, rustfmt and Clippy.
2. **Part 2: The Language Core** — Variables, mutability and shadowing; scalar and compound types; functions, expressions and control flow; structs and `impl`; enums and pattern matching; `Option`, `Result` and `?`.
3. **Part 3: Ownership and Borrowing** — Ownership, moves, `Copy` and `Drop`; references; the borrow checker explained kindly (the classic six errors and their fixes); slices and `String` vs `&str`; lifetimes and elision.
4. **Part 4: The Everyday Toolbelt** — Errors in apps vs libraries (`thiserror`, `anyhow`), collections, iterators and closures, traits, generics and bounds, `dyn` trait objects, modules/crates/workspaces, and unit/integration/doc tests.
5. **Part 5: Hands-On `loglens`** — Build a JSON-lines log analyzer CLI with serde and clap, then turn it into an axum web service with in-memory router tests and binary tests, and ship a release build.
6. **Part 6: Real-World Rust** — Smart pointers, fearless concurrency (threads, channels, `Arc<Mutex>`, `Send`/`Sync`, rayon), async with tokio, macros, `unsafe` and C FFI, performance, the ecosystem (serde, clap, reqwest, axum, sqlx, tracing), WebAssembly and embedded, and a troubleshooting playbook for compiler, borrow, lifetime, trait-bound and slow-compile problems.
7. **Appendix A:** The "Pro Enough" Rust Cheat Sheet, grouped by job.
8. **Appendix B:** A–Z Glossary of every term in the guide.
9. **Appendix C:** Where to Learn More (books, official docs, YouTube, communities, practice).

## Read It Online

The latest edition of this guide, and the rest of the series, is free at **[proenough.com/guides](https://proenough.com/guides/)**.

## Suggest a Change

Corrections and improvements are welcome. [Open an issue](../../issues/new/choose) to flag a mistake, or send a pull request that edits `pro-enough-rust-guide.md` (the HTML and PDF are rebuilt after merging). See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the details.

## Build

```bash
~/Claude/pe-guides-kit/.venv/bin/python ~/Claude/pe-guides-kit/build_guide.py ~/Claude/RustPE/pro-enough-rust-guide.md
```

## License

© 2026 Sam Posten, ProEnough LLC. Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see [`LICENSE`](LICENSE)). You're free to read, print, share, and adapt it, including for classes and workshops, as long as you credit "Sam Posten, ProEnough LLC (proenough.com)" and share adapted versions under the same license.
