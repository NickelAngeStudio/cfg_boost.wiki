[1. Installation](#one-installation)<br>
[2. Documentation dependency tags (optional)](#two-documentation-dependency-tags-optional)<br>
[3. All done](#three-all-done)<br>

## <a name="install">:one: Installation</a>
Execute this command in your Rust project folder.
```
cargo add cfg_boost
```

## <a name="setup">:two: Documentation dependency tags (optional)</a>
To get them tags on [docs.rs](https://docs.rs/), you first need to copy-paste those at the end of your `Cargo.toml`:
```
[package.metadata.docs.rs]
all-features = true
rustdoc-args = ["--cfg", "docsrs"]
```

then add this to your `src/lib.rs` and/or `src/main.rs`
```
#![cfg_attr(docsrs, feature(doc_cfg))]
```

## :three: All done.
[Learn how to use the syntax.](Syntax)