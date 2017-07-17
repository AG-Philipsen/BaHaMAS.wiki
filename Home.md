![Cover](https://github.com/AG-Philipsen/BaHaMAS/blob/images/CoverDocumentation.png?raw=true)

***

1. <a href="#intro">Introduction</a>
1. <a href="#philosophy">The philosophy behind the code</a>
1. <a href="#goodToKnow">Good to know before starting</a>
1. <a href="#basicIdea">The basic idea</a>

***

<a name="intro" />

## Introduction

Each supercomputer has a job scheduler which automatically controls the execution of programs. Therefore, the typical way to run a simulation on a cluster is to write a job-script and to submit it. In this way a job is queued and the job scheduler will handle it. Obviously, in the job-script there are the commands to run the LQCD simulation, which in turn often uses an input file. Without deepening more into details, it is enough to know that in the job-script the value of the physical parameters for the simulation have to be specified and doing it by hand is the most error-prone way to proceed. This can work for one or two simulations, not for hundreds. Moreover, any standard LQCD software produces checkpoints, from which a simulation can be resumed in case of any technical problem. To resume a simulation from the last or from a previous checkpoint another job-script has to be produced and submitted and some cleaning operations in the folder where the data are stored are encouraged to keep it in order. Again, doing this manually and in an efficient way is definitely not feasible and automatic tools are unquestionably needed. These are part of the reasons that led us to develop BaHaMAS, a ***Ba**sh **Ha**ndler to **M**onitor and **A**dministrate **S**imulations*.

<a name="philosophy" />

## The philosophy behind the code

> *« Always code as if the guy who ends up maintaining your code will be a violent psychopath who knows where you live. »*

Even if it should not be necessary to explicitly state it, we always try to have a high-quality code, by that meaning a
* readable
* maintainable
* hard to break
* easy to generalise
* well tested

code. Yes, it is tough and often it is a overhead with respect to going straight to the point patching here and there. But in the long term the *patch inclination* never pays off and we wish to deliver something with the lowest [technical debt](https://en.wikipedia.org/wiki/Technical_debt) possible. Now, we are not claiming that our code is the best possible, especially for historical reasons, but we keep working to increase its quality and not only to add new features.

<a name="goodToKnow" />

### Good to know before starting

<a name="basicIdea" />

### The basic idea



### The command line options

### Setting up BaHaMAS

### The betas file

### Getting the simulation status

### Getting the project overview
### 