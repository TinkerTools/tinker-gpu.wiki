# clang-format
Code formatting of following files types is handled by automatic tools ([clang-format](https://clang.llvm.org/docs/ClangFormat.html), etc.):
   - C/C++/CUDA header files: `.h`, `.hh`
   - C source files: `.c`
   - C++ source files: `.cpp`, `.cc`
   - C++ with OpenACC directives: `_acc.cpp`
   - CUDA source files: `.cu`

The minimum version of `clang-format` is 10.

# Format C/C++/CUDA files
To format a C/C++/CUDA header or source file, simply run
```bash
# To format "include/ebond.h"
clang-format -i -style=file include/ebond.h
```
This command will read the style file (`tinker.gpu/_clang-format`, enabled by `-style=file`) then format the source code in-place (`-i`).

I think `clang-format` can process multiple source files in one command, but I am still using a bash script for the reason I will explain later.
```bash
#!/bin/bash

for x in "$@"; do
   clang-format -i -style=file "$x"
done
```