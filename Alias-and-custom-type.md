## config.toml
Alias and custom type are defined in the [config.toml](https://doc.rust-lang.org/cargo/reference/config.html).<br>
_**Not to be confounded with Cargo.toml!**_


It is highly recommended to use `.cargo/config.toml` at the root of your project since it is bundled with your package.<br>If the file is missing, create the `.cargo` folder at the root of your project then create a blank `config.toml` file containing : 
> [env]<br><br>

## Alias
Alias are used to simplify multiple configuration target.

### Syntax
To add a new alias, enter a new line in `config.toml` according to this format : 
> target_cfg-{alias_name} = { value = "{alias_value}", force = false }

You must remove the brackets {}. The `force` parameters will overwrite other definition of that alias if `true`. The `alias` name cannot contains special characters. The `alias_value` must be written in target_cfg [syntax](Syntax).

### Example

The default `desktop` alias is : 
> target_cfg-desktop = { value = "windows:os | linux:os | macos:os", force = false }

While the default `mobile` alias is : 
> target_cfg-mobile = { value = "android:os | ios:os", force = false }

