Using Conda Build to generate a Conda package

```bash
cd crates/rusty-tree && conda build conda.recipe
```

Alternatively, build from within a virtual environment manually.

```bash
# Create a virtulenv called 'build'
conda env create -f environment.yaml && conda activate build

# Build just Rust package with Cargo
cargo build

# Build combined Rust and Python package with Maturin
cd crates/rusty-tree && maturin build
```


