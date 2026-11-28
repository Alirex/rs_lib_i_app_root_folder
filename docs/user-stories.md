# User stories: app_root_folder

Reviewed against the code on 2026-11-28.

One entry per goal a person or agent reaches with app_root_folder, the Given/When/Then lines that confirm it, and the
test that proves it. Status: `built` (every line names a test that exists), `partial`, `planned`, `gap`.

The tests named below exist as Rust unit tests inside `src/` (`#[cfg(test)]` modules). `dossier check` finds tests only in test files and test folders, so these entries say `partial` until it reads Rust unit-test modules.

## Index

| Id   | Goal                                     | Actor          | Status  |
| ---- | ---------------------------------------- | -------------- | ------- |
| US-1 | find the app's files in production       | Rust developer | partial |
| US-2 | find the same files during cargo run     | Rust developer | partial |
| US-3 | report a missing root folder as an error | Rust developer | partial |

## US-1: find the app's files in production

```yaml
schema: 1
id: US-1
actor: Rust developer
goal: find the app's files in production
why: so that an installed app reads files next to its executable
status: partial
accept:
  - gwt: Given an executable outside a cargo build folder, when the rule runs, then the result is its own folder.
    test: executable_outside_target_gives_its_own_folder
proof:
  cmd: cargo test
```

## US-2: find the same files during cargo run

```yaml
schema: 1
id: US-2
actor: Rust developer
goal: find the same files during cargo run
why: so that development and production read the same layout
status: partial
accept:
  - gwt: Given an executable in `target/debug`, when the rule runs, then the result is the project folder.
    test: executable_in_target_debug_gives_the_project_folder
  - gwt: Given an executable in `target/<triple>/release`, when the rule runs, then the result is the project folder.
    test: executable_in_target_triple_release_gives_the_project_folder
proof:
  cmd: cargo test
```

## US-3: report a missing root folder as an error

```yaml
schema: 1
id: US-3
actor: Rust developer
goal: report a missing root folder as an error
why: so that the app can say what is wrong instead of crashing
status: partial
accept:
  - gwt: Given a root folder that does not exist, when `try_*` runs, then it returns an error.
    test: try_missing_folder_is_root_missing
proof:
  cmd: cargo test
```

## Retired

None.
