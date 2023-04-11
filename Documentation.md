## :one: Arm documentation behavior
By default, **ALL** arms let `cargo doc` document their content when `doc` is not defined in arm.<br>

That mean that same name item in declaration will create a panic! conflict during documentation.
```
// This will conflict 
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
```

There exists 3 solution for that problem.
### Solution 1
See if the same name function can be implemented instead.
```
impl MyStruct {
   // This will NOT conflict when in implementation, even with same name.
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
}
```

### Solution 2
Have only one arm documented. Deactivate `doc` on other arms using `!doc & ()`.
```
// This will NOT conflict 
target_cfg!{
   linux => {
       /// Linux same name
       pub fn same_name() {}
   },
   !doc & windows => { // deactivate documentation for this arm.
       /// Windows same name
       pub fn same_name() {}
   }
}
```



### Solution 3
Disable this auto doc feature by inserting
```
cfg_boost_autodoc = { value = "false" }
```
in your `.cargo/config.toml` `[env]` section.

You will then have to specify which arm to document with `doc | ()`
```
// This will NOT conflict 
target_cfg!{
   doc | linux => {  // Activate doc for this arm.
       /// Linux same name
       pub fn same_name() {}
   },
   windows => {
       /// Windows same name
       pub fn same_name() {}
   }
}
```

## :two: Dependency tags

### Enabling dependency tags

### How to preview them


## :three: Same signature functions




