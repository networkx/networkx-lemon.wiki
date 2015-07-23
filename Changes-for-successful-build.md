1. Conflict with `<lemon/math.h>`. http://stackoverflow.com/q/3939704
 * Rename `math.h` to `lmath.h`
 * Corresponding changes in 
   * src/lemon/binomial_heap.h
    * src/lemon/color.h
    * src/lemon/cost_scaling.h
    * src/lemon/cycle_canceling.h
    * src/lemon/fib_heap.h
    * src/lemon/graph_to_eps.h
    * src/lemon/lp_base.h
    * src/lemon/network_simplex.h
    * src/lemon/pairing_heap.h
    * src/lemon/random.h
    * src/lemon/time_measure.h

2. Removed 10 files from `src/lemon` which used external dependencies for solving LP problems.
 * *file* : cbc.cc
 * *brief*: Implementation of the CBC MIP solver interface.
 * *file*  : cbc.h
 * *brief*: Header of the LEMON-CBC MIP solver interface.
 * *file*  : clp.cc
 * *brief*: Implementation of the COIN-OR LP solver interface
 * *file* : clp.h
 * *brief*: Header of the COIN-OR LP solver interface.
 * *file* : cplex.cc
 * *brief*: Implementation of the LEMON-CPLEX lp solver interface.
 * *file* : cplex.h
 * *brief*: Header of the LEMON-CPLEX lp solver interface.
 * *file* : glpk.cc
 * *brief*: Implementation of the LEMON GLPK LP and MIP solver interface.
 * *file* : glpk.h
 * *brief*: Header of the LEMON-GLPK lp solver interface.
 * *file* : soplex.cc
 * *brief*: Implementation of the LEMON-SOPLEX lp solver interface.
 * *file* : soplex.h
 * *brief*: Header of the LEMON-SOPLEX lp solver interface.
