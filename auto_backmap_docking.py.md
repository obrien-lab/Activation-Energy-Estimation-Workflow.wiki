**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script automatically runs the workflow (see Fig. 1) to predict the protein-reactant complex structure for a coarse-grained protein structure.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`mdtraj`](http://mdtraj.org/) | [`backmap.py`](https://git.psu.edu/yuj179/cg_simtk_protain_folding#6-backmapping-from-coarse-grained-model-to-all-atom-model)<br>[`trimerization.py`](./trimerization.py)<br>[`docking.py`](./docking.py) | [`Amber (16+)`](http://ambermd.org/)<br>[`Autodock vina`](http://vina.scripps.edu/)<br>[`Autodock Tools`](http://autodock.scripps.edu/resources/adt)<br>[`SymmDock`](http://bioinfo3d.cs.tau.ac.il/SymmDock) |

Source code can be found [here](https://git.psu.edu/yuj179/activation-energy-estimation-workflow/-/blob/master/docking/auto_backmap_docking.py).

```mermaid
graph TD;
  A[Coarse-grained protein structure] -->|Backmapping| B(All-atom monomer structure)
  B-->|Trimerization, if needed| C(All-atom trimer structure)
  B-->|Substrate docking| D[Protein-reactant complex]
  C-->|Substrate docking| D
```
**Figure 1**. Workflow diagram

#### 2. Syntax
```bash
auto_backmap_docking.py <cntrl_file>
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| ppn | int | Total number of CPU processors used for the workflow. |
| aa_ref_pdb | string | Path to the template pdb file of the all-atome native protein that will be used to do bakmapping. |
| cg_psf_file | string | Path to the .psf file of the CG protein. |
| cg_traj_file | string | Path to the .dcd trajectory file of the CG simulation. |
| frame_sel | int | Frame index (start from 0) at which the target CG structure will be obtained. |
| temperature | float | Temperature (in K) at which the all-atom simulations will be performed. |
| if_trimerize | 0 or 1 | 0: not predict the trimer structure, the monomer will be used for docking;<br>1: predict the trimer structure that will be used for docking. |
| trimer_ref_pdb | string | Path to the native trimer pdb file that will be used as a template for trimer prediction. This will be omitted if you do not want to predict trimer structure. |
| adt_home | string | Path to the home directory of `Autodock Tools`. |
| ligand_file_1<br>ligand_file_2<br>... | string | Path to the .mol2 files of your reactants. The .mol2 file must be generated via `antechamber` (one of `Amber Tools`) with atomic charge assigned. (see the tutorial for `antechamber` [here](http://ambermd.org/tutorials/basic/tutorial4b/)) |
| box_center_1<br>box_center_2<br>... | triplet of float numbers | Cartesian coordinates (in &#8491;) of the box centers for ligand binding. Must be detected based on the structure and coordinates of `aa_ref_pdb` (`if_trimerize` = 0) or `trimer_ref_pdb` (`if_trimerize` = 1) using `Autodock Tools`. |
| box_dimension_1<br>box_dimension_2<br>... | triplet of float numbers | Binding box dimension (boundary lengths on x, y and z drictions; in &#8491;) for each ligand. Recommend to use `Autodock Tools` to detect the box dimension. |
| refine_reactant_restraints | string | Distance restraints to refine the reactant binding pose with classic MD. Each restraint must has the following format: ":residue_1@atom_1 :residue_2@atom_2 \[=\|>\|<\] ref_distance force_constant; ", where residue_* is the residue name or index; atom_* is the atome name; \[=\|>\|<\] is the restraint type and can be one of equals to (=), greater than (>) and less than (<) the reference distance; ref_distance is the reference distance in &#8491;; and force_constant is the force constant in kcal/mol/&#8491;<sup>2</sup>. |
| QM_reactant_restraints | string | Distance restraints to refine the reactant binding pose with QM/MM MD. The format is the same with `refine_reactant_restraints`. |
| qm_mask | string | The Amber mask string (see details [here](https://amberhub.chpc.utah.edu/atom-mask-selection-syntax/)) for selecting the QM region. |
| qm_charge | int | The net charge of the QM region. Must be an integer. |
| temp_seq | string | Path to a file that contains the Amber-style residue names with one residue at each line. Users can specify the protonation state of residues here by changing the residue name. |

#### 4. Examples of Control file
- To run the entire workflow for DHFR:
```
ppn = 24
aa_ref_pdb = ../../../../setup/4kjk_model_clean.pdb
cg_psf_file = ../../../../setup/4kjk_model_clean_ca.psf
cg_traj_file = ../../../../setup/fast_sampled_traj.dcd
frame_sel = 15
temperature = 310.00
temp_seq = ../../../../setup/temp_seq.dat
adt_home = $SOFTWARE_HOME/MGLTools-1.5.6
ligand_file_1 = ../../../../setup/NPH.mol2
ligand_file_2 = ../../../../setup/THF.mol2
box_center_1 = 4.333 6.861 -16.028
box_center_2 = 0.861 -3.250 -6.861
box_dimension_1 = 15 20.25 7.5
box_dimension_2 = 7.5 10.5 12
refine_reactant_restraints =  :78@CA :NPH@N5 = 4.93 500; :44@CZ :NPH@P3 = 4.09 500; :98@CZ :NPH@O13 = 3.18 500; :46@OG1 :NPH@O10 = 2.70 500; :49@OG :NPH@O2 = 3.71 500; :7@CA :NPH@N1 = 4.01 500; :27@CG :THF@N5 = 3.54 500; :6@CA :THF@N4 = 3.63 500; :28@CA :THF@C1 = 4.32 500; :57@CZ :THF@C5 = 3.80 500; :THF@C14 :NPH@C3 = 3.19 500;
QM_reactant_restraints = :27@CG :THF@N5 = 3.54 10; :THF@C14 :NPH@C3 = 3.19 10;
temp_seq_file = ../../../../setup/temp_seq.dat
qm_mask =  (:NPH@C11,H14,H15,C10,H13,C9,H11,O3,H12,C8,H9,O2,H10,C7,H8,O4,N2,C1,H1,C2,H2,C3,H3,H4,C4,C6,H7,C5,O1,N1,H5,H6) | (:THF@C7,C8,H8,C9,H9,C12,C11,H11,C10,H10,N2,H12,C13,H13,H14,C14,C19,H19,H20,N7,H18,C18,C15,N3,H21,C16,O4,N4,H15,C17,N6,N5,H16,H17) | (:27 & (!@C,N,O,CA,H,HA))
qm_charge = 0
```