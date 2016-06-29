# General idea
The main idea behind ANREM is to split a project into submodules and let the library do the hard work of importing the module hierarchy to the top-level makefile. The goal is to remove the need for recursive make solutions and favour a modular approach in directory layout and subproject/subtree integration.

## Project directory layout
The directory layout of the project is not fixed, the only requirement is that the top-level directory contains the anrem __integration_makefile__ and the __project.mk__ top-level file for user-defined global settings.
The following is a simple source tree with three modules that ideally produce two different executables sharing some core code.
```
project_root
|    makefile
|    project.mk
|    src
|    |
|    └───
```