### What is Amber?
Amber is a suite of biomolecular simulation programs. It began in the late 1970's, and is maintained by an active development community. (see website: http://ambermd.org/)

The term "Amber" refers to two things. First, it is a set of molecular mechanical force fields for the simulation of biomolecules (these force fields are in the public domain, and are used in a variety of simulation programs). Second, it is a package of molecular simulation programs which includes source code and demos.

Amber is designed to work with several simple types of force fields, although it is most commonly used with parametrizations developed by Peter Kollman,his co-workers and “descendents”. The traditional parametrization uses fixed partial charges, centered on atoms. 

| Molecule/Ion Type | Force Field |
| ----------------- | ----------- |
| protein	    | ff19SB      |
| DNA               |	OL15      |
| RNA               |	OL3       |
|carbohydrates	    | GLYCAM_06j  |
|lipids	            | lipids17|   | 
|organic molecules (usually ligands)|	gaff2 |
|ions	| match water |
|water model | tip3p, spc/e, tip4pew, and OPC |

This tutorial is designed to provide an introduction to molecular dynamics simulations with Amber. It is designed around AMBER Tools v14 and assumes that you have not used Linux or Amber before. It is designed for new users who want to learn about how to run Molecular Dynamics simulations. It does however assume that you have a machine with AmberTools v15, VMD and xmgrace correctly installed.