**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script is used to predict the protein-reactant complex structure by using the all-atom protein structure and the reactant binding information.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`mdtraj`](http://mdtraj.org/) | None | [`Amber (16+)`](http://ambermd.org/)<br>[`Autodock vina`](http://vina.scripps.edu/)<br>[`Autodock Tools`](http://autodock.scripps.edu/resources/adt) |

Source code can be found [here](https://git.psu.edu/yuj179/activation-energy-estimation-workflow/-/blob/master/docking/docking.py).

```mermaid
graph TD;
  A[All-atom protein structure] -->|One-by-one ligand docking| B(Raw protein-reactant complex)
  B-->|Refine protein-reactant complex by classic MD| C(Refined protein-reactant complex)
  C-->|Refine protein-reactant complex by QM/MM| D[Final protein-reactant complex]
```
**Figure 1**. Workflow diagram

#### 2. Syntax
```bash
docking.py <cntrl_file>
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| ppn | int | Total number of CPU processors used for this workflow. |
| adt_home | string | Path to the home directory of `Autodock Tools`. |
| protein_pdb_file | string | Path to the pdb file of the target protein. |
| ligand_file_1<br>ligand_file_2<br>... | string | Path to the .mol2 files of your reactants. The .mol2 file must be generated via `antechamber` (one of `Amber Tools`) with atomic charge assigned. (see the tutorial for `antechamber` [here](http://ambermd.org/tutorials/basic/tutorial4b/)) |
| box_center_1<br>box_center_2<br>... | triplet of float numbers | Cartesian coordinates (in &#8491;) of the box centers for ligand binding. Must be detected based on the structure and coordinates of `aa_ref_pdb` (`if_trimerize` = 0) or `trimer_ref_pdb` (`if_trimerize` = 1) using `Autodock Tools`. |
| box_dimension_1<br>box_dimension_2<br>... | triplet of float numbers | Binding box dimension (boundary lengths on x, y and z drictions; in &#8491;) for each ligand. Recommend to use `Autodock Tools` to detect the box dimension. |
| temp_seq_file | string | Path to a file that contains the Amber-style residue names with one residue at each line. Users can specify the protonation state of residues here by changing the residue name. |
| refine_reactant_restraints | string | Distance restraints to refine the reactant binding pose with classic MD. Each restraint must has the following format: ":residue_1@atom_1 :residue_2@atom_2 \[=\|>\|<\] ref_distance force_constant; ", where residue_* is the residue name or index; atom_* is the atome name; \[=\|>\|<\] is the restraint type and can be one of equals to (=), greater than (>) and less than (<) the reference distance; ref_distance is the reference distance in &#8491;; and force_constant is the force constant in kcal/mol/&#8491;<sup>2</sup>. |
| QM_reactant_restraints | string | Distance restraints to refine the reactant binding pose with QM/MM MD. The format is the same with `refine_reactant_restraints`. |
| qm_mask | string | The Amber mask string (see details [here](https://amberhub.chpc.utah.edu/atom-mask-selection-syntax/)) for selecting the QM region. |
| qm_charge | int | The net charge of the QM region. Must be an integer. |
| temperature | float | Temperature (in K) at which the all-atom simulations will be performed. |

#### 4. Examples of Control file
- To run the docking workflow for Luciferase:
```
protein_pdb_file = protein.pdb
adt_home = $SOFTWARE_HOME/MGLTools-1.5.6
ligand_file_1 = ../../../../setup/DLN.mol2
ligand_file_2 = ../../../../setup/ATP.mol2
box_center_1 = -55.035 28.474 -53.552
box_center_2 = -52.651 30.301 -59.924
box_dimension_1 = 6 6 18
box_dimension_2 = 10 12 12
refine_reactant_restraints =  :313@CA :DLN@O1 = 4.95 500; :247@CA :DLN@C8 = 3.99 500; :315@CA :DLN@S1 = 3.64 500; :339@CA :DLN@S1 = 4.46 500; :247@CA :DLN@N1 = 4.03 500; :247@CA :DLN@S2 = 4.03 500; :347@CA :DLN@S2 = 3.65 500; :316@CA :DLN@N2 = 4.38 500; :529@NZ :DLN@O3 = 2.85 500; :343@CA :DLN@O2 = 4.07 500; :422@CA :ATP@O2 = 5.66 500; :422@CA :ATP@O1 = 5.47 500; :339@CA :ATP@N3 = 4.50 500; :342@CA :ATP@P1 = 4.12 500; :199@CA :ATP@P2 < 6.00 500; :439@NZ :ATP@P3 < 6.00 500; :ATP@P1 :DLN@O2 < 3.00 500;
QM_reactant_restraints = :ATP@P1 :DLN@O2 < 3.00 10;
qm_mask =  (:ATP,DLN) | (:529 & (!@C,N,O,CA,H,HA))
qm_charge = -4

ppn = 24
temperature = 310.00
```

#### 5. Basic theory
After the all-atom structure of the monomer or multimer isrefined, the structure is then used to predict the ligand-binding poses using AutoDock vina. The docking boxes are set as the minimum box that covers each ligand presented in the crystal structure. The best binding pose (highest score) of each ligand is used to build the protein-ligand complex structure. 

The complex structure is then refined by running the following MD simulations: First, solvate the complex in TIP3P water molecules and neutralization ions; Second, run energy minimizations for 2000 steps with all Cα positions restrained using a force constant 100 kcal/mol/Å<sup>2</sup>, followed by running energy minimizations for 2000 steps with all Cα positions restrained using a force constant 5 kcal/mol/Å<sup>2</sup>; Third, heat the system to 310 K in the NVT ensemble with all Cα positions restrained using a force constant 3 kcal/mol/Å<sup>2</sup> for 20 ps; Forth, equilibrate the system in the NPT ensemble with all Cα positions restrained using a force constant 1 kcal/mol/Å<sup>2</sup> for 200 ps. A few distance restraints between ligands and surrounding residues are added to force the orientation of ligands the most native-like. The distance restraints for refining the binding poses of the reactants are set as following: If the reactant is co-crystalized in the crystal structure, some of the representative interactions are chosen and the distances are restrained to the exact value; and if the reactant is not presented in any crystal structure, the possible interactions are obtained from literatures or inferred theoretically and the distances are restrained less than an expected value. The distance restraint force constant is stepwise increased to 500 kcal/mol/Å<sup>2</sup> in the first 100 ps and kept 500 kcal/mol/Å<sup>2</sup> in the later 100 ps; Finally, the refined complex structure is obtained after running a classical energy minimization for 2000 steps, followed by a QM/MM energy minimization for 5000 steps with the distance restraints between ligands and catalytic residues. The distance restraint force constant is stepwise increased to 10 kcal/mol/Å<sup>2</sup> in the first 2500 steps and kept 10 kcal/mol/Å<sup>2</sup> in the later 2500 steps.