## :heavy_plus_sign:  Simplified syntax
cfg_boost uses a simplified predicate syntax with `! (not)`, `& (and)`, `| (or)` and parenthesis.

>This
>```
>all(not(features = "vulkan"), any(target_os = "windows", target_os = "android"))
>```
>Is simplified to this
>```
>!vulkan:ft & (windows:os | android:os)
>```

## :heavy_plus_sign: Arm-like matching system.
cfg_boost proc macros uses syntax similar to Rust [match](https://doc.rust-lang.org/rust-by-example/flow_control/match.html) 

```
// target_cfg! is used for declaration
target_cfg!{
    linux:os => pub mod linux_mod,
    windows:os => pub mod windows_mod,
    macos:os | ios:os => {
        pub mod macos;
    }
}

// match_cfg! is used inside a function and require a Wildcard `_` arm.
pub fn foo() -> usize {
    let a = match_cfg!{
        linux:os => 5,
        windows:os => 10,
        _ => panic!("Platform not supported!"),
    };
    a
}
```

### Multiple items per arm

No need to repeat yourself, you can pack an arm as much as you want.
```
target_cfg!{
    windows:os => {
        /// Fn foo doc
        pub fn foo() {}

        #[doc(hidden)]
        mod footo { }

        pub struct foorer {}
        pub enum foorest {}

        [... imagine 1000 others items here...]
    },

}
```

### Aliases


#### Syntax-error system

#### Really low compile time cost. > Link to performance

#### No runtime cost.

#### Automatic docs.rs dependencies tag (see getting started).

#### Customizable aliases and predicates.