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

Checking currently loaded modules
```
module list
```

Unload all loaded modules
```
module purge
```
[Top](#contents)  

## Job scripts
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
 