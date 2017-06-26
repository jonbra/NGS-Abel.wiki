## Contents
- [Basic usage](#basic-usage)
- [Modules](#modules)  
- [Job scripts](#job-scripts)
- [Projects](#projects)
- [Python modules](#python-modules)

## Basic usage
Log on to Abel (<i>username</i> can be skipped if on your own computer)
<pre>
ssh <i>username</i>@abel.uio.no
</pre>

Log out
<pre>
exit
</pre>


Check available and used disk space

    dusage

Check job queue
<pre>
squeue -u <i>username</i>
</pre>
    
Submit a job
<pre>
sbatch <i>job script</i>
</pre>

[Top](#contents)      

## Modules
Checking available modules
```
module avail
```

Check available version of a specific module
<pre>
module avail <i>modulename</i>
</pre>

Load a module
<pre>
module load <i>modulename/version</i>
</pre>

Unload a module
<pre>
module unload <i>modulename/version</i>
</pre>


Checking currently loaded modules
```
module list
```

Unload all loaded modules
```
module purge
```

See help menu
<pre>
module help <i>modulename</i>
</pre>


[Top](#contents)  

## Job scripts (more on job scripts [here](https://www.uio.no/english/services/it/research/hpc/abel/help/user-guide/job-scripts.html))
[Top](#contents)  
 
Example of a job script (usually stored with the `.slurm` extension. Executed with the `sbatch` command).
```
#!/bin/bash

# Job name:
#SBATCH --job-name=YourJobname
#
# Project:
#SBATCH --account=YourProject
#
# Wall clock limit (max run time allocated):
#SBATCH --time=hh:mm:ss
#
# Max memory usage (size in megabytes (M) or gigabytes (G)):
#SBATCH --mem-per-cpu=Size

## Set up job environment:
source /cluster/bin/jobsetup
module purge   # clear any inherited modules
set -o errexit # exit on errors

## Load necessary modules/programs (run module avail to see available modules):
module load MyModule1
module load MyModule2

## Copy input files to the work directory:
cp MyInputFile $SCRATCH

## Make sure the results are copied back to the submit directory:
chkfile MyResultFile

## Can use cleanup instead of chkfile:
cleanup "cp $SCRATCH/outputfile /some/other/directory/newName"

## Do some work:
cd $SCRATCH
YourCommands
```


## Projects
See which projects you are a member of
<pre>
projects
</pre>

See project report (how many cpu hours available and how many you have used)
<pre>
cost
</pre>

And personal usage
<pre>
cost -u <i> username </i>
</pre>
[Top](#contents)  

## Python modules
[Top](#contents) 
Check installed packages
<pre>
pip list
</pre>

Install package
<pre>
module load python2
pip install --user <i>package name</i>
</pre>
 