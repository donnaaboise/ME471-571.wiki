# Tuesday

* Using a pool of workers in Python
     
     * Four modes (blocking and non=blocking)

* Introduction to MPI

## Instructions on compiling on the Virtual Machine : 

The version of MPI installed on the virtual machine is MPICH. 


1.  Write your C program using Nano or some other editor.  You may be able to use your local editor to edit remotely stored files.   For example, [Sublime Text](https://www.sublimetext.com) allows remote editing.

2.  Compile using the `mpicc` command 

        $ mpicc -c demo1.c
        $ mpicc -o mpi_demo1 demo1.o 

3.  To run the executable, use `mpirun` : 

        $ mpirun -n 4 mpi_demo1

That's it!  



# Thursday