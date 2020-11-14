# clang-format
Code formatting of following files types should be handled by automatic tools
([clang-format](https://clang.llvm.org/docs/ClangFormat.html), etc.):

| File Types | Filename Extensions |
|------------|---------------------|
| C/C++/CUDA header                    | `.h`, `.hh`           |
| C source                             | `.c`                  |
| C++ source (generic)                 | `.cpp`, `.cxx`, `.cc` |
| C++ source (with OpenACC directives) | `_acc.cpp`            |
| CUDA source                          | `_cu.cu`              |

The minimum version of `clang-format` required is 10.

# Format C/C++/CUDA files
To format a C/C++/CUDA file, simply run
```bash
# to format "include/ebond.h"
clang-format -i -style=file include/ebond.h
```

This command will read the style file (`tinker.gpu/_clang-format`, enabled by `-style=file`) then format the source code in-place (`-i`).

# Format Files with OpenACC Directives
`clang-format` cannot format `#pragma` at this point, so we have to replace (`sed -i`) all of the `#pragma` to `//#prag`, format the source file, then change (`sed -i`) `//#prag` back to `#pragma`.

Note that `sed` in macOS does not support `-i` (in-place) flag. We can use `perl -i -pe` instead.

Now my bash script becomes
```bash
#!/bin/bash

_os=$(uname -s)
if   [ $_os == Linux  ]; then
   SED='sed -i'
elif [ $_os == Darwin ]; then
   SED='perl -i -pe'
fi

for x in "$@"; do
   $SED 's/#pragma /\/\/#prag /g' "$x"
   clang-format -i -style=file "$x"
   $SED 's/\/\/ *#prag /#pragma /g' "$x"
done
```
