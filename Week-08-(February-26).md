# Tuesday

Discuss implementation details

* More on node-based vs. cell-based meshes
* Choice of norms
* Choice of stopping criteria
* Computing matrix vector multiply
* Handling boundary conditions and right hand side

Added more command line switches

    $ mpirun -n 4 prob1_cc --kmax 100000 --tol 1e-10 -m 10 --loglevel essential

Loglevel options : `silent`, `essential', 'production', 'info', 'debug'.

More additions to `demo_util` library

* `log level` functionality
    * `print_essential`  - only print essential information  (only node 0)
    * `print_production`  - print results for analysis (only node 0)
    * `print_info`  - print more results for analysis/debugging (only node 0)
    * `print_debug` - print debug information (all processors)
    * 'print_global' - kept for backward compatibility;  same as `print_essential`

* Added `linspace`


# Thursday