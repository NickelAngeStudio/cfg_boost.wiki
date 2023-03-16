[1. Rust-analyzer panic when using custom aliases and/or types.](#ra_panic_cs)<br>
[2. Inactive code isn't grayed out.](#inactive_code)


#### <a name="ra_panic_cs">1. Rust-analyzer panic when using custom aliases and/or types.</a>

* Make sure the custom aliases and/or types are correctly written in `config.toml`.
* Sometime [rust-analyzer](https://rust-analyzer.github.io/) doesn't load `config.toml` `[env]` variables before parsing macros. The fastest way to fix it is to use rust-analyzer `Reload Workspace` function.

***

#### <a name="inactive_code">2. Inactive code isn't grayed out.</a>

No solution right now, this seems to be a `rust-analyzer` issue.