There are many small differences between SR and ROSS.
For the most part, model developers will have to make very few modifications in order to work with SR.

# Small Changes

## The Directory Hierarchy

In SR, there are two top level directories: core and models.
The core directory holds all of the ROSS code.
The model directory holds all the models, each in its own directory.
By default, the model directories searched by CMake, but ignored by git.

## CMake Changes

Currently, SR uses a config.h file, instead of command line -D flags.
To find this file when compiling, you must use the command `INCLUDE_DIRECTORIES(${ROSS_BINARY_DIR})` before you `ADD_EXECUTABLE`.
This allows two things:
- the model directory is now placed outside of the core directory
- multiple build configurations can exist at once (that is, builds happen outside of the source tree).


## Sub-Modules

The SR repository makes use of git-submodules.
[This page](http://git-scm.com/book/en/Git-Tools-Submodules) has a great description of what submodules are and how to use them.
There are currently three submodules linked from the SR repo:
- [GetGitRevision](https://github.com/rpavlik/cmake-modules) is used to print the current Git revision during the start of a simulation.
- [gonsie/SR-model](http://github.com/gonsie/SR-model) is a template model for developers to start with.
- [gonsie/RIO](http://github.com/gonsie/RIO) is a work-in-progess I/O and checkpointing system for ROSS.


### Using Submodules

To make use of the included submodules, you must run the `git submodule init` command followed by the `git submodule update`.

# Major Changes

## Setting LP Type

Currently, ROSS requires each LP to define its type by a call to the tw_lp_settype function. 
SR has added some functionality to better handle LP types.
A summary of these changes can be seen in [this commit](https://github.com/gonsie/SR/commit/55edb02a9405424c36dbfa3b7b451c489430164c), and it can be used by models with one LP type via [this functionality](https://github.com/gonsie/SR/commit/009c4dcf6cf105adbefbe3a019c82f3a35068a7f).
See [this wiki page](tw_lp_setup_types) for how to add this to a model.

# Unsupported "Features"

ROSS has become crufty.
To shrink the repository, many of the old files have been removed.
This may have removed some functionality.