## The basic idea

Running a simulation in LQCD to produce gauge configurations consists of few, simple steps.
However, because of the high computational cost, it is not enough to just let the simulation start and wait that it is finished.
A routinely work is rather needed and what has to be repeatedly done can be described using a [flowchart](https://en.wikipedia.org/wiki/Flowchart).

[[images/FlowSimulation.png]]

Once let the simulation start, it has to be monitored from time to time, since it can take several months before being finished.
Usually, its status is checked on a daily basis.
Whenever a problem occurs, some work has to be done and, consequently, the simulation is continued or resumed from a previous checkpoint.
In the diagram above, the routinely work can be easily seen in the inner loop made by the two diamonds and the *Status* step.
The grey comments stress the fact that, in most of the cases, an input file with the physical parameters for the used software as well as a job script with the relevant information for the cluster scheduler are needed to run a simulation.
These have to be produced from scratch at the beginning and then they have to be adjusted or produced again when the simulation has to be stopped and continued.
Moreover, resuming a simulation from a previous checkpoint requires some cleaning operations.
In principle, all these operations can be carried out when needed just editing, moving or deleting files.
But if one considers that in a typical real project hundreds of simulations are run at the same time and all checked everyday, it should be clear that *working by hand is **deadly** uncomfortable and inefficient!*


`BaHaMAS` offers an automatised implementation of each step described above, together with some useful features to keep under control the full project. 
Refer to the [Getting Started](https://github.com/AG-Philipsen/BaHaMAS/wiki/Getting-Started) section to discover them!
Here in the following you can find some general design decision, which are important to know in order to use the software.


## The physical parameters in the path

In a typical finite temperature LQCD project many physical parameters have to be varied and this implies that many simulations have to be run.
These only differ in few aspects, like the values of the entries in the input file (i.e. quark mass, beta, lattice size, etc.).
In order to deal effectively with the problem of changing the values of the physical parameters in the input file of each simulation, but also to keep the project folder tided up as much as possible, `BaHaMAS` works assuming that a precise folder structure is imposed by the user.
In particular, **5 parameters** must be **contained in the path** and their values, which are extracted and used by `BaHaMAS`, need to appear in a given order and to match a fixed format.

| Position | Parameter | Prefix | [Extended Reg. Ex.](https://en.wikipedia.org/wiki/Regular_expression#POSIX_basic_and_extended) |
| :------: | :-------: | :----: | :------: | 
|     0    | Number of flavours      | `Nf`   | `[0-9]([.][0-9])?` |
|     1    | Purely imaginary &mu;   | `mui`  | `(0\|PiT)`         |
|     2    | Bare quark mass         | `mass` or `k` | `[0-9]{4}`  |
|     3    | Temporal lattice extent | `nt`   | `[0-9]{1,2}`       |
|     4    | Spatial lattice extent  | `ns`   | `[0-9]{1,2}`       |

A typical path reads something like `/pathToSubmitDisk/nameOfTheProject/NfX/muiX/massXXXX/ntX/nsXX`, where the `X's` replace actual values.
The four digits following the mass parameter are intended to be the decimal ones, i.e. `mass4500` means `m = 0.45`.
The prefix `mass` or `k` has to be used if the `[sS]taggered` or `[wW]ilson` word appears in the `nameOfTheProject`, respectively.


We are aware that the restrictions described above are quite limiting, but they are due to the origin of the software.
So far, `BaHaMAS` has been used to make studies with only degenerate fermions at zero density or in the Roberge-Weiss plane with either Wilson or staggered fermions.
Therefore, there has never been the need of staying maximally general.
However, all the information above is not hard-coded around in the code, but it is contained in global constant variables defined all together in the same file.
This will help in the future to make further generalisations.


## The beta values

Once fixed the parameters contained in the path (i.e. when being inside a `[...]/NfX/muiX/massXXXX/ntX/nsXX` folder), the main remaining one is the value of beta, the lattice coupling.
`BaHaMAS` uses a [betas file](https://github.com/AG-Philipsen/BaHaMAS/wiki/Getting-Started#betasFile) where the different values of betas at which simulations are run can be specified.
This is especially convenient because it avoids to always have to specify the values of beta and, moreover, it is possible to easily operate on a subset of the simulations just commenting out some lines in the betas file.

## The thermalisation procedure 

In finite temperature LQCD, it is common to make a scan in temperature, running a set of simulations at different values of beta.
Since the equilibrium probability distributions of the Markov chains will not be completely different using the same set of physical parameters and varying only beta by a small amount, it is often convenient (in terms of resources) to perform one single thermalisation from a random configuration at a particular beta and then re-thermalise at the other betas using as starting configuration the last one produced in the first thermalisation.
Later on, the real configuration production can start, using if needed several replica (often referred as *chains* in the following).

[[images/Thermalisation.png]]

In the picture here above, two often followed pattern were schematically represented.
Each horizontal bar is a simulation run at some value of beta.
The dashed lines mean that the simulation on the right has started from the last configuration of the simulation on the left.
The labels s<sub>1</sub> and s<sub>2</sub> refer to some seeds of the pseudo-random number generator (the tilde is used to indicate a different seed).
Strictly speaking, strategy **A** is the most correct way to proceed, but the **B** alternative is not wrong (it only requires to discard some data in the analysis).

**Strategy A**  
One thermalisation from a hot (i.e. random) configuration is done at a value of beta which is in the beta range which will be simulated.
Using the arrival configuration as starting one, different chains at different values of beta are started.
This second thermalisation is referred as thermalisation from conf.
Once finished, the real runs can start and different chains for the same beta will have completely decorrelated starting points and, then, the data coming from different chains can be safely analysed all together.

**Strategy B**  
Starting new, different chains from the same starting configuration is the only difference with respect to strategy **A**.
The advantage is that some resources can be saved, but the first part of the history of the new chains will be highly correlated.
This part should be discarded when the data are analysed.

#### The beta folder naming scheme

`BaHaMAS` is able to deal with both strategies described above.
It is up to the user to decide how to behave.
During the thermalisation phase, `BaHaMAS` needs only to know where to store or find the thermalised configurations in order to be able to start the following run(s). Refer to the description of [the command line options](https://github.com/AG-Philipsen/BaHaMAS/wiki/Getting-Started#commandLine) to get more information about the logic implemented in the software.


All the file referring to the same simulation will be produced in a beta folder, which is created using a fixed naming scheme.
In general, it is named `bX.XXXX_sYYYY_suffix`, where `b` and `s` are the beta and the seed prefixes, respectively, while the `suffix` is either `thermalizeFromHot` or `thermalizeFromConf` or `continueWithNewChain`.
At the moment, all throughout `BaHaMAS`, the beta and the seed follow some fixed notation.

|          | Prefix | Extended Regular Expression |
| :------: | :----: | :-------------------------: |
| **Beta** |   `b`  | `[0-9][.][0-9]{4}`          |
| **Seed** |   `s`  | `[0-9]{4}`                  |

During the job submission or at the end of a simulation in the thermalisation phase, `BaHaMAS` automatically perform some reading or writing operations from or to the thermalised configuration folder.
This has been sketched in the following picture, about which any further comment should not be necessary.

[[images/BetaFolderScheme.png]]

Thermalised configurations are stored using a fixed naming scheme, too.
The physical parameters as well as the type of thermalisation are part of the file-name.
Possible examples are
* `conf.NfX_muiX_massXXXX_ntXX_nsXX_bX.XXXX_sXXXX_fromHot1000` 
* `conf.NfX_muiX_massXXXX_ntXX_nsXX_bX.XXXX_sXXXX_fromConf4000` 

where the number at the end indicates how many trajectories have been done in the thermalisation.
