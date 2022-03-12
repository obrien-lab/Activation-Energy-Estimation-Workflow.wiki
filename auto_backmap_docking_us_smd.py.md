**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script automatically runs the workflow (see Fig. 1) for estimating the activation free energy barrier height and the substrate binding affinity for a coarse-grained protein structure.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`mdtraj`](http://mdtraj.org/) | [`backmap.py`](https://git.psu.edu/yuj179/cg_simtk_protain_folding#6-backmapping-from-coarse-grained-model-to-all-atom-model)<br>[`auto_backmap_docking.py`](./auto_backmap_docking.py)<br>[`run_ess_us.py`](./run_ess_us.py)<br>[`run_smd.py`](./run_smd.py) | [`Amber (16+)`](http://ambermd.org/)<br>[`Autodock vina`](http://vina.scripps.edu/)<br>[`Autodock Tools`](http://autodock.scripps.edu/resources/adt)<br>[`wham`](http://membrane.urmc.rochester.edu/?page_id=126)<br>[`SymmDock`](http://bioinfo3d.cs.tau.ac.il/SymmDock) |

Source code can be found [here](https://git.psu.edu/yuj179/activation-energy-estimation-workflow/-/blob/master/auto_backmap_docking_us_smd.py).

```mermaid
graph TD;
  A[Coarse-grained protein structure] -->|Backmapping| B(All-atom monomer structure)
  B-->|Trimerization, if needed| C(All-atom trimer structure)
  B-->|Substrate docking| D(Protein-reactant complex)
  C-->|Substrate docking| D
  D-->|QM/MM umbrella sampling simulations| E[Activation free energy barrier height]
  D-->|Adaptive steered molecular dynamics| F[Substrate binding affinity]
```
**Figure 1**. Workflow diagram

#### 2. Syntax
```bash
auto_backmap_docking_us_smd.py <cntrl_file>
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| tpn | int | Total number of CPU processors used for the workflow. |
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
| if_us | 0 or 1 | 0: Run umbrella sampling; 1: Not run umbrella sampling. |
| us_reaction_coordinate | string | The string to specify the reaction coordinates used in umbrella sampling. The reaction coordinates are restrained by the genereralized distance restraint, which applies a restraint on a linear combination of up to 4 distances (at least 2 distances). The string must has the following format for each distance: ":residue_1@atom_1 :residue_2@atom_2 weight; ", where residue_* is the residue name or index; atom_* is the atome name; and weight is the weight of this distance in the linear combination. |
| us_rc_list | list of float numbers | A list of reaction coordinate values (the target value of the genereralized distance restraint at each umbrella window) seperated by a white space. |
| us_min_step | int | Number of steps for the QM/MM energy minimization at each window. |
| us_sampling_step | int | Number of steps for the QM/MM umbrella sampling at each window. |
| us_force_constant | float | The force constant (in kcal/mol/&#8491;<sup>2</sup>) of the genereralized distance restraint on the reaction coordinates. |
| wham_exec | string | The path to `wham` used to estimate PMF using umbrella sampling data. |
| wham_rc_interval | float | The interval (in &#8491;) for the reaction coordinates that will be used to estimate PMF via `wham`. |
| extra_restraint | string | Extra distance restraints to apply on the system during umbrella sampling. Must be in the same format with `refine_reactant_restraints`. |
| position_restraint | string | Position restraints to apply on the system during umbrella sampling. Must be in the follwing format: "amber_mask force_constant", where amber_mask is the Amber mask string (see details [here](https://amberhub.chpc.utah.edu/atom-mask-selection-syntax/)) for selecting the restrained atoms and force_constant is the restraint force constant in kcal/mol/&#8491;<sup>2</sup>. |
| if_smd | 0 or 1 | 0: Not run ASMD simulations for binding affinity estimation; 1: Run ASMD simulations. |
| cpptraj_exec | string | The path to `cpptraj` (one of `Amber Tools`). |
| num_smd_replica | int | Number of ASMD replicas for each ASMD stages. |
| num_smd_stage | int | Number of ASMD stages. |
| pull_length | float | Total pulling length in &#8491; for the ASMD simulations. |
| pull_force_constant | float | Pulling force constant in kcal/mol/&#8491;<sup>2</sup> for the ASMD simulations. |
| smd_steps_per_stage | int | Number of simulation steps per stage for the ASMD simulations. This determines how fast your ligands will be pulled away from the binding site. |
| smd_ligand_idx_1<br>smd_ligand_idx_2<br>... | list of int | Indices (start from 0; have the same order of `ligand_file_*`) for the ligands that will be reserved in the system for ASMD simulation 1, 2, .... |
| pull_lig_mask_1<br>pull_lig_mask_2<br>... | string | Amber mask string (see details [here](https://amberhub.chpc.utah.edu/atom-mask-selection-syntax/)) for the ligand atoms whose center of mass will be used as one point of the pulling force vector. The pulling force will be applied on `pull_lig_mask_*` with the direction from `pull_prot_mask_*` to `pull_lig_mask_*`. |
| pull_prot_mask_1<br>pull_prot_mask_2<br>... | string | Amber mask string (see details [here](https://amberhub.chpc.utah.edu/atom-mask-selection-syntax/)) for the protein atoms whose center of mass will be used as one point of the pulling force vector. The pulling force will be applied on `pull_lig_mask_*` with the direction from `pull_prot_mask_*` to `pull_lig_mask_*`. |


#### 4. Examples of Control file
- To run the entire work flow for CAT III:
```
tpn = 20

aa_ref_pdb = ../../../setup/3cla_model.pdb
cg_psf_file = ../../../setup/3cla_m_clean_ca.psf
cg_traj_file = ../../../setup/fast_sampled_traj.dcd
frame_sel = 30

temperature = 310.0

if_trimerize = 1
trimer_ref_pdb = ../../../setup/3cla_model_3.pdb

adt_home = $SOFTWARE_HOME/MGLTools-1.5.6

temp_seq_file = ../../../setup/temp_seq.dat

ligand_file_1 = ../../../setup/CLM.mol2
box_center_1 = -1 14.6 11.2
box_dimension_1 = 14 14 14
ligand_file_2 = ../../../setup/ACO.mol2
box_center_2 = -2.062 16 30
box_dimension_2 = 15 15 30

refine_reactant_restraints = :402@NE2 :CLM@O1 = 2.830 500; :402@NE2 :CLM@N2 = 8.750 500; :402@NE2 :CLM@C6 = 5.450 500; :402@NE2 :CLM@C2 = 4.020 500; :402@NE2 :CLM@C4 = 7.270 500; :402@NE2 :CLM@O5 = 5.650 500; :402@CG :CLM@O1 = 4.940 500; :402@CG :CLM@N2 = 9.180 500; :402@CG :CLM@C6 = 6.680 500; :402@CG :CLM@C2 = 5.800 500; :402@CG :CLM@C4 = 8.720 500; :402@CG :CLM@O5 = 7.400 500; :402@ND1 :CLM@O1 = 4.890 500; :402@ND1 :CLM@N2 = 10.090 500; :402@ND1 :CLM@C6 = 7.290 500; :402@ND1 :CLM@C2 = 5.970 500; :402@ND1 :CLM@C4 = 8.790 500; :402@ND1 :CLM@O5 = 7.750 500; :CLM@O1 :ACO@C22 < 3.000 500; :402@NE2 :ACO@S1 < 3.000 500; :402@ND1 :406@OD1 = 3.380 500; 
QM_reactant_restraints = :402@NE2 :CLM@O1 < 2.830 10; :CLM@O1 :ACO@C22 < 3.000 10; :402@NE2 :ACO@S1 < 3.000 10; :402@ND1 :406@OD1 < 3.000 10;

qm_mask = (:CLM) | (:ACO@C4,H6,H7,C3,O16,N1,H5,C2,H3,H4,C1,H1,H2,S1,C22,O17,C23,H36,H37,H38) | (:402 & (!@C,N,O,CA,H,HA)) | (:406 & (!@C,N,O,CA,H,HA)) 
qm_charge = -1

if_us = 1
us_reaction_coordinate = :CLM@O1 :ACO@C22 -1.0; :ACO@C22 :ACO@S1 1.0;
us_rc_list = -2.0 -1.8 -1.6 -1.4 -1.2 -1.0 -0.9 -0.8 -0.7 -0.6 -0.5 -0.4 -0.3 -0.2 -0.1 0.0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1.0 1.2 1.4 1.6 1.8 2.0 
us_min_step = 1000
us_sampling_step = 20000
us_force_constant = 250
wham_exec = $SOFTWARE_HOME/aa_software/wham/wham/wham
wham_rc_interval = 0.02

if_smd = 1
num_smd_replica = 5
num_smd_stage = 4
pull_length = 50
pull_force_constant = 100
smd_ligand_idx_1 = 0
pull_lig_mask_1 = resname CLM and name O1
pull_prot_mask_1 = residue 402 and name CA
smd_ligand_idx_2 = 1
pull_lig_mask_2 = resname ACO and (name S1 or name N7)
pull_prot_mask_2 = residue 402 and name CA
smd_steps_per_stage = 200000
cpptraj_exec = cpptraj
```