# Newton Fractal in C++

An object-oriented C++ program that generates Newton fractals from complex-number iterations and exports the result as an ASCII PPM image.

This project demonstrates practical C++ fundamentals in a mathematically interesting setting: custom complex-number arithmetic, operator overloading, dynamic 2D memory management, deep copying, move semantics, and image-file serialization.

## What the project does

For each point in a rectangular region of the complex plane, the program applies Newton's method to the polynomial

\[
f(z) = z³ − 2z + 2
\]

using the update rule

\[
zₙ₊₁ = zₙ − (zₙ³ − 2zₙ + 2) / (3zₙ² − 2).
\]

The iteration determines which root the starting point converges to. Points are assigned colors based on the root they reach and how quickly they converge, producing the characteristic Newton-fractal image.
<p align="center">
<img src="images/newton1.jpg" alt="newton-fractal-1" width="500">
</p>

## Highlights

- Custom `Complex` type with overloaded `+`, `-`, `*`, `/`, and magnitude operations.
- `Fractal` class that maps a pixel grid to the complex plane from `[-2, 2] × [-2, 2]`.
- Configurable image dimensions through the `Fractal(unsigned int rows, unsigned int cols)` constructor.
- Iterative convergence testing with a tolerance of `1E-4` and a maximum of 512 iterations per point.
- RGB `Pixel` representation and P3 PPM export without third-party graphics libraries.
- Explicit copy constructor, move constructor, copy assignment, move assignment, and destructor in `Fractal` to explore object lifetime and ownership.
- Example output that exercises both copy and move construction.

## Repository layout

```text
.
├── ComplexFiles/
│   ├── Complex.hpp       # Complex-number interface
│   └── Complex.cpp       # Complex arithmetic and magnitude
├── FratalFiles/
│   ├── Fractal.hpp       # Fractal interface and ownership model
│   └── Fractal.cpp       # Newton iteration and PPM export
├── PixelFiles/
│   ├── Pixel.hpp         # RGB pixel interface
│   └── Pixel.cpp         # Pixel storage and PPM formatting
└── theMain.cpp           # Example program entry point
```

> `FratalFiles` is the directory name used by the existing project and is intentionally kept as-is.

## Build and run

### Requirements

- A C++ compiler with C++11 or newer support
- A viewer or converter that supports PPM files, such as ImageMagick

Compile from the project root:

```bash
g++ -std=c++11 -O2 \
  -IComplexFiles -IPixelFiles -IFratalFiles \
  theMain.cpp \
  ComplexFiles/Complex.cpp \
  PixelFiles/Pixel.cpp \
  FratalFiles/Fractal.cpp \
  -o newton-fractal
```

Run the program:

```bash
./newton-fractal
```

The sample program generates:

| File | Dimensions | Purpose |
| --- | ---: | --- |
| `newton1.ppm` | 2000 × 2000 | Fractal generated from the initial `Fractal` object |
| `newton2.ppm` | 2000 × 2000 | Output generated from a copied fractal object |
| `newton3.ppm` | 600 × 800 | Output generated from a temporary object using move construction |

The 2000 × 2000 examples are intentionally high resolution and may take longer to generate and produce large text-based image files.

## Viewing the output

With ImageMagick installed, convert a PPM file to a more convenient format:

```bash
magick newton1.ppm newton1.png
```

Or open the PPM directly in an image viewer that supports the P3 format.

## Design notes

The implementation separates responsibilities across three small types:

1. `Complex` encapsulates the arithmetic required by Newton's method.
2. `Pixel` stores RGB channel values and formats them for PPM output.
3. `Fractal` owns the dynamically allocated pixel grid, performs the numerical iteration, and writes the final image.

The entry point intentionally creates, copies, and moves `Fractal` objects so the ownership behavior can be observed through the constructor and assignment diagnostics printed to standard output.

## Possible extensions

- Add a command-line interface for width, height, iteration limit, tolerance, polynomial, and output filename.
- Replace the raw pixel grid with RAII containers such as `std::vector`.
- Add additional root palettes and smooth coloring based on the final iteration count.
- Support binary PPM (`P6`) output to reduce file size and write time.
- Add automated tests for complex arithmetic, convergence classification, copy/move behavior, and PPM headers.
- Add a build system such as CMake and continuous integration for repeatable builds.

## License

No license is currently specified for this repository.
