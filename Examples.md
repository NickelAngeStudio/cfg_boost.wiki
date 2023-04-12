## target_cfg!


## match_cfg!

### Parameter value
match_cfg! can be used for different parameter value according to configuration.
```
let foo = String::from(match_cfg! {
	linux => "linux",
	windows => "windows",
	_ => "unknown",
});
```

### Return value
match_cfg! can be used to return a different value according to configuration.
```
fn os_name() -> String {
    match_cfg! {
        linux => String::from("linux"),
        windows => String::from("windows"),
        _ => String::from("unknown"),
    }
}
```

### Contant definition
match_cfg! can be used in the item declaration zone for constant.
```
const os_name : &str = match_cfg! {
	linux => "linux",
	windows => "windows",
	_ => "unknown",
};
```

## meta_cfg