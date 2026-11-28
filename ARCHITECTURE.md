# Architecture of app_root_folder

Reviewed against the code on 2026-11-28.

## Context

A Rust application calls the library at start-up and gets a `PathBuf`: the folder of its own executable, or, when the executable sits in a cargo build folder (`target/debug`, `target/<triple>/release`, ...), the folder that contains `target`. The library reads the executable path from the OS and the folder structure; it writes nothing.

```mermaid
flowchart LR
  app[Rust application] -->|start-up| lib[app_root_folder]
  lib -->|current_exe| os[Operating system]
  lib -->|root folder PathBuf| app
```

## Containers

One library crate, no binary. `src/get_executable_path.rs` reads the executable path and defines `AppRootFolderError`; `src/get_app_root_folder.rs` applies the build-folder rule; `src/lib.rs` re-exports both. Tests sit next to the code (`#[cfg(test)]` modules).

## Invariants

- The rule is pure on a given executable path (`get_app_root_folder_by_executable`), so it is tested without running from a real install.
- Every failure has its own error variant (no parent, no `target` folder, missing root); the panicking functions document `# Panics`.
- No `unsafe`, no `unwrap` outside tests (`Cargo.toml [lints]`).

## Where to start reading

- `src/get_app_root_folder.rs`: the rule and its tests.
- `src/get_executable_path.rs`: the OS call and the error type.
- `.github/workflows/ci.yml` and `release.yml`: the gate and the crates.io release by trusted publishing.
