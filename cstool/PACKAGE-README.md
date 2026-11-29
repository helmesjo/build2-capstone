# cstool - Multi-architecture disassembler command line tool

This is a `build2` package for the [`capstone`](https://github.com/capstone-engine/capstone)
`cstool` executable. It is a command line tool that disassembles hexadecimal
machine code strings for any of the architectures supported by `capstone`.


## Usage

To start using `cstool` in your project, add the following build-time
`depends` value to your `manifest`, adjusting the version constraint as
appropriate:

```
depends: * cstool ^6.0.0
```

Then import the executable in your `buildfile`:

```
import! cstool = cstool%exe{cstool}
```


## Importable targets

This package provides the following importable targets:

```
exe{cstool}
```

The `capstone` command line disassembler.


## Configuration variables

This package provides no configuration variables.
