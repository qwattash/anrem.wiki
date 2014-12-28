## Setup

Setting up an ANREM project is easy enough. I assume that you are using git but a similar process can be followed with other vcs as well.

First assume that you have an empty project such as:
```
~/git/myproject$ ls
    README.md
```
The idea is to include anrem as a git submodule and setup git to track the master branch; the process is well explained in the [git docs](http://git-scm.com/book/en/Git-Tools-Submodules).
In the repository directory use the command:
```
~/git/myproject$ git submodule add -b master https://github.com/qwattash/anrem anrem
```
This will create a directory named "anrem" with all the anrem library inside.

The last step is to make anrem usable from the top level directory of your project, to do so copy the "integration_makefile" from the anrem directory into the main project directory.
```
~/git/myproject$ cp anrem/integration_makefile makefile
```
This will create a makefile similar to the one below:
```
#--- ~/git/myproject/makefile
# set base anrem path relative to the project directory
ANREM_BASE := ./anrem
# include anrem makefile
include anrem/makefile
```
Now you can start building the project using anrem; in the next section there is an introduction to the project tree organization and next the features offered by anrem are explained.
