# Tuesday

* Using a pool of workers in Python
     
     * **Notebook** Demonstration of four modes (blocking and non=blocking) os initiating jobs on a pool of workers.

* Introduction to MPI

    * (**demo1**)  Demonstrate basic MPI routine.  
    * In class question about `argc` and `argv`.   These should be used to get arguments of the executable.  See code
      to see how to include compiler switches. 

## Instructions on compiling on the Virtual Machine : 

The version of MPI installed on the virtual machine is MPICH. 

1.  Write your C program using Nano or some other editor.  You may be able to use your local editor to edit remotely stored files.   For example, [Sublime Text](https://www.sublimetext.com) allows remote editing.

2.  Compile using the `mpicc` command 

        $ mpicc -o mpi_demo1 demo1.c demo_util.c

3.  To run the executable, use `mpirun` : 

        $ mpirun -n 4 mpi_demo1

That's it!  

If you'd like to time the results, you can use

    $ time mpirun -n 4 mpi_demo1



# Thursday

## Installing MPI   

There are several implementations of the **MPI Standard**.   These include    MPICH, and OpenMPI (not be confused with OpenMP).  Hardware vendors also make available their own versions, e.g. Intel MPI. 

Most Linux distributions have package utitilies for installing MPI.  For example, `yum` on RedHat Linux, might look like : 

    $ sudo yum install mpich

On Ubuntu, a typical installation will look like : 

    $ sudo apt-get install mpich

On OSX, you can use either Home-brew of MacPorts.  You can read about installing using MacPorts [here](https://github.com/ForestClaw/forestclaw/wiki/Install-preliminaries).
 
Analogous commands can be used to install OpenMPI.  

You can check your installation by making sure you have `mpicc` and `mpirun` (or `mpiexec`).   

    $ which mpicc
    $ which mpirun

You can also check the version you have using 

    $ mpicc --version
    $ mpirun --version

These two commands are basically scripts (or wrappers) which hides many of the details of compiling and running MPI programs.  For example, 

    $ mpicc -o my_mpi_program mpi_demo.c

will compile the C program `mpi_demo.c` and link to create the executable `my_mpi_program`, which you can run from a command line.   There is usually no need to include paths to libraries and include files.

## Point-to-Point and Collective Communication

* `MPI_Send` and `MPI_Recv`.  Synchronous message passing

* `Scatter`, `Gather` and `Broadcast`.  