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

## Macros
### target_cfg!
This macro is used exclusively in the declaration zone of your code. It will `panic!` if used inside a function. Contrary to `match_cfg!`, any matching arm WILL be included and not all cases are covered with a `wildcard(_)`.

### match_cfg!


### meta_cfg!

## Aliases and predicates