This is an example for downloading paired-end Illumina reads from SRA. The SRA Toolkit is currently not pre-installed on Abel, so you need to download the latest version from [here](https://github.com/ncbi/sra-tools).  

Here is an example of a job script. You need to change the path to `fastq-dump`to where you installed `sratoolkit` and also change the paths of the output files. The number for `--accession` can sometimes be a bit tricky to find. Usually it is called "Run" on the website. Save this text into a file, e.g. `fastq-dump.slurm` and start the job with `sbatch fastq-dump.slurm`
```
#!/bin/sh
#SBATCH --job-name=sratools
#SBATCH --account=uio
#SBATCH --time=5:00:00
#SBATCH --mem-per-cpu=8G
#SBATCH --output=slurm-%j.base

## Set up job environment:
source /cluster/bin/jobsetup
module purge   # clear any inherited modules
set -o errexit

/usit/abel/u1/jonbra/sratoolkit.2.5.5-ubuntu64/bin/fastq-dump --split-3 -O /usit/abel/u1/jonbra/Sarctica_RNA_revision/mapping --gzip --accession SRR350209
```