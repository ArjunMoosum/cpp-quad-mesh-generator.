# C++ Boundary-Aligned Quadrilateral Mesh Generator

A small, original **educational portfolio project** demonstrating structured quadrilateral meshing of a four-sided 2D domain. It uses **Coons transfinite interpolation** between four compatible boundary curves, producing consistent i/j mesh flow rather than arbitrary quad orientations.

## Features
- C++17 with no external dependencies
- Rectangular and smoothly curved strip examples
- Deterministic quad connectivity and VTK legacy output
- Minimum interior corner angle, maximum edge-length ratio, and minimum signed corner Jacobian checks
- CMake/CTest smoke tests

## Build
```bash
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

## Run
```bash
./build/quad_mesh rectangle 20 10 rectangle.vtk
./build/quad_mesh curved 30 12 curved.vtk
```
On Windows with a multi-configuration CMake generator, the executable may be in `build/Debug/` or `build/Release/`.

Open the `.vtk` file in **ParaView** to inspect the mesh (Representation: Wireframe or Surface With Edges).

## Method
For normalized coordinates `u,v` in `[0,1]`, blend bottom/top curves `B,T` and left/right curves `L,R`:

`P(u,v)=(1-v)B(u)+vT(u)+(1-u)L(v)+uR(v)-[(1-u)(1-v)P00+u(1-v)P10+(1-u)vP01+uvP11]`.

Grid vertices are sampled at `(i/nx,j/ny)`. Adjacent grid vertices form a consistently oriented quadrilateral.

## Limitations
- Demonstration for topological four-sided **2D** patches only, not a general CAD surface mesher.
- No automatic CAD boundary extraction, surface projection, unstructured topology, or singularity placement.
- Edge-length ratio is a simple proxy, not a full finite-element quality metric.
- Smooth boundary interpolation does **not** guarantee positive Jacobians for arbitrary curves; the program rejects inverted cells.
- The sample has no employer code, confidential data, or claims of production deployment.

## Possible next steps
Arc-length boundary sampling, adaptive sizing, elliptic grid smoothing, CAD surface parameterization, and more complete quad quality reporting.

## Portfolio note
Independent demonstration of mesh algorithm concepts. Do not upload proprietary employer or customer code, models, or documentation.
