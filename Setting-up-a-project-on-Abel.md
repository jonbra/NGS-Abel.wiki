### What is a project?
A few sentences on when a new project should be erected, and when you should append on existing projects. I think that a Master thesis or a publication is one single project.

A lot of this is taken from the book: _Bioinformatics Data Skills_ by Vince Buffalo 2015.  
   
First create a directory for the entire project, e.g. `mkdir MyProject`.  
Inside the directory I usually have the following top level directories: `Data`, `Scripts` and `Analyses`. In addition it is good to have a README file (usually written in Markdown format. Read more about Markdown [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet). On a Mac the [MacDown](http://macdown.uranusjr.com/) editor is great).  
 Inside the `Data` directory I have at least two directories, `RawSeqs` which contains the unprocessed sequences data as they come straight from the sequencing facility. This data should never be edited or changed in any way. In addition I make one directory for processed sequences called `TrimmedSeqs`. Intermediate files and output of the different analyses should go under `Analyses`. But the files in this directory should be easily re-created by running the different scripts, so it is not crucial to keep everything. Make sure to organize the `Analyses` folder well with many sub-directories as this will easily get crowded. 

In the end you might have a directory structure like this:

```
MyProject
│   README.md  
│
│───SequenceData
│   │
│   ├───RawSeqs
│   │   │   file1.fq.gz
│   │   │   file2.fq.gz
│   │   │   ...
│   │
│   ├───TrimmedSeqs
│   │   │   Trimmed_file1.fq.gz
│   │   │   Trimmed_file2.fq.gz
│   │   │   ...
│
│───Scripts
│
└───Analyses
    │
    ├───FastQC
    │   │   file1.fastqc
    │   │   file2.fastqc
    │   │   ...
    │
    ├───Mapping
    │   │
    │   ├───TopHat_out
    │   │   │   ...
    │
```