# Week 02 (1/15/2018)

## Tuesday

* Using the Python `multiprocessing` module

   * (**demo0**) Spawning a single process, starting a process, terminating a process, `pid`,`is_alive`,`start`,`terminate`  
   * (**demo1**) Getting the process to do something 
       * `target= ` function 
       * track process in Activity monitor (use `time.sleep()`)
       * `mp.current_process().name`
   * (**demo2**) Passing arguments to a spawned process 
       * `args=` list of arguments to each process
   * (**demo3**) Spawning multiple processes
       * `join` command to process data in order. 
   * (**demo4**) Sharing data between processes 
       * `mp.Value`, `mp.Array`
   * (**demo5**) Computing a dot product

Some issues that come up : I/O, concurrency, producing output before job is done. 

## Thursday
* Using `%timeit` magic command