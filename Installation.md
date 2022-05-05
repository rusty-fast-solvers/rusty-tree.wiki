Install Rusty Tree from source.

# System Requirements:

1. GCC
2. Clang (needed by [bindgen](https://github.com/rust-lang/rust-bindgen))
3. MPI (any version supported by [rsmpi](https://github.com/rsmpi/rsmpi))
4. Maturin (optional, required for building Python bindings)

The Rust library can be added as a dependency from source, by adding the repo to your Cargo.toml

```toml
rusty-tree = {git = "https://github.com/rusty-fast-solvers/rusty-tree", branch = "main"}
```

To build Python bindings, download source from GitHub

```bash
git clone git@github.com:rusty-fast-solvers/rusty-tree.git
```

And install Python bindings into a virtual Python environment using Maturin,

```
cd rusty-tree/crates/rusty-tree/ && maturin develop
```

