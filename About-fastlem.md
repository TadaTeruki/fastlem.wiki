# fastlem

fastlem [/ˈfæstlɛm/] is a Rust library that provides methods for creating virtual terrains based on a simplified landscape evolution model (LEM). It creates terrain data with plausible reliefs by simulating the erosion process from a given initial topographical parameters.

The algorithm for simulating erosion process is based on Philippe Steer's model(called Salève[^saleve]), and the vector network

# motivation


[^saleve]:Steer, P.: Short communication: Analytical models for 2D landscape evolution, Earth Surf. Dynam., 9, 1239–1250, https://doi.org/10.5194/esurf-9-1239-2021, 2021. 