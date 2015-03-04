## Basics ##
* Don't access the global array of [lps](http://carothersc.github.io/ROSS/ROSS-docs/docs/html/structtw__lp.html) through the global variable [g_tw_lp](http://carothersc.github.io/ROSS/ROSS-docs/docs/html/ross-global_8c.html#a43d0a4ccc4cb71f94675a4b64a7c60c0).  Instead, use the [tw_getlocal_lp()](http://carothersc.github.io/ROSS/ROSS-docs/docs/html/ross-kernel-inline_8h.html#a3e5591d29e9db9c6a1a1cc19ed55feec) and [tw_getlp()](http://carothersc.github.io/ROSS/ROSS-docs/docs/html/ross-kernel-inline_8h.html#a01d028965db8257815ad2ed053a0e40a) functions.
* Start small.  Don't try and write your simulation so you can throw it on thousands of cores the first time.  Your first attempt should be a sequential model.  But keep in mind that you will attempt to run it on more than just a single core in the future -- don't code yourself into a corner.
* Don't allocate an event and then not send it!!!
* Don't send remote events in your `init()` functions -- there currently exists a bug in our system which could lead to incorrect event processing under certain situations.
* Model errors don't need to slow you down! Use `make -k` to continue building despite errors in other models.
* You can view what CMake is doing by building like this: `make VERBOSE=1`
* When using bit fields for reverse events be sure to zero them out in the forward event handler: `*(int *) bf = (int) 0;`
* Be sure to set g_tw_nlp, g_tw_nkp, and maybe nkp_per_pe. You probably want to write your own mapping too.
* Ensure that your model has enough event memory to initialize and run to completion.  Make sure and set [g_tw_events_per_pe](http://carothersc.github.io/ROSS/ROSS-docs/docs/html/ross-global_8c.html#a1fc2c29fa40863d7016dd2221241757e) appropriately.  A good rule of thumb is 2 * [batch](http://carothersc.github.io/ROSS/ROSS-docs/docs/html/ross-global_8c.html#ad2b9212f634d736cfcdf03b9a3b3a818) * [GVT](http://carothersc.github.io/ROSS/ROSS-docs/docs/html/ross-global_8c.html#ad188f65402a3bc8f2751e3f653849bc3).  Sometimes it helps to have an additive value to increase the event count by tighter increments.  See `optimistic_memory` in the [phold](http://carothersc.github.io/ROSS/ROSS-docs/docs/html/ross_2models_2phold_2phold_8c_source.html) model.

## Using ROSS with Xcode ##
CMake can be used to generate projects for various IDEs. Here is the Xcode example:
* Make a build directory for your project and change to it
 * `mkdir rossnet-xcode`
 * `cd rossnet-xcode`
* Set various environment variables
 * `ARCH=x86_64`
 * `CC=mpicc`
* Use cmake to generate the project
 * `cmake -G Xcode ../rossnet/trunk/`
* Open the project in Xcode
 * `open ROSS_TOP.xcodeproj`
Note: anytime the cmake files change, the Xcode project must be generated from scratch. '''Make sure that ROSS can built with the `rossnet/build-script` before committing any changes back to the svn repository.'''

''Quirks on Mac OS X Lion'': mpi is no longer included in the distribution of Lion/Developer tools. [MPICH](http://www.mcs.anl.gov/research/projects/mpich2/) is the recommended distribution to use with ROSS and the Xcode project settings may need to be tweaked according to [this post](http://plm.dia.uniroma3.it/milicchio/2011/11/mpi-xcode-and-lion/). Also, when generating the Xcode project from cmake, you may need to unset CC (`CC= `). If any `cmake` fails, you will have to remove the cmake cache file with `rm CMakeCache.txt`.

## Debugging your Model ##
The easiest way to debug your model is in sequential mode.  In that case, you may use your serial debugger of choice (gdb, Xcode, etc.)  However, if the problems do not show themselves under sequential runs, you must resort to a little more trickery.  This involves running your serial debuggers in an MPI-enabled environment.  See [here](http://www.open-mpi.org/faq/?category=debugging#serial-debuggers) for more information.  I like to run a slightly modified version of that command, e.g. 
*`mpirun -np 2 xterm -e emacs &`
Then, in each emacs window, you can run gdb and pass the appropriate command-line arguments and step through your program as you would normally.

''Chris tip:'' ` mpirun -np 2 xterm -e gdb ./ross/models/gates/gates`

## Working With Super Computers ##
https://ccni.rpi.edu/wiki/index.php/File_System