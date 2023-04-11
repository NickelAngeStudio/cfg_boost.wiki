## :one: Arm documentation behaviour
By default, **ALL** arms let `cargo doc` document their content when `doc` is not defined in arm.
That mean that
```
target_cfg!{
   linux => {
       /// Linux same name
       pub fn same_name() {}
   },
   windows => {
       /// Windows same name
       pub fn same_name() {}
   }
}
``

### How to disable this feature
To disable auto documentation, add
```
cfg_boost_autodoc = { value = "false" }
```
in your `.cargo/config.toml` `[env]` section. That's it!

## :two: Dependency tags

### Enabling dependency tags

### How to preview them


## :three: Same signature functions




