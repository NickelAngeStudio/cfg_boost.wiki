## 1. Location
Alias and custom type are defined in the [config.toml](https://doc.rust-lang.org/cargo/reference/config.html).<br>
_**Not to be confused with Cargo.toml!**_


It is highly recommended to use `.cargo/config.toml` at the root of your project since it is bundled with your package.<br>If the file is missing, create the `.cargo` folder at the root of your project then create a blank `config.toml` file containing : 
> [env]<br><br>

## 2. Alias
Alias are used as shortcut to simplify multiple configuration predicate.

### 2.1 Syntax
To add a new alias, enter a new line in `config.toml` according to this format : 
> target_cfg-{alias_name} = { value = "{alias_value}", force = false }

You must remove the brackets {}. The `force` parameters will overwrite other definition of that alias if `true`. The `alias` name cannot contains special characters. The `alias_value` must be written in target_cfg [syntax](Syntax).

### 2.2 Examples

The default `desktop` alias is : 
> target_cfg-desktop = { value = "windows:os | linux:os | macos:os", force = false }

While the default `mobile` alias is : 
> target_cfg-mobile = { value = "android:os | ios:os", force = false }

If you wanted to define something that (target x86_64 architecture, with sse4.2 feature, for windows and big endian) or linux : 
> target_cfg-x64_or_linux = { value = "(x86_64:ar & sse4.2:tf & windows:os) | linux:os", force = false }

### 2.3 Warning
Do NOT put aliases in aliases value. The result might be unexpected.

## 3. Predicate
Custom predicate are used to define new compilation condition. Rust contains multiple predefined predicate like `[target_arch](https://doc.rust-lang.org/reference/conditional-compilation.html#target_arch)`, `[target_os](https://doc.rust-lang.org/reference/conditional-compilation.html#target_os)`, `[Features](https://doc.rust-lang.org/cargo/reference/features.html#features)`, etc... Those default predicate are already taken in charge by default by target_cfg.

If you wanted to create a new one, for example to target different console platform, you could use your own `platform` predicate like `#[cfg(platform = "iBox")]`.

### 3.1 Syntax
To add a new custom predicate, enter a new line in `config.toml` according to this format :
> # target_cfg_predicate-{shortcut} = { value = "{predicate_name} = \"{}\"", force = true }.

Shortcut can be as along as you want and must not contain any special characters. All default predicate are 2 characters long by convention.
You must remove the brackets {}. The `force` parameters will overwrite other definition of that alias if `true`. The `predicate_name` must be proceeded by the equality `=` then brackets `{} between escape characters `\"`.