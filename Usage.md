Trees can be serialized to HDF5, and their keys can be written to VTK format for visualization purposes.

## Python Library

### Setup a random distribution of points on each process, and use these to construct a tree.

```python
from mpi4py import MPI
import numpy as np

from rusty_tree.distributed import DistributedTree

# Setup communicator
comm = MPI.COMM_WORLD

# Cartesian points at this process
points = np.random.rand(100000, 3)

# Generate a balanced tree
balanced = DistributedTree.from_global_points(points, True, comm)

# Generate an unbalanced tree
unbalanced = DistributedTree.from_global_points(points, False, comm)

# Trees implement iterator protocol as well as slicing and indexing
# (without copy of underlying Rust data)

# Slice of 10 keys
key_slice = balanced.keys[:10]

# Slice of 10 points
point_slice = balanced.points[:10]

def foo(key):
    """Some key processor function"""
    pass

# Iterating in this way avoids copying data from Rust to Python
for key in key_slice:
    foo(key)

# Copy only performed when printing in Python
print(point_slice)
print(key_slice)
```

### (De)Serialization with HDF5

```python

# Read and redistribute tree across provided communicator.
# Must match the communicator topology that the tree was created with.
tree = DistributedTree.read_hdf5('/path/to/file', world)

# Write tree to disk
tree.write_hdf5('/path/to/file')
```

Run a script using mpi4py.

```bash
mpiexec -n <nprocs> python -m mpi4py /path/to/script/
```

## Rust Library

Use as library.

```rust
use rand::prelude::*;
use rand::SeedableRng;

use mpi::{
    environment::Universe,
    topology::{Color, UserCommunicator},
    traits::*
};

use rusty_tree::{
    constants::{NCRIT, ROOT},
    distributed::DistributedTree,
    types::{
        domain::Domain,
        morton::MortonKey
        point::PointType,
    },
};


fn main () {
    // Generate a set of randomly distributed points
    let mut range = StdRng::seed_from_u64(0);
    let between = rand::distributions::Uniform::from(0.0..1.0);
    let mut points: Vec<[PointType; 3]> = Vec::new();
    let npoints = 1000000;

    for _ in 0..npoints {
        points.push([
            between.sample(&mut range),
            between.sample(&mut range),
            between.sample(&mut range),
        ])
    }

    // Setup an MPI environment
    let universe: Universe = mpi::initialize().unwrap();
    let world: UserCommunicator = universe.world();
    let comm = world.duplicate();

    // Unbalanced
    let unbalanced: DistributedTree = DistributedTree::new(&points, false, &comm)

    // Balanced
    let balanced_tree: DistributedTree = DistributedTree::new(&points, true, &comm)
}
```

### Serialization

Serialization is an associated function on the `DistributedTree` types in order to allow for parallel writing.

```rust
use rusty_tree::distributed::{DistributedTree}

fn main() {
    // Read from disk, and redistribute
    let tree = DistributedTree::read_hdf5(&world, "/path/to/file");
    
    // Serialize to disk
    DistributedTree::write_hdf5(&world, "/path/to/file", tree);
   
   // Write keys to VTK for visualization 
   DistributedTree::write_vtk(&world, "/path/to/file", tree);
}
```