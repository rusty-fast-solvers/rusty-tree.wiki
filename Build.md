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

Building manually in a virtual environment requires the setting of a `HDF5_DIR` environment variable that [points to the root of your conda environment](https://github.com/aldanor/hdf5-rust/blob/71da9591344b2e6029cceba1109c466ebd8d450d/README.md).
