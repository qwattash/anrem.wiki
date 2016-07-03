# General idea
The main idea behind ANREM is to split a project into submodules and let the library do the hard work of importing the module hierarchy to the top-level makefile. The goal is to remove the need for recursive make solutions and favour a modular approach in directory layout and subproject/subtree integration.

## Project directory layout
The directory layout of the project is not fixed, the only requirement is that the top-level directory contains the anrem __integration_makefile__ (renamed as __makefile__) and the __project.mk__ top-level file for user-defined global settings.
The following is a simple source tree with three modules that ideally produce two different executables sharing some core code.
```
project_root
|    makefile
|    project.mk
└─── src
|    └─── core
|    |     |     module.mk
|    |     |     core.c
|    |
|    └─── tool_a
|    |     |     module.mk
|    |     |     tool_a.c
|    |
|    └─── tool_b
|          |     module.mk
|          |     tool_b.c
```
There is no predefined way of building the module hierarchy, anrem has been designed with flexibility in mind on this side, however a suggested way to organise the code is to follow a general idea of modularity similar to packages that can be found, for instance, in python projects. That said, any layout can be used, including a single __module.mk__ that defines targets for everything.