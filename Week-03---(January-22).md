# Tuesday

* Using %%timeit magic command to time commands in loops.  See this [notebook]().  Onen this file as a "Raw" file, and use your browser "save as" command to save this page as a `.ipynb` file.

* Use Pandas to present tables.

* Use Pipes to communicate between processes.  Pipes are dedicated communication channels between two processes.  The Queue object, for example, is built upon pipes.

See the [demos](https://github.com/donnaaboise/ME471-571/tree/master/Week_03/Tues) 
for this week to see samples of how to use Pandas and %%timeit.  

## Virtual Machine

OIT has set up a  virtual machine for us to use throughout the semester. 

### Logging into the virtual machine.  

If you are on  campus, you can log in to the machine through a terminal window using your BSU username and password 
e.g. 

    $ <username>@ME471    ## e.g. donnacalhoun@ME471

If you are off-campus, you can log in using a [VPN](https://oit.boisestate.edu/network/vpn-services/). 

Once you are logged in, you will want to set up a `.bash_profile` file that contains the following : 


### Running 

Export `/usr/local/anaconda3` path.   Create `.bash_profile` file

1. On campus : Use a terminal window to log into the machine using 

1.  On remote machine 

        $ jupyter notebook --no-browser --port=8898

2.  On local machine

        $ ssh -N -f -L 127.0.0.1:8898:127.0.0.1:8898 donnacalhoun@ME471

3.  IN local browser : 

    $ http://127.0.0.1:8898/

Stack Exchange link : [Stack Exchange on communication](https://stackoverflow.com/questions/48351338/overhead-in-python-multiprocessing-module)

## Thursday

Links to papers on finding the Median : 

[Algorithms](http://www.new-npac.org/users/fox/pdftotal/sccs-0743.pdf)

[IEEE Original paper](http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=605768)