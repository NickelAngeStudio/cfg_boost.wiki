# Troubleshooting
[1. Rust-analyzer panic when using custom aliases and/or types.](#ra_panic_cs)

### Problem
#### <a name="ra_panic_cs">Rust-analyzer panic when using custom aliases and/or types.</a>

### Solution
* Make sure the custom aliases and/or types are correctly written in `config.toml`.
* Sometime [rust-analyzer](https://rust-analyzer.github.io/) doesn't load `config.toml` `[env]` variables before parsing macros. The fastest way to fix it is to use rust-analyzer `Reload Workspace` function.

***

### Problem
#### Inactive code isn't grayed out.

### Solution
None right now, this is a `rust-analyzer` issue.