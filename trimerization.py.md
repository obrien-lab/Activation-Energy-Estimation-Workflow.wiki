#### 1. Introduction
This script is used to predict the trimer structure by using the all-atom monomer structure for CAT-III.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`parmed`](http://parmed.github.io/ParmEd/html/index.html) | None | [`Amber (16+)`](http://ambermd.org/)<br>[`SymmDock`](http://bioinfo3d.cs.tau.ac.il/SymmDock) |

Source code can be found [here](../blob/master/docking/trimerization.py).

<div style='display: none'>
```mermaid
graph TD;
  A[All-atom monomer structure] -->|Refine trimer interface in the monomer| B(Refined monomer structure)
  B-->|Predict trimer structure via SymmDock| C(All-atom trimer structure)
  C-->|Refine trimer interface in the trimer| D(Refined trimer structure)
  D-->|Refine entire trimer structure| E[Final trimer structure]
```
</div>

![workflow](https://mermaid.ink/svg/pako:eNqNkc9uwjAMh1_F8gkk-gKdNAkIO6OxG-FgJe6Ilj8ouEiI8u5Lx1pN6w67WfaXzz85NzTJMtb4nul0hDf1pCPAcr_0viJJAUKKKXCGs-TWSJv5AFX13L1y4yKDZNcPXRTODRkuFciRh1cdrGYP0k5F837TqpdtM1tnZLCNBFwcwe4agkrmo4P1bEz1m_xyrf8R7NHvQI25_lSpHyqO4jJPuA42-xcXyU8mB1xgaQRythz21vs0luWBNdaltNxQ60WjjveCtidLwhvrJGWsG_JnXiC1knbXaLAuVh4g5aj8U_im7p-GwJ87)

**Figure 1**. Workflow diagram

#### 2. Syntax
```bash
trimerization.py 
    <trimer_ref_pdb> The reference pdb file of the native trimer structure;
    <monomer_pdb> The input all-atom monomer structure, from which you want to predict the trimer structure;
    <monomer_ref_pdb> The reference pdb file of the native monomer structure;
    <ppn> Number of CPU processors to be used;
    [<temperature>] Temperature at which the simulation will run. Default is 310 K.
```

#### 3. Basic theory
The entire trimerization procedure for CAT III could be described as: 

(1) The monomer structure of CAT III obtained from backmapping is first refined to form a native-like trimer interface by running targeted energy minimizations in vacuum for 2000 steps, where a RMSD restraint on the trimer interface region towards the corresponding native structure (crystal structure) with a force constant 100 kcal/mol/Å<sup>2</sup> is applied. 

(2) The refined monomer structure is then used to predict the trimer structure using SymmDock with distance restraints between monomers at the interface region to force the trimer to be formed on the native interface. 

(3) If the prediction succeeded, the best candidate will be obtained and the trimer interface will be refined by running targeted energy minimizations in vacuum for 2000 steps, where a RMSD restraint on the trimer interface region towards the corresponding native structure with a force constant 10 kcal/mol/Å<sup>2</sup> are applied. 

(4) The final refined trimer structure is obtained after running a series of MD simulations in a water box: First, run energy minimizations for 2000 steps with all Cα positions restrained using a force constant 10 kcal/mol/Å<sup>2</sup>; Second, heat the system to 310 K in NVT ensemble with all Cα positions restrained using a force constant 10 kcal/mol/Å<sup>2</sup>; Third, equilibrate the system at 310 K in the NPT ensemble for 0.5 ns with all Cα positions restrained using a force constant 5 kcal/mol/Å<sup>2</sup>; Finally, run energy minimizations again for 500 steps with all Cα positions restrained using a force constant 10 kcal/mol/Å<sup>2</sup>. The reason that we make Cα positions restrained during the refinement is that we want to keep the Cα trace as close to the CG structure as possible.


