[1. Rust-analyzer panic when using custom aliases and/or types.](#ra_panic_cs)<br>
[2. Inactive code isn't grayed out.](#inactive_code)<br>
[3. Error `proc macro cfg_target not expanded: no proc macro dylib present`.](#dylib)<br>
[4. Error[E0658]: #[doc(cfg)] is experimental.](#e0658)


#### <a name="ra_panic_cs">1. Rust-analyzer panic when using custom aliases and/or types.</a>

* Make sure the custom aliases and/or types are correctly written in `config.toml`.
* Sometime [rust-analyzer](https://rust-analyzer.github.io/) doesn't load `config.toml` `[env]` variables before parsing macros. The fastest way to fix it is to use rust-analyzer `Reload Workspace` function.

***

#### <a name="inactive_code">2. Inactive code isn't grayed out.</a>

* No solution right now, this seems to be a `rust-analyzer` issue that doesn't reprocess proc macro tokenstream.
```
// Even this doesn't dim inactive code
#[proc_macro]
pub fn test_cfg(item: TokenStream) -> TokenStream { item }

test_cfg!{
    #[cfg(target_os="foo")]
    pub fn foo(){

    }
}
```
***

#### <a name="dylib">3. Error `proc macro cfg_target not expanded: no proc macro dylib present`</a>

* Usually happens when adding custom aliases and/or types and rust-analyzer failed to reload the [env] variables. The fastest way to fix it is to use rust-analyzer `Reload Workspace` function.

***

#### <a name="e0658">4. Error[E0658]: #[doc(cfg)] is experimental.

* This happens when the 2 installation steps were not done. See [Installation](Getting-started#install) here.


