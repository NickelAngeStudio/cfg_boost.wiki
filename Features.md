[1. Simplified syntax](#one-simplified-syntax)<br>
[2. Arm-like matching system](#two-arm-like-matching-system)<br>
[3. Multiple items per arm](#three-multiple-items-per-arm)<br>
[4. Performance](#four-performance)<br>
[5. Automatic docs.rs dependency tag](#five-automatic-docsrs-dependency-tag)<br>
[6. Aliases](#six-aliases)<br>
[7. Customizable](#seven-customizable)<br>
[8. Syntax verification](#eight-syntax-verification)<br>
[9. Stable toolchain compatibility](#nine-stable-toolchain-compatibility)<br>
[10. And more!](#keycap_ten-and-more)

## :one: Simplified syntax
cfg_boost uses a simplified predicate syntax with `! (not)`, `& (and)`, `| (or)` and parenthesis.

>This
>```
>all(not(features = "vulkan"), any(target_os = "windows", target_os = "android"))
>```
>becomes
>```
>!vulkan:ft & (windows:os | android:os)
>```

## :two: Arm-like matching system.
cfg_boost proc macro uses pattern syntax similar to Rust [match](https://doc.rust-lang.org/rust-by-example/flow_control/match.html).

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

## :three: Multiple items per arm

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

## :four: Performance
:heavy_check_mark: No runtime cost, everything is handled during compilation.

:hourglass: Minimal compilation overhead.
>[![cfg_boost-performance](https://github.com/NickelAngeStudio/cfg_boost/actions/workflows/cfg_boost-performance.yml/badge.svg)](https://github.com/NickelAngeStudio/cfg_boost/actions/workflows/cfg_boost-performance.yml)

## :five: Automatic docs.rs dependency tag
Want those dependency tag without the extra meta code? [Click here to see how](Documentation)
![Tag](https://github.com/NickelAngeStudio/cfg_boost/blob/main/img/tag.png?raw=true)


## :six: Aliases
cfg_boost contains 11 aliases to simplify long conditional configuration. [See the list here](TODO_LINK)

>This
>```
>any(target_os = "windows", target_os = "linux", target_os = "macos")
>```
>has an alias like this
>```
>desktop
>```

## :seven: Customizable
Create your own aliases! [See here!](TODO_LINK)

>This
>```
>all(unix, target_pointer_width = "32")
>```
>could be an your own alias like this
>```
>unix32
>```

## :eight: Syntax verification
Syntax is verified and error are reported.

## :nine: Stable toolchain compatibility
cfg_boost only uses stable features thus can be compile via the Rust stable toolchain.

## :keycap_ten: And more!
* Integration tested! [![cfg_boost-integration](https://github.com/NickelAngeStudio/cfg_boost/actions/workflows/cfg_boost-integration.yml/badge.svg)](https://github.com/NickelAngeStudio/cfg_boost/actions/workflows/cfg_boost-integration.yml) 
* Stress tested! [![cfg_boost-stress](https://github.com/NickelAngeStudio/cfg_boost/actions/workflows/cfg_boost-stress.yml/badge.svg)](https://github.com/NickelAngeStudio/cfg_boost/actions/workflows/cfg_boost-stress.yml)
* [Legacy syntax support.](Syntax)
* [Customize your own predicates](TODO_LINK).
* [Documentation friendly](TODO_LINK).
* [Quickly activate/deactivate configuration for tests](TODO_LINK)
* Are you still reading this? [Get started and discover them all!](https://github.com/NickelAngeStudio/cfg_boost/wiki/Getting-started)



