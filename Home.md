# About fastlem

Welcome to the fastlem wiki.

fastlem [/ˈfæstlɛm/] is a Rust library that provides methods for creating virtual terrains with plausible reliefs by simulating the erosion process. The algorithm is based on Landscape Evolution Model (LEM) but the parameters are abstracted for easy to use in creative purposes.

## Method

### Constructing Graph

For fastlem, the terrain is represented as a planar graph which are created by computing Delaunay triangulation. 

For fastlem (with 2D model), the graph is provided as `TerrainModel2D` which can be constructed by `TerrainModel2DBulider`. You can optionally use `relaxate_sites` to relocate the sites apploximately evenly spaced positions using Lloyd's algorithm.

```rust
let model = TerrainModel2DBulider::from_random_sites(num, bound_min, bound_max) // generate sites randomly
    .relaxate_sites(1) // relaxate sites using Lloyd's algorithm
    .unwrap()
    .build() // build
    .unwrap();
```

For simulation, the initial topographical parameters are associated for each sites.

```rust 
let terrain_generator = TerrainGenerator::default()
    .set_model(model)
    .set_parameters(
        (0..num)
            .map(|_| TopographicalParameters::default().set_erodibility(1.0))
            .collect::<_>(),
    );
```

### Simulating Landscape Evolution

```rust
let terrain = terrain_generator.build().unwrap();
```

Terrain will be generated after computing landscape evolution by calling `TerrainGenerator::generate()`.
See [Landscape Evolution]() how the fastlem simulates the landscape evolution.

All simulations are abstracted so there are nothing you should do for this step. 

## How to Use

## Contibution

## Note

## Reference

[^saleve]:Steer, P.: Short communication: Analytical models for 2D landscape evolution, Earth Surf. Dynam., 9, 1239–1250, https://doi.org/10.5194/esurf-9-1239-2021, 2021. 