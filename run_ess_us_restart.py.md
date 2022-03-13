#### 1. Introduction
This script automatically extends the umbrella sampling time for a finished ![equation](https://latex.codecogs.com/svg.image?\inline&space;\Delta&space;G&space;^{\ddagger}) estimation workflow.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`mdtraj`](http://mdtraj.org/) | None | [`Amber (16+)`](http://ambermd.org/)<br>[`wham`](http://membrane.urmc.rochester.edu/?page_id=126) |

Source code can be found [here](https://git.psu.edu/yuj179/activation-energy-estimation-workflow/-/blob/master/umbrella_sampling/run_ess_us_restart.py).

#### 2. Syntax
```bash
run_ess_us_restart.py 
    <cntrl_file> Control file contains parameters for this workflow.
    <restart_idx> Restart index. It starts from 1, which means no previous restart simulations have been done. 
```
#### 3. Parameters in Control file
The parameters are all the same with [`run_ess_us.py`](run_ess_us.py#3-parameters-in-control-file)


