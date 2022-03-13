#### 1. Introduction
This script is used to run umbrella sampling on the given reaction coordinates in conjunction with the QM/MM simulation technique for activation free energy barrier height (![equation](https://latex.codecogs.com/svg.image?\inline&space;\Delta&space;G^{\ddagger})) estimation.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`mdtraj`](http://mdtraj.org/) | None | [`Amber (16+)`](http://ambermd.org/)<br>[`wham`](http://membrane.urmc.rochester.edu/?page_id=126) |

Source code can be found [here](https://git.psu.edu/yuj179/activation-energy-estimation-workflow/-/blob/master/umbrella_sampling/run_ess_us.py).

![workflow](https://mermaid.ink/svg/pako:eNpFkMFKw0AQhl9l2FOFFu8RhLYR9BBQLHhoephmJ8lAdrdMJtba9N2dBqu3gfn5_m_m7KrkyWWuETy0sMkfygiw3L5KUuK4EMJKMSpUKRw6-trBYvE4vhX3RQEUSZoTBI4c-BuVU-xHWM1eIitjB73KUOkgBHUSMFALQ9gLdR3CkaNPx7tr2eqf-Lfu0do4NiOsZxsOBD2JIXtINUxK1mVKSTxHVOon0PoK-nheFiPk26VlPicnqIXoJrtHESaBlrhpdefmLpAEZG8vOF8hpdOWApUus9FTjUOnpSvjxaLDwVvZk2dN4rLafGjucND0foqVy-xcuoVyRvto-E1dfgCSGn40)

**Figure 1**. Workflow diagram

#### 2. Syntax
```bash
run_ess_us.py <cntrl_file>
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| top | string | Path to the Amber .prmtop file of the input system topology. |
| reactant_cor | string | Path to the Amber .ncrst file of the input system coordinates. |
| np | int | Total number of CPU processors used for the workflow. |
| temp | float | Temperature (in K) at which the all-atom simulations will be performed. |
| qm_mask | string | The Amber mask string (see details [here](https://amberhub.chpc.utah.edu/atom-mask-selection-syntax/)) for selecting the QM region. |
| qm_charge | int | The net charge of the QM region. Must be an integer. |
| reaction_coordinate | string | The string to specify the reaction coordinates used in umbrella sampling. The reaction coordinates are restrained by the genereralized distance restraint, which applies a restraint on a linear combination of up to 4 distances (at least 2 distances). The string must has the following format for each distance: ":residue_1@atom_1 :residue_2@atom_2 weight; ", where residue_* is the residue name or index; atom_* is the atome name; and weight is the weight of this distance in the linear combination. |
| rc_list | list of float numbers | A list of reaction coordinate values (the target value of the genereralized distance restraint at each umbrella window) seperated by a white space. |
| min_step | int | Number of steps for the QM/MM energy minimization at each window. |
| sampling_step | int | Number of steps for the QM/MM umbrella sampling at each window. |
| force_constant | float | The force constant (in kcal/mol/&#8491;<sup>2</sup>) of the genereralized distance restraint on the reaction coordinates. |
| if_wham | 0 or 1 | 0: Not run WHAM to get PMF after umbrella sampling; 1: Run WHAM to get PMF after umbrella sampling. Default is 1. |
| only_wham | 0 or 1 | 0: Run the entire workflow; 1: Only run WHAM to get PMF after umbrella sampling. Default is 0. |
| wham_exec | string | The path to `wham` used to estimate PMF using umbrella sampling data. |
| wham_rc_interval | float | The interval (in &#8491;) for the reaction coordinates that will be used to estimate PMF via `wham`. |
| extra_restraint | string | Extra distance restraints to apply on the system during umbrella sampling. Each restraint must has the following format: ":residue_1@atom_1 :residue_2@atom_2 \[=\|>\|<\] ref_distance force_constant; ", where residue_* is the residue name or index; atom_* is the atome name; \[=\|>\|<\] is the restraint type and can be one of equals to (=), greater than (>) and less than (<) the reference distance; ref_distance is the reference distance in &#8491;; and force_constant is the force constant in kcal/mol/&#8491;<sup>2</sup>. |
| position_restraint | string | Position restraints to apply on the system during umbrella sampling. Must be in the follwing format: "amber_mask force_constant", where amber_mask is the Amber mask string (see details [here](https://amberhub.chpc.utah.edu/atom-mask-selection-syntax/)) for selecting the restrained atoms and force_constant is the restraint force constant in kcal/mol/&#8491;<sup>2</sup>. |

#### 4. Examples of Control file
- To run the entire workflow for CAT III:
```
top = ../auto_backmap_docking/complex.prmtop
reactant_cor = ../auto_backmap_docking/reactant_complex.ncrst
np = 20
qm_mask =  (:CLM) | (:ACO@C4,H6,H7,C3,O16,N1,H5,C2,H3,H4,C1,H1,H2,S1,C22,O17,C23,H36,H37,H38) | (:402 & (!@C,N,O,CA,H,HA)) | (:406 & (!@C,N,O,CA,H,HA))
qm_charge = -1
reaction_coordinate =  :CLM@O1 :ACO@C22 -1.0; :ACO@C22 :ACO@S1 1.0;
rc_list = -2.0 -1.8 -1.6 -1.4 -1.2 -1.0 -0.9 -0.8 -0.7 -0.6 -0.5 -0.4 -0.3 -0.2 -0.1 0.0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1.0 1.2 1.4 1.6 1.8 2.0
temp = 310.00
min_step = 1000
sampling_step = 20000
force_constant = 250.0000
wham_exec = $SOFTWARE_HOME/aa_software/wham/wham/wham
wham_rc_interval = 0.0200
```
The `reaction_coordinate` defines the reaction coordinate (RC) ![equation](https://latex.codecogs.com/svg.image?\inline&space;\xi&space;=&space;d(\text{:ACO@C22},\&space;\text{:ACO@S1})&space;-&space;d(\text{:CLM@O1},\&space;\text{:ACO@C22})), where ![equation](https://latex.codecogs.com/svg.image?\inline&space;d()) is the distance between two atoms; ![equation](https://latex.codecogs.com/svg.image?\inline&space;d(\text{:ACO@C22},\&space;\text{:ACO@S1})) is the distance between two atoms where the bond between them breaks and ![equation](https://latex.codecogs.com/svg.image?\inline&space;d(\text{:CLM@O1},\&space;\text{:ACO@C22})) is the distance between two atoms where the bond between them forms.

- To run the entire workflow for *E.coli* ribosome to estimate the ![equation](https://latex.codecogs.com/svg.image?\inline&space;\Delta&space;G^{\ddagger}) of peptidyl transfer reaction in PTC with an external force applied on the P-site amino acid residue:
```
top = setup/trun_ribo_ref.prmtop
reactant_cor = setup/trun_ribo_ref.ncrst
np = 24
qm_mask = (:2,7,8,14) & !(@P,OP1,OP2,O5')
qm_charge = 0
reaction_coordinate = :2@N :8@C -1.0; :8@C :14@O3' 1.0;
rc_list = -3.0 -2.8 -2.6 -2.4 -2.2 -2.0 -1.8 -1.6 -1.4 -1.2 -1.0 -0.8 -0.6 -0.4 -0.3 -0.2 -0.1 0.0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1.0 1.2 1.4 1.6 1.8 2.0
temp = 310.00
min_step = 500
sampling_step = 60000
force_constant = 200.0000
wham_exec = $SOFTWARE_HOME/aa_software/wham/wham/wham
wham_rc_interval = 0.0200
extra_restraint = :8@C :REF@REF < 1.0 0.647482;
position_restraint = (:1-378)&!(:2,7,8,14) 500.0
```
The `extra_restraint` defines the external force. The entire cropped ribosome are restrained at the initial position except the reaction related residues (:2,7,8,14).

- The output `PMF.dat` contains "RCs PMF 95%CI" in each line.

#### 5. Basic theory
The QM region (including ligands and catalytic residues) is simulated using the third-order density functional tight binding (DFTB3) Hamiltonian[[1]](#1) with [3ob-3-1 parameter set](https://www.dftb.org/parameters/download/3ob/3ob-3-1-cc/). The MM region is simulated using ff14SB protein force field[[2]](#2). The QM/MM interface is built by inserting explicit link atoms. The interaction on QM/MM interface is estimated using the electrostatic embedding scheme. Particle Mesh Ewald (PME) method is used to calculate the long-range electrostatic interactions with a 10-Å cutoff. The NPT ensemble simulations are performed at the given temperature and 1 bar pressure via the Langevin dynamics (the collision frequency is 1.0 ps<sup>-1</sup>), with a coupling constant of 0.2 ps for both parameters. The SHAKE algorithm is applied to the bonds involving hydrogen in the MM region and no constraints are applied in the QM region to enable the proton transfer. The MD integration timestep is set as 1 fs. 

#### 6. References

<a id="1">[1]</a>: Gaus, M., Cui, Q., & Elstner, M. (2011). DFTB3: extension of the self-consistent-charge density-functional tight-binding method (SCC-DFTB). Journal of chemical theory and computation, 7(4), 931-948. https://doi.org/10.1021/ct100684s

<a id="2">[2]</a>: Maier, J. A., Martinez, C., Kasavajhala, K., Wickstrom, L., Hauser, K. E., & Simmerling, C. (2015). ff14SB: improving the accuracy of protein side chain and backbone parameters from ff99SB. Journal of chemical theory and computation, 11(8), 3696-3713. https://doi.org/10.1021/acs.jctc.5b00255


