# Resources

## Parallelization Libraries
### OpenMP - Guide: https://computing.llnl.gov/tutorials/openMP/
           - Include header <omp.h> in files parallelized with OpenMP
           - Compile with flag -fopenmp
### HPX - http://stellar-group.github.io/hpx/docs/html/index.html

## Parallel Random Number Generators
### mt19937 - Instructions: https://stackoverflow.com/questions/21237905/how-do-i-generate-thread-safe-uniform-random-numbers
            - Include header <random>
### omprng - Website: http://homepage.divms.uiowa.edu/~mbognar/omprng/
           - Include header "omprng.h"
           - Compile with rngstreams.cpp and flag -I/path/to/omprng.h

## Arbitrary Precision Library
### GMP - https://gmplib.org/

## Cross-Compilation Toolchain
### https://github.com/raspberrypi/tools

