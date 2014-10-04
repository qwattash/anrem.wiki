## Setup

Setting up an ANREM project is easy enough. I assume that you are using git but a similar process can be followed with other cvs as well.

First assume that you have an empty project such as:
```shell
~/git/myproject$ ls
README.md
```
The idea is to include anrem as a git submodule and setup git to track the master branch; the process is well explained in the [git docs](http://git-scm.com/book/en/Git-Tools-Submodules).
In the repository directory use the command:
```shell
~/git/myproject$ git submodule add https://github.com/qwattash/anrem anrem
```
This will create a directory named "anrem" with all the anrem library inside.
The last step is to create symlinks in your project that point to anrem/makefile and anrem/mk, the project is now ready to be built using anrem.
