# Brand book: app_root_folder

Name: `app_root_folder`. Tagline: "Find home, wherever the binary runs." The name, colours, fonts and marks are one source,
[brand/brand.yaml](../brand/brand.yaml), with the master SVGs in [brand/masters/](../brand/masters/); this page is the
prose around them. The crate name is kept as published on crates.io (see the decision record in docs/decisions/).

## Mission

Give a Rust application its root folder: next to the executable, or the project folder during cargo runs.

## Vision

An app finds its own files the same way in development and in production.

## Audience

Rust developers whose application keeps files next to its executable (config, data, assets) and runs both from `target/` during development and from an install folder. Second: AI agents adding the crate.

## Values

1. **One rule.** The folder of the executable; inside a cargo build folder, the folder that holds `target`.
2. **Two ways to fail.** `try_*` returns an error; the short form panics with a clear message.
3. **Small.** No dependencies beyond the error type.

## Voice

Plain and exact: say what the tool does to which file, with the command that shows it. No marketing words.

| Do                                                                             | Do not                                                 |
| ------------------------------------------------------------------------------ | ------------------------------------------------------ |
| Write "inside `target/debug`, the result is the folder that contains `target`" | Write "magically finds your app"                       |
| Keep the name in code type: `app_root_folder`                                  | Capitalise it, translate it or add a logo-style suffix |

## Logo rules

The mark is a house outline (a root folder) above the ground line in the ink colour, with one dot in the accent colour. Use it as supplied, on the paper
colour or a calm background; keep a quarter of its width free on every side; 16 px is the smallest size (use the small
mark there). Do not stretch, rotate, recolour or add effects. The artwork is CC-BY-4.0; a fork uses its own name and
mark.
