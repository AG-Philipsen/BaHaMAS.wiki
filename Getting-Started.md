
***

1. <a href="#commandLine">The command line options</a>
1. <a href="#setup">Setting up BaHaMAS</a>
1. <a href="#betasFile">The betas file</a>
1. <a href="#simulationStatus">Getting the simulation status</a>
1. <a href="#database">Getting the project overview</a>

***

<a name="commandLine" />

## The command line options

In order to use `BaHaMAS`, it is enough to run it with the appropriate command line option(s).
There are many and they are divided in two different categories.
Some are used to modify some particular information or simulation parameter, some activate a particular functionality and they are mutually exclusive.
There is a short version for most of the options and this helps the user in running `BaHaMAS`.
Each long option starts with `--`, while the short ones begin with `-`.
In order to be even more user friendly, the short options can be combined, always using a single `-`.
For example `-pc` is equivalent to `-p -c`.
Some options require a value and this has to be specified right after the option, using a equal sign or a space or a combination of both as separation.
For instance, to pass the value `1000` to the option `-m`, possible alternatives are `-m=1000` or `-m 1000` or `-m = 1000`.
For some mutually exclusive option, secondary options can be specified.
A secondary option is interpreted as such only if it follows the correspondent primary one.
Because of this positional property, there are secondary options with the same name as different primary ones, but this is not a problem.

Running `BaHaMAS` with the `-h` option, a complete list of the available option is printed to the standard output.
Since only the minimal information is contained there, we described here in the following more in detail each option.

### Mutually exclusive options

