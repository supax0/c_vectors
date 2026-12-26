<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# c_vectors

**C headers of the vector and processor instructions of x86 and ARM**

[العربية](../../README.md) · **English**

</div>

Holds the C headers that name the instructions of a processor as functions, unchanged from the LLVM project. Every C file that includes `<immintrin.h>`, `<arm_neon.h>` or one of their kin needs them.

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add c_vectors
```

It is enough for the package to be among the dependencies of a project: SultanC finds its files when it compiles C, and a program imports nothing from it by name.

## Contents

| Folder | Contents |
|---|---|
| `include/` | Headers of x86 from MMX to AVX10.2 and AMX, and of ARM: NEON, SVE, SME, MVE and ACLE |

## Notes

- The version of the package is that of the compiler: the headers are written for the builtin functions it knows.

## License

[Apache License 2.0 with LLVM exceptions](../../LICENSE)
