# MIPS System Requirements

This page provides some general information and suggestions, in hope that it may aid in your choice from various AOSC OS variants provided for MIPS-III/MIPS64r2 systems. Only processor, memory, display, GPU, and storage requirements are provided below.

Moreover, development, and container variants not intended for installation are not discussed here.

## ISA Restrictions

MIPS processors have various kinds of [ISA](https://en.wikipedia.org/wiki/Instruction_set). AOSC OS on MIPS-III/MIPS64r2 builds upon one kind of ISA, and thus any processor without supports of the ISA will not be able to run AOSC OS.

##Endianess

MIPS processors have two kinds of [Endianess](https://en.wikipedia.org/wiki/Endianness): little-endian and big-endian. Currently, AOSC OS only support little-endian processers.

### AOSC MIPS-III (mips64el)

The mips64el version of AOSC OS uses:

- **N64** ABI;
- **MIPS-III** ISA;
- **Little-Endian**;
- Hardware floating point.

Supported processors:

- [MIPS Computer Systems R4600](https://en.wikipedia.org/wiki/R4600)
- [Loongson 2E](https://en.wikipedia.org/wiki/Loongson#Loongson_2E)
- [Loongson 2F](https://en.wikipedia.org/wiki/Loongson#Loongson_2F)

### AOSC MIPS64r2 (mips64r2el)

The mips64r2el version of AOSC OS uses:

- **N64** ABI;
- **MIPS64R2** ISA;
- **Little-Endian**;
- Hardware floating point.

Supported processors:

- [Loongson 3A/3B](https://en.wikipedia.org/wiki/Loongson#Loongson_3)

## General Requirements

- Processor: Any processor supported;
- Memory:
  - For **MIPS-III**: 512MB, 1GB recommended;
  - For **MIPS64r2**: iGB, 2GB recommended;
- Storage: 2GB, 4GB or more recommended;
- Display: Not necessary (SSH, Serial);
- GPU: Not necessary.