* **`--setup`**<br>
Use this option to start the `BaHaMAS` [interactive setup](https://github.com/AG-Philipsen/BaHaMAS/wiki/Getting-Started#setup). 

---

* **`--completeBetasFile`**<br>
Supposing to have to run many chains for the same beta, it is enough to insert only once the beta in the betas file and then run `BaHaMAS` with this option. In this way, new chains are added to the beta file in order to have as many chains as specified as value of the option. If no number is specified, 4 is used. New seeds are randomly drawn. 

* **`-U`** or **`--uncommentBetas`**<br>
Use this option to uncomment the specified beta(s) in the betas file (all remaining lines will be commented). The betas can be specified either with a seed or without. The string specified after the option can either contain the output of the `--liststatus` option (e.g. `X.XXXX_sYYYY_ZZ`), or simply beta values like `X.XXXX`, or a mix of both. The suffix `_ZZ` with the type of the chain is optional. If pure beta values are specified, then all seeds of the given beta value will be uncommented. If no value is specified, all the lines of the betas file are commented. 

* **`-u`** or **`--commentBetas`**<br>
The opposite option of `--uncommentBetas`.

---

* **`-t`** or **`--thermalize`**<br>
The [thermalisation](https://github.com/AG-Philipsen/BaHaMAS/wiki/Overview#the-thermalisation-procedure) either from a hot (i.e. random) configuration or from an already existing one is done for each uncommented beta in the betas file. If no thermalised configuration with the same physical parameters (except the beta value) exists in the thermalised configurations folder, then a thermalisation from hot is done. Otherwise, the thermalised configuration with the closest beta is used as starting point for the thermalisation. A beta folder with suffix `thermalizeFromHot` or `thermalizeFromConf` is created, respectively. Inside each newly created beta folder the input file for the simulation is produced and, then, the job-script files are created and submitted.

* **Running** `BaHaMAS` **without any mutually exclusive option** is equivalent to run it with the `--submit` option, except that the job-script files are not submitted.

* **`-s`** or **`--submit`**<br>
This is the standard use of `BaHaMAS` to prepare all the necessary files and folders for a simulation and to let it start. For each uncommented beta in the betas file, a new beta folder with suffix `continueWithNewChain` is created and inside it the input file for the simulation is produced. For this step to be successful, a *valid* thermalised configuration from which to start has to be present in the thermalised configurations folder. Valid means with the same physical parameters and possibly with the same seed (even though a different one is accepted, if the same seed provided in the betas file is not found). As last step, the job-script files are created and submitted.

* **`--submitonly`**<br>
This option is thought to be used after having run `BaHaMAS` without any mutually exclusive option and after having checked that everything is fine (e.g. the input files). It assumes and checks that, for each uncommented beta in the betas file, the simulations are ready to start. If this is really the case, the job-script files are submitted.

*  **`-i`** or **`--invertConfigurations`**<br>
This option can be used to run a *measurement executable* onto the produced configurations. At the moment, it is really specific and it is thought to be used in combination with the inverter executable of [CL<sup>2</sup>QCD](https://github.com/AG-Philipsen/cl2qcd), but the plan is to make it more general. More information will be provided when ready.

* **`-c`** or **`--continue`**<br>
To continue a simulation could mean to restart it from the last available long-term checkpoint, to resume it from a previous one, or to let it continue from the last saved temporary check-point. By check-point is meant the pair of files composed by a gauge configuration and the state of the pseudo-random number generator used in the simulation. Not all software may have the distinction between a long-term (i.e. stored and never overwritten) and a temporary (i.e. overwritten with a given frequency) checkpoint. Usually the files of a long-term check-point contain the trajectory number, while those of a temporary one have a suffix like `.save`. In order to resume the simulation from a long-term check-point, the `r` entry in the [betas file](https://github.com/AG-Philipsen/BaHaMAS/wiki/Getting-Started#betasFile) has to be used. If this is the case, the beta folder as well as the output file are brought back in time to the desired point (moving the to be deleted files into a `Trash_yyyy-mm-dd_hhmmss` folder created in the beta folder). Specifying the `--continue` option, for each uncommented beta in the betas file, the input file is modified according to the other provided options and according to the information contained in the beta file. Afterwards, the job-script files are created and submitted. Observe that a numeric value could be passed to the option, in order to resume all the simulations until such a trajectory number, but this behaviour could conflict [with other provided information](https://github.com\/AG-Philipsen/BaHaMAS/wiki/Getting-Started#resuming-a-simulation).

* **`-C`** or **`--continueThermalization`**<br>
This option works exactly in the same way as the `--continue` one, but it has to be used on simulations in the thermalisation phase. Which kind of thermalisation (from hot or from conf) has to be continued will be automatically determined as done in the `--thermalize` option.

---

* **`-j`** or **`--jobstatus`**<br>
It displays information about the queued jobs of the user, using colours to distinguish between different states (running, pending or something else). A different user on the cluster can be specified using the secondary option **`-u`** or **`--user`**. To obtain an overview about all the queued jobs of the (specified) partition, use the secondary option **`-a`** or **`--all`**. Using the secondary option **`-l`** or **`--local`** only the information about jobs submitted from the present position (or from a sub-folder of it) is displayed.

* **`-l`** or **`--liststatus`**<br>
This option has to be used from the directory where all the beta folders are. It produces [a table rich of information](https://github.com/AG-Philipsen/BaHaMAS/wiki/Getting-Started#simulationStatus) about all the available simulations. 

* **`--cleanOutputFiles`**<br>
The output file(s) for each uncommented beta in the betas file is checked for repeated lines with the same trajectory number. Only the first one is kept and the others are deleted. For safety reason, a backup of each file is done and left in the beta folder adding the date as suffix. Using the secondary option **`-a`** or **`--all`**, all the beta folders are considered.

* **`--accRateReport`**<br>
For each uncommented beta in the betas file, the acceptance rates every 1000 trajectories will be calculated and summarised in a table. If a number is specified, this is used as interval width. Only the acceptance for complete intervals is calculated.

* **`-d`** or **`--database`**<br>
This option gives access to the [database mode](https://github.com/AG-Philipsen/BaHaMAS/wiki/Getting-Started#database), which can be though as a subprogram plenty of functionality. Run `BaHaMAS` with the option `--helpDatabase` to get an explanation about the various possibilities. To work with the database, specify the `--database` option followed by all the database options. Differently said, all options given after `--database` are options for the database subprogram. For example, `-du` is equivalent to `--helpDatabase`, because it asks the helper directly to the database.

### Optional options

| Short |         Long option        | Description |
| :---: |         :---------:        |     ---     |
|       | `--jobscript_prefix`       | Prefix for the job-script file. |
|       | `--nflavor_prefix` <br/> `--chempot_prefix` <br/> `--mass_prefix` <br/> `--ntime_prefix` <br/> `--nspace_prefix` <br/> `--beta_prefix` <br/> `--seed_prefix` | These command line options can be used to change the prefixes for the different parameters that appear in the path and in the names of files. They are thought to be used for small testing purposes, for example to run a simulation test in a different folder without messing up the real project folders. Even if technically possible, we discourage the use of these option to permanently use different prefixes in the path, since this would imply to always run `BaHaMAS` with these options to always change the prefixes. Use the default values for long projects. |
|       | `--betasfile`              | Name of the betas file. |
| `-m`  | `--measurements`           | Number of trajectories to be produced. |
| `-f`  | `--confSaveFrequency`      | Number of trajectory every which a long-term check-point is created. |
| `-F`  | `--confSavePointFrequency` | Number of trajectory every which a temporary check-point is created. |
| `-p`  | `--doNotMeasurePbp`        | Switch off the chiral condensate measurement |
| `-w`  | `--walltime`               | Specify the simulation(s) wall time. Two formats are possible. Either `[days-]hours:min:sec`, where not all cluster schedulers could accept the `days-` syntax, or `XdYhWmZs`, where `X`, `Y`, `W` and `Z` are natural numbers (not all have to be specified). |
|       | `--partition`              | Name of the partition of the cluster where simulation must be run. |
|       | `--constraint`             | Hardware constraint for the simulations to be run. |
|       | `--node`                   | Specific node or node-list to be used. |
|       | `--resource`               | Specific cluster resource to be used. |
||||
|       | `--doNotUseMultipleChains` | **This option is DEPRECATED and its correctness is not guaranteed!** <br/> The multiple chains nomenclature is disabled. Beta folders are named just as `bX.XXXX` and no seed and no thermalisation are used. It was the first implemented approach which has been only partially maintained. We are not yet sure to completely delete this functionality in the future and, hence, we just discourage its use for the moment. |


<a name="setup" />

## Setting up BaHaMAS

Using the `--setup` option it is possible to configure `BaHaMAS`, providing it with all the user information needed to work properly.
In the setup, you will be asked to fill out a form with a very rudimentary, but functional GUI.
`BaHaMAS` is plenty of functionality and, therefore, you will be asked to provide quite some information.
Nevertheless, if you plan to use only some features (e.g. you would like just to monitor your simulations), then you will not need to fill out the form completely.
Consider that you can *at any time* run again `BaHaMAS` with the `--setup` option, in order to modify or add some information.
Moreover, if you did not fill out a needed field, you will be notified running the software.

At the beginning of the setup, you are asked if you would like to activate coloured output.
Since some functionality is based on colours, we highly recommend to enable this feature.
At the moment, `BaHaMAS` is thought to be run in a terminal which support 256 colours.
Around in the web there are some discussion about how to understand [how many colours a terminal emulator supports](https://unix.stackexchange.com/questions/23763/checking-how-many-colors-my-terminal-emulator-supports/23789#23789).
Even though some people worked on [scripts to get the number of supported colours](https://github.com/l0b0/xterm-color-count), it does not seem to be easy to make a universal script.
We are aware that using the 256 colours scheme may be a limitation for some user, but on the other hand the [list of terminals supporting 256 colours](https://fedoraproject.org/wiki/Features/256_Color_Terminals#Documentation) seems to be long enough to justify our decision.
We do not exclude to provide a reduced coloured output support in the future.

As already mentioned, the main part of the setup consists in filling out a form.
Here in the following some additional information about the meaning of each field.

|       Name of the field          | Description |
|       :---------------:          | ----------- |
| `BHMAS_userEmail`                | Email for communications about jobs (e.g. failures). |
| `BHMAS_submitDiskGlobalPath`     | Disk from which the jobs are submitted. |
| `BHMAS_runDiskGlobalPath`        | Disk from which the jobs are run. |
| `BHMAS_GPUsPerNode`              | Number of GPUs per node. |
| `BHMAS_jobScriptFolderName`      | Name of the folder where the job scripts are collected. |
| `BHMAS_excludeNodesGlobalPath`   | Local or remote file with the directive to exclude nodes. |
| `BHMAS_projectSubpath`           | Path to the folder containing the first parameter folder. |
| `BHMAS_hmcGlobalPath`            | Production executable to be run in jobs. |
| `BHMAS_inputFilename`            | Name of the input file. |
| `BHMAS_jobScriptPrefix`          | Prefix of the job-script file name. |
| `BHMAS_outputFilename`           | Name of the output file (e.g. with measurements). |
| `BHMAS_acceptanceColumn`         | Number of the column containing the outcome (0 or 1) of the Metropolis step. Numbering starts from 1. |
| `BHMAS_useRationalApproxFiles`   | Whether to read the approximation coefficients from file. |
| `BHMAS_rationalApproxGlobalPath` | Folder containing the rational approximation files. |
| `BHMAS_approxHeatbathFilename`   | Approximation to draw the  pseudofermion fields. |
| `BHMAS_approxMDFilename`         | Approximation for the molecular dynamics. |
| `BHMAS_approxMetropolisFilename` | Approximation for the Metropolis test. |
| `BHMAS_databaseFilename`         | Name of the file containing the database. |
| `BHMAS_databaseGlobalPath`       | Folder where the the database files are stored. |
| `BHMAS_inverterGlobalPath`       | Executable to act on produced configuration. |
| `BHMAS_thermConfsGlobalPath`     | Folder where thermalised configurations are stored. |
| `BHMAS_maximumWalltime`          | Maximum scheduler wall time, `days-hours:min:sec`. |
| `BHMAS_walltime`                 | Default jobs wall time, `days-hours:min:sec`. |
| `BHMAS_clusterPartition`         | Default partition to be used. |
| `BHMAS_clusterNode`              | Default node or node list to be used.|
| `BHMAS_clusterConstraint`        | Default hardware constraint to be used.|
| `BHMAS_clusterGenericResource`   | Default cluster resource selection. |

Few remarks are probably helpful.
* The `submitDiskGlobalPath`, `runDiskGlobalPath` and `projectSubpath` variables above could be a bit confusing.
Basically, they are used to build the global path of the folders from which the jobs are submitted and run.
In particular:
  - global path from which jobs are submitted:<br>
    `submitDiskGlobalPath/projectSubpath/parametersPath`
  - global path from which jobs are run:<br>
    `runDiskGlobalPath/projectSubpath/parametersPath`


  where `parametersPath` is [the parameters folder structure](https://github.com/AG-Philipsen/BaHaMAS/wiki/Overview#the-physical-parameters-in-the-path) `NfX/muiX/massXXXX/ntX/nsXX`.

* Inserting the value of a field in the setup procedure, the content of a **previous** field can be used with the `${...}` syntax, where `...` has to be substituted with the label of the field.
For example, supposing we want to use the same disk to submit and run simulations, we can write `${BHMAS_submitDiskGlobalPath}` in the `BHMAS_runDiskGlobalPath` field, but **not the vice versa**!
* Unfortunately, the rudimentary GUI to set up `BaHaMAS` does not allow to do any sort of copy and paste.
This means that the user will have to type a bit more, paying attention when writing the names of the fields.
The reason behind not using a more advanced GUI is that often `BaHaMAS` is used on clusters and it is in general not guaranteed to have there very sophisticated programs and, actually, the more basic tools are used the better.
Already, to somehow face this problem, we implemented the `--setup` option using two different tools ([`dialog`](https://linux.die.net/man/1/dialog) and [`whiptail`](https://linux.die.net/man/1/whiptail)).
It could still happen that none of them is installed and you will be notified about that in case.
Then, either install one of them or follow the documentation for developer in order to [manually set up `BaHaMAS`](https://github.com/AG-Philipsen/BaHaMAS/wiki/Technicalities) (a very very basic bash knowledge is needed to complete this manual procedure, it should not be a big deal).
* Some of the fields in the setup refer to default values which will be used if the correspondent command line option is not specified to overwrite them.
For example, setting `BHMAS_walltime` to `7-00:00:00` will attribute 7 days as default duration of every submitted job.
Using later the `--walltime` option of `BaHaMAS` allows to change such a duration.


<a name="betasFile" />

## The betas file


#### Resuming a simulation


<a name="simulationStatus" />

## Getting the simulation status


<a name="database" />

## Getting the project overview
