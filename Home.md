# Resources

## Parallelization Libraries
### OpenMP 
  - Guide: https://computing.llnl.gov/tutorials/openMP/
  - Include header < omp.h > in files parallelized with OpenMP
  - Compile with flag -fopenmp
### HPX 
  - Download: https://github.com/STEllAR-GROUP/hpx
  - Manual: http://stellar-group.github.io/hpx/docs/html/index.html
  - Dependencies: boost libraries, hwloc, jemalloc

## Parallel Random Number Generators
### mt19937 
  - Instructions: https://stackoverflow.com/questions/21237905/how-do-i-generate-thread-safe-uniform-random-numbers
  - Include headers < random > and < thread >
### omprng 
  - Website: http://homepage.divms.uiowa.edu/~mbognar/omprng/
  - Include header "omprng.h"
  - Compile with rngstreams.cpp and flag -I/path/to/omprng.h

## Arbitrary Precision Library
### GMP 
  - Website: https://gmplib.org/
  - Include headers < gmp.h > and < gmpxx.h >
  - Compile with flags: -I/path/to/gmp-6.1.2 -L/path/to/lib_w/_lgmp_lgmpxx -lgmpxx -lgmp

## Cross-Compilation Toolchain
### Raspberry Pi
  - Download: https://github.com/raspberrypi/tools
  - Instructions: https://stackoverflow.com/questions/19162072/installing-raspberry-pi-cross-compiler/19269715#19269715?newreg=05dd30d7184d4c518e31a1d2789962b8
  - Toolchain files: https://gist.github.com/JesseGoncalves/590fdc71456a7b78be88e020dcc03ccd
