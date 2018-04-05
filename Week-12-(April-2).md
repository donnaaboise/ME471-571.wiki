# Tuesday

* Tips on homework;  discussion of projects

## Accessing GPUs for programming in CUDA.   

I have applied for Kestrel accounts for the class.   

# Thursday

* Logging into Redhawk

    ssh <yourname>@redhawk.boisestate.edu

Set up an [ssh key](https://github.com/donnaaboise/ME471-571/wiki/Week-03---(January-22)) to avoid being asked to enter your password each time.  

* Create a `.bashrc` file.  Here is a [minimal example](https://github.com/donnaaboise/ME471-571/tree/master/misc) that you should find useful.   In this file, there are commands to ::

    * Load the CUDA toolkit which is needed to compile CUDA programs.  (Note: version 8.0 is not compatible with the installed driver;  so we only load version 7.5). 
    * Load OpenMPI (an MPI implementation; alternative to MPICH)
    * Load the version of gcc needed to compile CUDA ( version ~ 4.8).  

* Introduction to programming in CUDA