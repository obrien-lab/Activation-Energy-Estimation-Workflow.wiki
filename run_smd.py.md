#### 1. Introduction
This script is used to run ASMD simulations[[1]](#1) for a given protein-reactant complex to estimate the binding affinity ![equation](https://latex.codecogs.com/svg.image?\inline&space;\Delta&space;G_{\text{bind}}).

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`mdtraj`](http://mdtraj.org/) | None | [`Amber (16+)`](http://ambermd.org/) |

Source code can be found [here](../blob/master/smd/run_smd.py).

![workflow](https://mermaid.ink/svg/pako:eNpdkE1Ow0AMRq9izapIzQWChNQ2sEAKihR2TRdm4rSjzk_weASh6d2ZoMKCnS2_78n2RenQkyrVkXE8wWt133mAzb7hIGR8wYRa0Avo4EZLnwcoioe5YSpGDppiNP4IdTXDdtUKsixtFE5aEhMMgWHT1hVE45JFMcHfLf7tIvk3iDPsVi_BF_SejDVvbJKDMVm7KD8Cn3-SuyX5jPw1-Xg2kFm0RqYZqn1TP0EYQE70F7vteFBr5Ygdmj5felk8ncqco06VuexpwGSlU52_ZjSNPQo99kYCq3JAG2mtMEloJ69Vma-jX6gymB_nbtT1G4O2dWI)

**Figure 1**. Workflow diagram

#### 2. Syntax
```bash
run_smd.py <cntrl_file>
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| top | string | Path to the Amber .prmtop file of the input system topology. |
| cor | string | Path to the Amber .ncrst file of the input system coordinates. |
| ppn | int | Total number of CPU processors used for the workflow. |
| ligand_file_1<br>ligand_file_2<br>... | string | Path to the .mol2 files of your reactants. The .mol2 file must be generated via `antechamber` (one of `Amber Tools`) with atomic charge assigned. (see the tutorial for `antechamber` [here](http://ambermd.org/tutorials/basic/tutorial4b/)) |
| n_replica | int | Number of ASMD replicas for each ASMD stages. |
| n_stage | int | Number of ASMD stages. |
| new_sys_mask | string | The Amber mask string (see details [here](https://amberhub.chpc.utah.edu/atom-mask-selection-syntax/)) for selecting the atoms from `top` to create a new system (subset) for ASMD simulations. |
| force_constant | float | Pulling force constant in kcal/mol/&#8491;<sup>2</sup> for the ASMD simulations. |
| dist_restraints | string | The MDTRAJ style selection string (see details [here](http://mdtraj.org/1.9.3/atom_selection.html#introduction)) for selecting two groups of atoms (seperated by ";") where the distance restraint will be applied for ASMD simulations. |
| temp | float | Temperature (in K) at which the all-atom simulations will be performed. |
| pull_length | float | Total pulling length in &#8491; for the ASMD simulations. |
| steps_per_stage | int | Number of simulation steps per stage for the ASMD simulations. This determines how fast your ligands will be pulled away from the binding site. |
| cpptraj_exec | string | The path to `cpptraj` (one of `Amber Tools`). |

#### 4. Examples of Control file
- To run the entire workflow for CAT III:
```
top = ../auto_backmap_docking/complex.prmtop
cor = ../auto_backmap_docking/reactant_complex.ncrst
n_replica = 5
n_stage = 4
ppn = 4
lig_file = ../../../../setup/DLN.mol2
new_sys_mask = :DLN | :1-550
force_constant = 100.000000
dist_restraints = resname DLN and (name C1 or name C10); residue 245 and name CA
temp = 310.000000
pull_length = 50.000000
steps_per_stage = 200000
cpptraj_exec = cpptraj
```

#### 5. Basic theory
The ASMD tutorial can be found [here](https://ambermd.org/tutorials/advanced/tutorial26/index.htm).

#### 6. References

<a id="1">[1]</a>: Ozer, G., Valeev, E. F., Quirk, S., & Hernandez, R. (2010). Adaptive steered molecular dynamics of the long-distance unfolding of neuropeptide y. Journal of chemical theory and computation, 6(10), 3026-3038. https://doi.org/10.1021/ct100320g


