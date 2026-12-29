# Getting Started

A few short indications on how to use this library:

* Requires Clang 7 or GCC 9 (or later) with `-std=c++17`, or Visual Studio 2019, or other compilers with sufficient C++17 support.
* The library is header-only. To use it without CMake, add its [`include`](../include) directory and the [PEGTL](https://github.com/taocpp/PEGTL) headers (a compatible 3.x release, at least 3.1.0) to your compiler's include path. Include [`<tao/json.hpp>`](../include/tao/json.hpp).
* The generic JSON value class is in [`include/tao/json/value.hpp`](../include/tao/json/value.hpp).
* To parse a JSON string representation to a JSON Value, use one of the functions in [`include/tao/json/from_string.hpp`](../include/tao/json/from_string.hpp) or [`include/tao/json/from_file.hpp`](../include/tao/json/from_file.hpp).
* To produce a JSON string representation from a JSON Value, use one of the appropriate functions in [`include/tao/json/to_string.hpp`](../include/tao/json/to_string.hpp) or [`include/tao/json/stream.hpp`](../include/tao/json/stream.hpp).

TODO: Hello-world-sized example.
TODO: Which other pages to reference here?
TODO: Which other concepts to reference here?

The taocpp/json library is built around two main concepts, the [*Value class*](Value-Class.md) and the [*Events interface*](Events-Interface.md).

See also the page on [common use cases](Common-Use-Cases.md) for how to do some frequently required things.

Copyright (c) 2018-2023 Dr. Colin Hirsch and Daniel Frey
