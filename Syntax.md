cfg_boost supports a new simplified syntax and the Rust cfg syntax (also known as legacy syntax in cfg_boost).

## Simplified
Simplified syntax uses aliases and predicates separated by `&` and `|` instead of `all()` and `any()`. Negation is done via `!` instead of `not()`.

That means that 
```
#[cfg(all(not(windows), target_architecture="x86", feature="myfeature")]
```
becomes
```
!windows & x86:ar & myfeature:ft
```

## Legacy
You can also use legacy syntax instead of simplified syntax. The `#[cfg()]` part is mandatory.

Legacy and simplified syntax can't be mixed on the same arm.

## Macros
### target_cfg!
This macro is used exclusively in the item declaration part of your code. It will `panic!` if used inside a function. Contrary to `match_cfg!`, any matching arm WILL be included and not all cases are covered with a `wildcard(_)`.

```
target_cfg! {
    `simplified or legacy` => {
        ... [0..N] items ...
     },
    `simplified or legacy` => {},
}
```
**Notes:** 
* The right hand side `{}` braces can be ignored for just 1 item.

* target_cfg! always wrap arm with `doc | (arm)` if `doc` is not defined in the arm (even for legacy syntax). This allow `cargo doc` to always generate documentation for each arm. This feature can be deactivated. [More details here](Documentation)

### match_cfg!


### meta_cfg!

## Aliases and predicates