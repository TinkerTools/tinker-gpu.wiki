# clang-format
Code formatting of following files types is handled by automatic tools ([clang-format](https://clang.llvm.org/docs/ClangFormat.html), etc.):
   - C/C++/CUDA header files: `.h`, `.hh`
   - C source files: `.c`
   - C++ source files: `.cpp`, `.cc`
   - C++ with OpenACC directives: `_acc.cpp`
   - CUDA source files: `.cu`

The minimum version of `clang-format` required is 10.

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

# Format Files with OpenACC Directives
`clang-format` cannot format `#pragma` at this point, so we have to replace (`sed -i`) all of the `#pragma` to `//#prag`, format the source file, then replace (`sed -i`) `//#prag` back to `#pragma`.

Note that `sed` in macOS does not support `-i` (in-place) flag. We can use `perl -i -pe` instead.

Now my bash script becomes
```bash
#!/bin/bash

_os=$(uname -s)
if   [ $_os == Linux  ]; then
   _sed='sed -i'
elif [ $_os == Darwin ]; then
   _sed='perl -i -pe'
fi

for x in "$@"; do
   $_sed 's/#pragma /\/\/#prag /g' "$x"
   clang-format -i -style=file "$x"
   $_sed 's/\/\/ *#prag /#pragma /g' "$x"
done
```