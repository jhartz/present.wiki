To use Present in your code, just add `#include "present.h"` to your C or C++
source and link with `libpresent` (which can be compiled as either a shared or
a static library).

### `present.h`

================================================================================
`present.h` contains the struct definitions for the 6 Present types, and
includes inline implementations of all the C++ methods (which are just wrappers
around the C functions).

`present.h`, and the other related header files that it requires, are in the
`include/` directory in the Present source code.

### `libpresent`

`libpresent` contains implementations of the C functions.

Note that the library itself (`libpresent`) does not contain the definitions
of the C++ methods; all the methods are declared `inline` in the header files
(since each one is just a wrapper around the corresponding C function).

This also means that you only need a C compiler (not a C++ compiler) to compile
`libpresent`. The compiled library can then be used with both C and C++ code.
(`libpresent` can also be compiled with a C++ compiler without issue.)

For more on compiling `libpresent`, see [Compiling Present](Compiling-Present).