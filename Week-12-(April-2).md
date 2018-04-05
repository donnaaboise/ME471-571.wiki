# Tuesday

* Tips on homework;  discussion of projects

## Accessing GPUs for programming in CUDA.   

We will be working on the Redhawk cluster to access GPUs.   

# Thursday

## Logging into Redhawk

    ssh <yourname>@redhawk.boisestate.edu

* Set up an [ssh key](https://github.com/donnaaboise/ME471-571/wiki/Week-03---(January-22)) to avoid being asked to enter your password each time.  

* Create a `.bashrc` file.  Here is a [minimal example](https://github.com/donnaaboise/ME471-571/tree/master/misc) that you should find useful.   In this file, there are commands to

    * Load the CUDA toolkit which is needed to compile CUDA programs.  (Note: version 8.0 is not compatible with the installed driver;  so we only load version 7.5). 
    * Load OpenMPI (an MPI implementation; alternative to MPICH)
    * Load the version of gcc needed to compile CUDA ( version ~ 4.8).  

## Introduction to programming in CUDA

At one level, a CUDA program looks very much like a C program, but with some strange "kernel" commands.  Here is a very simple Hello, World program that calls the CUDA kernel

    #include <stdio.h>

    __global__ void kernel( void ) 
    {
        /* Do something fun! */
    }

    int main(void) 
    {
        kernel<<<1,1>>>();        /* Call a CUDA kernel */
        printf( "Hello, World!\n" );
    }

We create this file and save it with an extension `.cu` to indicate that it should be compiled as a CUDA file. 
To compile this, we use the NVIDIA compiler `nvcc`:

    $ nvcc -o simple_kernel simple_kernel.cu

There are many simple examples like this on the Nvidia [Cuda by Example](https://developer.nvidia.com/cuda-example) webpage.   These examples are explained in more detail in the book Cuda By Example (Sanders and Kandrot). 