# MIPS32/64 System Requirements

This page provides some general information and suggestions, in hope that it may aid in your choice from various AOSC OS variants provided for MIPS32/64 systems. Only processor, memory, display, GPU, and storage requirements are provided below.

Moreover, development, and container variants not intended for installation are not discussed here.

## ISA Restrictions

MIPS processors have various kinds of [ISA](https://en.wikipedia.org/wiki/Instruction_set). AOSC OS on MIPS32/64 builds upon one kind of ISA, and thus any processor without supports of the ISA will not be able to run AOSC OS.

### AOSC MIPS32

The MIPS32 version of AOSC OS uses:

- **O32** ABI;
- **MIPS-II** ISA;
- Hardware floating point.

Supported processors:

- [MIPS Computer Systems R6000](https://en.wikipedia.org/wiki/R6000)
- [Loongson 2E](https://en.wikipedia.org/wiki/Loongson#Loongson_2E)
- [Loongson 2F](https://en.wikipedia.org/wiki/Loongson#Loongson_2F)

### AOSC MIPS64

The MIPS64 version of AOSC OS uses:

- **N64** ABI;
- **MIPS64R2** ISA;
- Hardware floating point.

Supported processors:

- [Loongson 3A/3B](https://en.wikipedia.org/wiki/Loongson#Loongson_3)

## General Requirements

- Processor: Any processor supported;
- Memory:
  - For **MIPS32**: 256MB, 512MB recommended;
  - For **MIPS64**: 512MB, 2GB recommended;
- Storage: 2GB, 4GB or more recommended;
- Display: Not necessary (SSH, Serial);
- GPU: Not necessary.
