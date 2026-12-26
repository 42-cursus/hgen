# hgen

> genheader: injects C function prototypes (BSD style) into a header.

42 School work.

## Overview

![showcase](https://user-images.githubusercontent.com/83401142/144825570-210f51ed-ddfc-4a14-b84a-10db1aac8563.gif)

Injects c function prototypes(BSD-style) into header.

> **Note:** the package source (`src/genheader` or `src/hgen`) is not in the current tree, so building or testing from this checkout does not give a working tool.

## Build / Setup

`setup.cfg` defines the package `genheader` (Python >= 3.8.2). `build.sh` is the release script: it bumps the version, uploads to TestPyPI, commits, tags and pushes. Do not run it just to build.

## Usage

`genheader [-h] -I header.h [dir/ ... file.c]`

You need to have a .h file with

- A line comment containing: `@functions` or `@func`
- End with `#endif` or `@end`

### Examples

```c
#ifndef HEAD_H
# define HEAD_H

//	===== @functions =====
#endif
```

```c
//	@func
//	@end
```

## Structure

- `src/run.py`: entry script
- `test/`: pytest test and its input / expected files
- `semver.py`: version bump used by `build.sh`
- `LICENSE`: [Unlicense](LICENSE)

## Team

- youkim
- scarf
- maplepy
