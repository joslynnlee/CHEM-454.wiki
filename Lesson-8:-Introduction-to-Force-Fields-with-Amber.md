### What is Amber?

Amber is a suite of biomolecular simulation programs. It began in the late 1970's, and is maintained by an active development community. (see website: http://ambermd.org/)

AMBER stands for Assisted Model Building and Energy Refinement. It refers not only to the molecular dynamics programs, but also a set of force fields that describe the potential energy function and parameters of the interactions of biomolecules.

In order to run a Molecular Dynamics simulation in Amber, each molecule's interactions are described by a molecular force field. The force field has specific parameters defined for each molecule.

Amber is designed to work with several simple types of force fields, although it is most commonly used with parametrization developed by Peter Kollman, his co-workers and “descendents”. The traditional parametrization uses fixed partial charges, centered on atoms. 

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

More information on force fields (http://ambermd.org/AmberModels.php)

### Starting in Amber

This tutorial is designed to provide an introduction to molecular dynamics (MD) simulations with Amber. It is designed around AMBER Tools v14 and assumes that you have not used Linux or Amber before. It is designed for new users who want to learn about how to run Molecular Dynamics simulations. It does however assume that you have a machine with AmberTools v15, VMD and xmgrace correctly installed.

**sander** is the basic MD engine of Amber. pmemd is the high performance implementation of the MD engine that contains a subset of features of sander. pmemd can also be run with acceleration from graphics processing units (GPU).

In order to run an MD simulation with sander or pmemd, three key files are needed:

parm7 - The file that describes the parameter and topology of the molecules in the system
rst7 - The file that describes the initial molecular coordinates of the system
mdin - The file that describes the settings for the Amber MD engine

### Running Amber

1. Open the Terminal (in Mac or Linux).
2. Let's create a directory (folder) in the Desktop Directory `Amber`. First, see where you are in your directory:
```bash
pwd
```
2. You may be in the home directory. You will need to navigate to the `Desktop` and into `Amber:
```bash
cd Desktop/Amber
```
3. Now make a new directory called `Practice-yourinitials-todaysdate`. I usually list the year-month-date when writing files as the year changes the last verses month and day.
```bash
mkdir Practice-JL-200927
```
4. Type `ls` to see if the new directory has been created.
```bash
ls 
```
5. Now change in into your new directory:
```bash
cd  Practice-JL-200927
```

## Prepare topology and coordinate files

6. We must start the program `Amber`. To see what environment we can run Amber, we can type
```bash
conda env list
```
7. To activate the new environment, type in
```bash
conda activate AmberTools21
```

For this first practice, we can build an ![alanine dipeptide](https://github.com/joslynnlee/CHEM-454/blob/main/images-amber-lesson8/Alanine_Dipeptide_2D.png) as an alanine amino acid capped with an acetyl group on the N-terminus and n-methylamide on the C-terminus. 

In order to build and solvate this molecule, you will need to start xLEaP. xLEaP has another command line interface and simple molecular graphics for building the system topology and define parameters for the molecules.

8. Start xLEaP now with the xleap command.
```bash
xleap
```

9. You should see a new window like this:
![](https://github.com/joslynnlee/CHEM-454/blob/main/images-amber-lesson8/xLEaP_Terminal.png)

**Warning:**
Do NOT click the "X" on any LEaP window. It will quit LEaP entirely.

**Note:**
At this point it's a good idea to turn Num Lock off for the menus to work.

### Load a protein and nucleic acid force field
A MD force field is the the Hamiltonian (potential energy function) and the related parameters that describe the intra- and intermolecular interactions between the molecules in the system. In MD, the Hamiltonian is integrated to describe the forces and velocities of the molecules.

The basic form of the Amber Hamiltonian is:
![](https://github.com/joslynnlee/CHEM-454/blob/main/images-amber-lesson8/Amber_Hamiltonian.png)

In order to run a molecular dynamics simulation, we need to load a force field to describe the potential energy of alanine dipeptide. 

We will use the AMBER force field **FF14SB** for proteins and nucleic acids. FF14SB is based off FF12SB, an updated version of FF99SB, which in turn was based on the original Amber Cornell et al (1995) [ff94] force field. The most significant changes to the FF14SB force field included updated torsion terms for the protein Phi-Psi angles and refits of the torsion terms for side chains. Together these improved the estimation of alpha helices in these molecules.

11. Now load the FF14SB force field in the xLEaP window:
```bash
> source leaprc.protein.ff14SB
```

### Build alanine dipeptide
We can build an alanine dipeptide as an alanine amino acid capped with an acetyl group on the N-terminus and n-methylamide on the C-terminus. After we loaded the force field ff14SB, xLEaP now has these "units" available to build into a molecule. The sequence command will create a new unit from the available units and connect them together.

12. Use sequence to create a new unit called foo out of the ACE, ALA, and NME units. Note that the ">" indicates the command line in xLEaP.

```bash
> foo = sequence { ACE ALA NME }
```

13. Now you have a single alanine dipeptide molecule stored in the unit `foo`. xLEaP provides a very basic editor to examine and change units and molecules. To examine the structure of the alanine dipeptide molecule. Use the edit command to view the structure.

```bash
> edit foo
```

From here, you can examine the topology, structure, atom names, atom types, and partial charges of the molecule. Basic editing of the molecule is also possible. Warning: Do NOT click the "X" to close this window. It will exit xLEaP. To close this window, use Unit -> Close.

### Solvate alanine dipeptide

The next step to prepare this alanine dipeptide system is to solvate the molecule with explicit water molecules. In this simulation we will use add TIP3P water molecules to the system.
In this type of simulation, the system has periodic boundary conditions, meaning that molecules that exit one side of the system will wrap to the other side of the system. It is important that the periodic box is large enough, i.e. there is enough water surrounding alanine dipeptide, so that the alanine dipeptide molecule does not interact with its periodic images.

There are many water models available for MD simulations. However, for this tutorial we will use the TIP3P water model for this simulation.

14. Solvate the system with the `solvatebox` command.
```bash
> source leaprc.water.tip3p
```

```bash
> solvatebox foo TIP3PBOX 10.0
```