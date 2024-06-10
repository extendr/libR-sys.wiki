
### Developer tricks

In  `.cargo/config.toml`:

```toml
[env]
LIBRSYS_BINDINGS_OUTPUT_PATH="src/bindings"
# export LIBCLANG_PATH=$(brew --prefix llvm)/lib
# export LLVM_CONFIG_PATH=$(brew --prefix llvm)/bin/llvm-config

[build]
rustflags = ["-Zmacro-backtrace"]
````

In `rust-toolchain.toml`:

```toml
[toolchain]
channel = "nightly"
```

#### To make `cargo watch` work

Use `.ignore` file

```ignore
src/bindings/*
```

