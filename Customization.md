[1. Location](#one-location)<br>
[2. Alias](#two-alias)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Syntax](#syntax)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Examples](#examples)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Warning](#warning)<br>
[3. Predicate](#three-predicate)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Syntax](#syntax-1)<br>
&nbsp;&nbsp;&nbsp;&nbsp;[Examples](#examples-1)<br>
[4. Default config.toml](#four-default-configtoml)

## :one: Location
Alias and custom type are defined in the [config.toml](https://doc.rust-lang.org/cargo/reference/config.html).<br>
_**Not to be confused with Cargo.toml!**_


It is highly recommended to use `.cargo/config.toml` at the root of your project since it is bundled with your package.<br>If the file is missing, create the `.cargo` folder at the root of your project then create a blank `config.toml` file containing : 
> [env]<br><br>

## :two: Alias
Alias are used as shortcut to simplify multiple configuration predicate.

### Syntax
To add a new alias, enter a new line in `config.toml` according to this format : 
> cfg_boost-{alias_name} = { value = "{alias_value}", force = false }

You must remove the brackets {}. The `force` parameters will overwrite other definition of that alias if `true`. The `alias` name cannot contains special characters. The `alias_value` must be written in cfg_boost [syntax](Syntax).

### Examples

The default `desktop` alias is : 
> cfg_boost-desktop = { value = "windows:os | linux:os | macos:os", force = false }

While the default `mobile` alias is : 
> cfg_boost-mobile = { value = "android:os | ios:os", force = false }

If you wanted to define something that (target x86_64 architecture, with sse4.2 feature, for windows and big endian) or linux : 
> cfg_boost-x64_or_linux = { value = "(x86_64:ar & sse4.2:tf & windows:os) | linux:os", force = false }

### Warning
Do NOT put aliases in aliases value. The result might be unexpected or an infinite loop.

## :three: Predicate
Custom predicate are used to define new compilation condition. Rust contains multiple predefined predicate like [target_arch](https://doc.rust-lang.org/reference/conditional-compilation.html#target_arch), [target_os](https://doc.rust-lang.org/reference/conditional-compilation.html#target_os), [Features](https://doc.rust-lang.org/cargo/reference/features.html#features), etc... Those default predicate are already taken in charge by default by cfg_boost.

If you wanted to create a new one, for example to target different console platform, you could use your own `platform` predicate like `#[cfg(platform = "ibox")]`.

### Syntax
To add a new custom predicate, enter a new line in `config.toml` according to this format :
> cfg_boost_predicate-{shortcut} = { value = "{predicate_name} = \"{}\"", force = true }.

Shortcut can be as along as you want and must not contain any special characters. All default predicate are 2 characters long by convention.
You must remove the brackets {}. The `force` parameters will overwrite other definition of that alias if `true`. The `predicate_name` must be proceeded by the equality `=` then brackets `{}` between escape characters `\"`.

### Example(s)

This is how all default predicate would be written in `config.toml` : 
> **target_arch**<br>
> cfg_boost_predicate-ar = { value = "target_arch = \"{}\"", force = true }<br><br>
> **target_feature**<br><br>
> cfg_boost_predicate-tf = { value = "target_feature = \"{}\"", force = true }<br><br>
> **target_os**<br>
> cfg_boost_predicate-os = { value = "target_os = \"{}\"", force = true }<br><br>
> **target_family**<br>
> cfg_boost_predicate-fm = { value = "target_family = \"{}\"", force = true }<br><br>
> **target_env**<br>
> cfg_boost_predicate-ev = { value = "target_env = \"{}\"", force = true }<br><br>
> **target_endian**<br>
> cfg_boost_predicate-ed = { value = "target_endian = \"{}\"", force = true }<br><br>
> **target_pointer_width**<br>
> cfg_boost_predicate-pw = { value = "target_pointer_width = \"{}\"", force = true }<br><br>
> **target_vendor**<br>
> cfg_boost_predicate-vn = { value = "target_vendor = \"{}\"", force = true }<br><br>
> **target_has_atomic**<br>
> cfg_boost_predicate-at = { value = "target_has_atomic = \"{}\"", force = true } <br><br>
> **panic**<br>
> cfg_boost_predicate-pn = { value = "panic = \"{}\"", force = true }<br><br>
> **feature**<br>
> cfg_boost_predicate-ft = { value = "feature = \"{}\"", force = true }

Our new `platform` predicate syntax would be : 
> cfg_boost_predicate-plt = { value = "platform = \"{}\"", force = true }

Once added, we could use our new predicate target `ibox` only : 
> #[cfg_target(ibox:plt)]<br>
> pub fn ibox_tag() {<br>
> &ensp;&ensp;&ensp;&ensp;println!("iBox exclusive!");<br>
> }

## :four: Default config.toml
This would be the content of `.cargo/config.toml` for default aliases and predicates (example only) : 
> [env]<br>
> #Default `cfg_boost` aliases<br>
> cfg_boost-linux = { value = "linux:os", force = false }<br>
> cfg_boost-unix = { value = "unix:_", force = false }<br>
> cfg_boost-windows = { value = "windows:_", force = false }<br>
> cfg_boost-macos = { value = "macos:os", force = false }<br>
> cfg_boost-android = { value = "android:os", force = false }<br>
> cfg_boost-ios = { value = "ios:os", force = false }<br>
> cfg_boost-wasm = { value = "wasm:_", force = false }<br>
> cfg_boost-doc = { value = "doc:_", force = false }<br>
> cfg_boost-test = { value = "test:_", force = false }<br>
> cfg_boost-debug = { value = "debug_assertions:_", force = false }<br>
> cfg_boost-desktop = { value = "linux:os | windows:os | macos:os", force = false }<br>
> cfg_boost-mobile = { value = "android:os | ios:os", force = false }<br><br>
> #Default `cfg_boost` configuration predicates<br>
> cfg_boost_predicate-ar = { value = "target_arch = \"{}\"", force = true } <br>
> cfg_boost_predicate-tf = { value = "target_feature = "{}"", force = true }<br>
> cfg_boost_predicate-os = { value = "target_os = \"{}\"", force = true } <br>
> cfg_boost_predicate-fm = { value = "target_family = \"{}\"", force = true } <br>
> cfg_boost_predicate-ev = { value = "target_env = \"{}\"", force = true } <br>
> cfg_boost_predicate-ed = { value = "target_endian = \"{}\"", force = true } <br>
> cfg_boost_predicate-pw = { value = "target_pointer_width = \"{}\"", force = true } <br>
> cfg_boost_predicate-vn = { value = "target_vendor = \"{}\"", force = true } <br>
> cfg_boost_predicate-at = { value = "target_has_atomic = \"{}\"", force = true } <br>
> cfg_boost_predicate-pn = { value = "panic = \"{}\"", force = true }<br>
> cfg_boost_predicate-ft = { value = "feature = \"{}\"", force = true }<br>