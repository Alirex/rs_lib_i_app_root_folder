---
name: app-root-folder
description: Find a Rust application's root folder (next to the executable, or the project folder when run from cargo's target/) with the app_root_folder crate. Use when a Rust app must locate config, data or assets beside its binary.
---

# app_root_folder

Add the crate with `cargo add app_root_folder`, then call it once at start-up:

| Function                                   | Returns                               | On failure                       |
| ------------------------------------------ | ------------------------------------- | -------------------------------- |
| `try_get_app_root_folder()`                | `Result<PathBuf, AppRootFolderError>` | error                            |
| `get_app_root_folder()`                    | `PathBuf`                             | panics                           |
| `get_app_root_folder_by_executable(&Path)` | `PathBuf`                             | panics; the pure rule, for tests |

## Steps

1. Prefer `try_get_app_root_folder` and report the error; use the panicking form only in small tools.
2. Join your relative file names to the result (`root.join("config.toml")`); do not rely on the current directory.
3. Remember the rule: inside `target/debug`, `target/release` or `target/<triple>/<profile>` the result is the folder
   that contains `target`, so keep development files there.

## Rules

- This skill runs no scripts and fetches nothing; it tells you which command or API to use.
- Read the README before you change how the project is used; the repo's own rules for agents are in AGENTS.md.
