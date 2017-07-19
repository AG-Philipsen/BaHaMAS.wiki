[[images/DocumentationCover.png]]

***

1. <a href="#intro">Introduction</a>
1. <a href="#philosophy">The philosophy behind the code</a>

***

<a name="intro" />

## Introduction

Each supercomputer has a job scheduler which automatically controls the execution of programs.
Therefore, the typical way to run a simulation on a cluster is to write a job-script and to submit it.
In this way a job is queued and the job scheduler will handle it.
Obviously, in the job-script there are the commands to run the LQCD simulation, which in turn often uses an input file.
Without deepening more into details, it is enough to know that in the job-script the value of the physical parameters for the simulation have to be specified and doing it by hand is the most error-prone way to proceed.
This can work for one or two simulations, not for hundreds.
Moreover, any standard LQCD software produces checkpoints, from which a simulation can be resumed in case of any technical problem.
To resume a simulation from the last or from a previous checkpoint another job-script has to be produced and submitted and some cleaning operations in the folder where the data are stored are encouraged to keep it in order.
Again, doing this manually and in an efficient way is definitely not feasible and automatic tools are unquestionably needed.
These are part of the reasons that led us to develop BaHaMAS, a ***Ba**sh **Ha**ndler to **M**onitor and **A**dministrate **S**imulations*.

<a name="philosophy" />

## The philosophy behind the code

> *« Always code as if the guy who ends up maintaining your code will be a violent psychopath who knows where you live. »*

There are branches of physics in which numerical simulations play a central role, but still computer programming is often seen as an annoying step, needed to obtain results.
As a consequence the code has just to work and in some worse cases it has just to give reasonable results<sup>1</sup>.
Not to mention how the code is implemented.
When it comes to style it seems that the more cryptic the better and people are proud of it (withouth being aware that, indeed, they produced a [big ball of mud](https://en.wikipedia.org/wiki/Big_ball_of_mud)).
Pity that such codes are released and other innocent people are then trying to use or even modify them, without being warned, as Virgilio and Dante were, by a sentence like [*«Lasciate ogni speranza, voi ch'intrate»*](https://en.wikiquote.org/wiki/File:Gustave_Dor%C3%A9_-_Dante_Alighieri_-_Inferno_-_Plate_8_(Canto_III_-_Abandon_all_hope_ye_who_enter_here).jpg) <sup>2</sup>.

To generalise is always bad and, to be fair, there are also physicists that fight against this unhealthy habit and it is important to give credit to them.
To spend time to increase the quality of the code is worthy, not a waste of time!
And to consider in the daily work that other people will put their hands onto your code is the key to increase long-term productivity.
Sure, to write good code is not automatic and it requires knowledge<sup>3</sup> and devotion.
Therefore a code will not (probably at any stage) be perfect.
But, for sure, if the developers put their effort in deliver a high-quality product, it will be clear just opening a random file in the repository.
This is what we aim to, meaning by **high-quality code** a
* readable
* maintainable
* hard to break
* easy to generalise
* well tested

code.
It is tough and often it is a overhead with respect to going straight to the point patching here and there.
But in the long term the *patch inclination* never pays off and we wish to deliver something with the lowest [technical debt](https://en.wikipedia.org/wiki/Technical_debt) possible.

Now, we are not claiming that our code is the best possible and, especially for historical reasons, it may not fulfill all the properties listed above, but we keep working to increase its quality and not only to add new features.

***

<sup>1</sup><sub> Yes, there is a difference between working and giving reasonable results.
To be able to say that a code work, [extensive tests](https://en.wikipedia.org/wiki/Software_testing) must have been developed and constantly run. </sub>

<sup>2</sup><sub> The main problem is that to release a code should not just mean to upload it somewhere.
If you are thinking that you do not have time or you do not want to put your code in a better shape, then simply keep it for yourself.
And if you still want to upload it somewhere, please, write in the most visible way that your code is just for you!
*«As you make your bed, so you must lie in it.»* </sub>

<sup>3</sup><sub> A very good starting point can be the [*«Clean code»*](https://www.amazon.it/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882) book by Robert C. Martin.

***

