This is just a small collection of the information found at the [UiO Abel pages](http://www.uio.no/english/services/it/research/hpc/abel/help/).

## Contents
- [Basic usage](#basic-usage)
- [Modules](#modules)  
- [Job scripts](#job-scripts)
- [Projects](#projects)
- [Python modules](#python-modules)
- [Perl modules](#perl-modules)
- [R packages](#r-packages)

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

Monitor the job queue or a running job
<pre>
watch squeue -u <i>username</i>
</pre>
    
Submit a job
<pre>
sbatch <i>job script</i>
</pre>

Job accounting
<pre>
sacct -j <i>job id</i>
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

## Job scripts 
More on job scripts [here](https://www.uio.no/english/services/it/research/hpc/abel/help/user-guide/job-scripts.html)  
 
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

[Top](#contents)  
## Projects
See which projects you are a member of
<pre>
projects
</pre>

See project report (how many cpu hours available and how many you have used)
<pre>
cost
</pre>

To specify which project
<pre>
cost -p <i> project name </i>
</pre>


And details on usage
<pre>
cost -p <i> project name </i> --detail
</pre>
[Top](#contents)  

## Python modules

Check installed packages
<pre>
pip list
</pre>

Install package
<pre>
module load python2
pip install --user <i>package name</i>
</pre>
  
[Top](#contents) 

## Perl modules
[See also here](https://www.uio.no/english/services/it/research/hpc/abel/help/software/Perl_modules.html)

See documentation
<pre>
perldoc <i>Modulename</i>
</pre>

List perl modules already installed on Abel
<pre>
module avail <i>perlmodules</i>
</pre>

Get access to the installed perl modules
<pre>
module load <i>perlmodules/version</i>
</pre>

#### Install your own Perl modules (from CPAN)
First
<pre>
module load perlmodules  # To get access to the local::lib module
eval $(perl -Mlocal::lib)
</pre>

Install packages
<pre>
export PERL_CPANM_HOME=/tmp/cpanm_$USER
cpanm --help       # Get usage help
cpanm Module::Name # Install Module::Name
</pre>

Tip: automatically set up the environment. Add this to your `$HOME/.bash_login` file
<pre>
module load perlmodules
export PERL_CPANM_HOME=/tmp/cpanm_$USER
eval $(perl -Mlocal::lib)
</pre>

[Top](#contents) 

## R packages
[See more info here](http://www.uio.no/english/services/it/research/hpc/abel/help/software/R.html)

List R versions available
<pre>
module avail R
</pre>

Get access to R
<pre>
module load R/version
</pre>

Running R as a script
<pre>
R CMD BATCH yourscript.R
</pre>

List installed packages (first run R)
<pre>
library()
</pre>

Installing packages
<pre>
install.packages("<i>PackageName</i>")
</pre>

[Top](#contents) 