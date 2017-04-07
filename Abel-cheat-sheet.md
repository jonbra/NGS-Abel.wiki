## Contents
- [Basic usage](#basic-usage)
- [Modules](#modules)  
- [Job scripts](#job-scripts)

## Basic usage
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