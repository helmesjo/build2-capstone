# libcapstone - Multi-architecture disassembler C library

This is a `build2` package for the [`capstone`](https://github.com/capstone-engine/capstone)
C library. It provides a disassembly framework for binary analysis and
reversing that supports the AArch64, Alpha, ARC, ARM, BPF, Ethereum VM, HPPA,
LoongArch, M68K, M680X, MIPS, MOS65XX, PowerPC, RISC-V, SH, Sparc, SystemZ,
TMS320C64x, TriCore, WebAssembly, XCore, x86 (16, 32, and 64-bit), and Xtensa
architectures.


## Usage

To start using `libcapstone` in your project, add the following `depends`
value to your `manifest`, adjusting the version constraint as appropriate:

```
depends: libcapstone ^6.0.0
```

Then import the library in your `buildfile`:

```
import libs = libcapstone%lib{capstone}
```


## Importable targets

This package provides the following importable targets:

```
lib{capstone}
```

The disassembly engine library with all the architectures enabled. Its
headers are included with the `capstone/` prefix, for example
`<capstone/capstone.h>`.


## Configuration variables

This package provides no configuration variables.
