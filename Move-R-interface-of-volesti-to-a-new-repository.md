## Problem

Move the [CRAN package volesti](https://cran.r-project.org/web/packages/volesti/index.html) out of [volesti repository](https://github.com/GeomScale/volesti) to a new repository under GeomScale Organization. This will simplify maintenance and development in volesti.

The tests in volesti should keep check against the new R interface. The new R interface could use a more up to date version of the C++ code. 

## References  

[1] Chalkis, Fisikopoulos - [volesti: Volume Approximation and Sampling for Convex Polytopes in R](https://journal.r-project.org/archive/2021/RJ-2021-077/RJ-2021-077.pdf)

## Mentors

- [Vissarion Fisikopoulos](https://vissarion.github.io) <vissarion.fisikopoulos at gmail.com> is an international expert in mathematical software, computational geometry, and optimization, and has previous GSOC mentoring experience with Boost C++ libraries (2016-2020) and the R-project (2017-2019).

- [Elias Tsigaridas](https://www-polsys.lip6.fr/~elias) <elias.tsigaridas at inria.fr> is an expert in computational nonlinear algebra and geometry with experience in mathematical software. He has contributed to the implementation, in C and C++, of several solving algorithms for various open source computer algebra libraries and has previous GSOC mentoring experience with the R-project (2019) and Geomscale (2020).

## Tests

- Easy: Download, compile and run a simple volume estimation example with both C++ and R interfaces of volesti.  
- Medium/Hard: try as many as possible from the following issues: https://github.com/GeomScale/volesti/issues/117 https://github.com/GeomScale/volesti/issues/217
