cfg_boost supports a new simplified syntax and the Rust cfg syntax (also known as legacy syntax in cfg_boost).

## Simplified
Simplified syntax uses aliases and predicates separated by `&` and `|` instead of `all()` and `any()`. Negation is done via `!` instead of `not()`. You can also group them with parenthesis `()`.

That means that 
```
#[cfg(all(not(windows), any(target_architecture="x86", feature="myfeature")))]
```
becomes
```
!windows & (x86:ar | myfeature:ft)
```
**Notes:** 
* `x86:ar` is a predicate shortcut. `ar` means `target_architecture` while `x86` is the value targeted. You can get a list of predefined shortcut [here](TODO_LINK).
* `windows` is an alias. Aliases don't have predicate shortcuts. You can get a list of predefined aliases [here](TODO_LINK).
* Negation `!` can also be used before parenthesis `()`. Ex. : `windows | !(x86:ar | myfeature:ft)` is valid.

## Legacy
You can also use legacy syntax instead of simplified syntax. The `#[cfg()]` part is mandatory.

**Notes:** 
* Legacy and simplified syntax can't be mixed on the same arm.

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
This macro is used exclusively inside functions. The first matching arm is evaluated and all possible values must be covered with a [wildcard](https://doc.rust-lang.org/reference/patterns.html#wildcard-pattern).

```
fn foo() {
    match_cfg! {
        `simplified or legacy` => {
            ... [0..N] ...
         },
        `simplified or legacy` => {},
        _ => {}   // Mandatory wildcard arm.
    }
}

// This also works
fn foo() {
    let os = match_cfg! {
        linux => "linux",
        #[cfg(windows)] => "windows",
        _ => "unknown"
    };

    println!("Your operating system is {}", os);
}
```

### meta_cfg
meta_cfg is an attribute proc macro and work exactly like [cfg](https://doc.rust-lang.org/rust-by-example/attribute/cfg.html) but with support of simplified syntax or legacy syntax.

```
#[meta_cfg(`simplified or legacy`)]

// Legacy
#[meta_cfg(#[cfg(all(not(windows), target_architecture="x86", feature="myfeature")])]

// Simplified
#[meta_cfg(!windows & x86:ar & myfeature:ft)]
```

**Notes:** 
* Like `target_cfg!`, `meta_cfg` always wrap arm with `doc | (arm)` if `doc` is not defined in the arm (even for legacy syntax). This allow `cargo doc` to always generate documentation targeted item. This feature can be deactivated. [More details here](Documentation)

## Predicates
Below is the list of predefined aliases with their respective value.
| Predicate | Value                  |
|-----------|------------------------|
| **ar**    | _[target_arch](https://doc.rust-lang.org/reference/conditional-compilation.html#target_arch)_          |
| **tf**    | _[target_feature](https://doc.rust-lang.org/reference/conditional-compilation.html#target_feature)_       |
| **os**    | _[target_os](https://doc.rust-lang.org/reference/conditional-compilation.html#target_os)_            |
| **fm**    | _[target_family](https://doc.rust-lang.org/reference/conditional-compilation.html#target_family)_        |
| **ev**    | _[target_env](https://doc.rust-lang.org/reference/conditional-compilation.html#target_env)_           |
| **ed**    | _[target_endian](https://doc.rust-lang.org/reference/conditional-compilation.html#target_endian)_        |
| **pw**    | _[target_pointer_width](https://doc.rust-lang.org/reference/conditional-compilation.html#target_pointer_width)_ |
| **vn**    | _[target_vendor](https://doc.rust-lang.org/reference/conditional-compilation.html#target_vendor)_        |
| **at**    | _[target_has_atomic](https://doc.rust-lang.org/reference/conditional-compilation.html#target_has_atomic)_    |
| **ft**    | _[feature](https://doc.rust-lang.org/cargo/reference/features.html)_              |
| **pn**    | _[panic](https://doc.rust-lang.org/reference/conditional-compilation.html#panic)_                |
| **_**         | _Value written as is_  |

## Aliases
Below is the list of predefined aliases with their respective value.
| Alias   | Value                             |
|---------|-----------------------------------|
| **linux**   | _linux:os_                          |
| **unix**    | _unix:__                            |
| **windows** | _windows:__                         |
| **macos**   | _macos:os_                          |
| **android** | _android:os_                        |
| **ios**     | _ios:os_                            |
| **wasm**    | _wasm:__                            |
| **doc**     | _doc:__                             |
| **test**    | _test:__                            |
| **desktop** | _linux:os \| windows:_ \| macos:os_ |
| **mobile**  | _android:os \| ios:os_              |

You can also define your own aliases. [See here](TODO_LINK)