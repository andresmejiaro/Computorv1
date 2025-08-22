# Computorv1

Computorv1 is a [42](https://42.fr) project. It parses a polynomial equation and
solves it. The goal is to accept an equation from the command line, reduce it to
standard form, and provide the solution depending on its degree.

The implementation in this repository is written in [Rust](https://www.rust-lang.org/).
It supports equations of any degree, although closed–form solving is only provided
for degree 1 and 2 polynomials. For higher degrees the program falls back to an
interactive Newton's method search.

## Features

- Robust parser that accepts equations written with `+`, `-`, `*`, `^` and `X`.
- Reduction of the equation to the form `P(X) = 0`.
- Detection of polynomial degree.
- Closed–form solver for degree 1 and 2 polynomials, including complex
  solutions when the discriminant is negative.
- Interactive numerical solver for higher degree equations using Newton's method.

## Requirements

- [Rust](https://www.rust-lang.org/) (cargo and rustc)

## Building

You can build the project in release mode using cargo:

```bash
cargo build --release
```

A convenience `Makefile` is also provided; running `make` compiles the project
and places the resulting binary in the repository root.

## Usage

The program expects the equation as a single argument:

```bash
./computor "5 * X^0 + 4 * X^1 - 9.3 * X^2 = 1 * X^0"
```

The program prints the reduced form, the polynomial degree and then either the
solution or guidance for numerical solving depending on the degree.

## Notes

This project was developed as part of the Ecole 42 curriculum. It aims to
provide a practical introduction to polynomial equation solving and Rust.
