## Getting started
ROSS can be installed quickly by following these simple steps:
- Download the source:

  `git clone https://github.com/carothersc/ROSS.git`

- Create a new ross-build directory:

  `mkdir ross-build`

- Change directories to ross-build:

  `cd ross-build`

- We use [CMake](http://www.cmake.org) to build ROSS.  **Make sure it is installed.** Then do one of:
 - To build ROSS with ROSS models as most students will do, run the commands:

   `cmake -DROSS_BUILD_MODELS=ON ../ROSS`

   `make`

 - Or if you would prefer to build ROSS without the models, run the build-script shell script, located within the rossnet directory:

  `../ROSS/build-script`

- *Optional* Test the build

   `make test` **All of the tests should pass**

Once everything has built correctly, we can construct a simple model as an example on how to use the ROSS framework.  Continue on to the section [[Constructing the Model]] or you can jump straight to the section [[Running the Simulator]] and skip a little background on developing models.

## Common Issues
- If MPI cannot be found by CMake, a workaround is to set the environment variable `CC=mpicc` (or the name of the mpi compiler on your system) before running the cmake command.

## Running on [CCNI Blue Gene](https://ccni.rpi.edu/wiki/index.php/16_Rack_CCNI_Blue_Gene)
- Login to the landing pad
- Change to your project directory on either the large or small 
- Download the source from git hub using [these directions](http://gonsie.com/notes/bgq-git-repos.html)

- Login to the Front End Node

  `ssh fen`

- Change to the directory you downloaded ROSS to
- Create and change to a build directory

  `mkdir ross-build`

  `cd ross-build`

- If using the BGQ:

  `module load xl` (must be done before the next step)

- Set the following variables

  `PATH=$PATH:/gpfs/small/RSNT/shared/usr/local/bin`

- Build using cmake (try cmake28 on the Q)

  `cmake ../ROSS`

  `make -j 12`

- Create a run file

```
#!/bin/sh
mpirun -np 1024 -mode VN -cwd /gpfs/large/RSNT/RSNTgons/rossnet-build/ross/models/gates gates --synch=2 --end=100
```

- Submit your job

  `sbatch -p bigmem --nodes 512 ./runfile.sh`

- Check up on your submitted jobs

  `squeue`

- See how your job is running, *note:* command never terminates, even if job completes

  `tail -f slurm-JOBID.out`

- Cancel a job

  `scancel jobid`