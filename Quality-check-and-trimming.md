### Quality check - Fastqc
The first thing you should do when getting sequence data, either DNA or RNA, is to run a tool such as [Fastqc](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) to check the quality of the reads, presence of sequencing adaptors, GC-content etc. Fastqc is available on Abel via `module load fastqc`.  

The easiest way to run Fastqc is simply `fastqc *.fastq.gz` inside the sequence folder (given that your sequences end with `fastq.gz`). 

But I recommend that you keep the raw sequence data in a separate folder named `RawSeqs` and that you make a folder called `FastQC` and `TrimmedSeqs` for Fastqc and trimming. See [here](https://github.com/jonbra/NGS-Abel/wiki/Setting-up-a-project-on-Abel) for more on organizing directories in a project. 

If you have a lot of sequence libraries it is wise to start Fastqc as a slurm-job. This script loops over all the files ending with `.fastq.gz` and runs fastqc. Here I assume that you are in a directiry (preferably called `Scripts`) which is on the same level as the `SequenceData` and `Analyses` directories. Paste this text into a file called `fastqc_loop.slurm` and run it with `sbatch fastqc_loop.slurm`:

```
#!/bin/sh
#SBATCH --job-name=fastqc
#SBATCH --account=uio
#SBATCH --time=5:00:00
#SBATCH --mem-per-cpu=8G
#SBATCH --output=slurm-%j.base

## Set up job environment:
source /cluster/bin/jobsetup
module purge   # clear any inherited modules
set -o errexit

module load fastqc

for i in ../SequenceData/RawSeqs/*.fq.gz
do
        fastqc -o ../Analyses/FastQC/ $i
done
```

### Trimming
Remember to start this job with `bash filename` and not `sbatch` as usually on Abel.

NB! Not using the same directory structure as for FastQC above:
```
#!/bin/bash
array=("7_1_GAGTGG_L006_R1_001.fastq.gz" "6_2_CGTACG_L006_R1_001.fastq.gz" "6_1_GTTTCG_L006_R1_001.fastq.gz" "5_1_GTGGCC_L006_R1_001.fastq.gz" "4_2_GGCTAC_L006_R1_001.fastq.gz" "4_1_TAGCTT_L006_R1_001.fastq.gz" "3_1_GATCAG_L006_R1_001.fastq.gz" "2_2_ACTTGA_L006_R1_001.fastq.gz" "2_1_TTAGGC_L006_R1_001.fastq.gz" "1_2_ATCACG_L006_R1_001.fastq.gz")
for SAMPLE_ID_R1 in "${array[@]}"
do
	SAMPLE_ID_R2=${SAMPLE_ID_R1%%R1_001.fastq.gz}"R2_001.fastq.gz"
#set a prefix to make understanding what has been done to the file easier
        PREFIX=trimmed_
        PREFIX_SE=SE_

        #create the new file name (e.g. trimmedgly7a.fq.gz)
        NEWTRIMFILE_R1=${PREFIX}$SAMPLE_ID_R1
        NEWTRIMFILE_R2=${PREFIX}$SAMPLE_ID_R2
        SE_TRIMFILE_R1=${PREFIX_SE}$SAMPLE_ID_R1
        SE_TRIMFILE_R2=${PREFIX_SE}$SAMPLE_ID_R2
                
cat > /projects/researchers/researchers01/jonbra/Beroe/scripts/trimmomatic_${SAMPLE_ID_R1}.slurm <<EOF
#!/bin/sh
#SBATCH --job-name=trim
#SBATCH --account=uio
#SBATCH --time=100:00:00
#SBATCH --mem-per-cpu=8G
#SBATCH --output=slurm-%j.base
## Set up job environment:
source /cluster/bin/jobsetup
module purge   # clear any inherited modules
set -o errexit
#do the trimming
java -jar ~/Trimmomatic-0.35/trimmomatic-0.35.jar PE -phred33 -threads 8 ../rawdata/$SAMPLE_ID_R1 ../rawdata/$SAMPLE_ID_R2 ../QC/Trimmomatic/$NEWTRIMFILE_R1 ../QC/Trimmomatic/$SE_TRIMFILE_R1 ../QC/Trimmomatic/$NEWTRIMFILE_R2 ../QC/Trimmomatic/$SE_TRIMFILE_R2 ILLUMINACLIP:/usit/abel/u1/jonbra/Trimmomatic-0.35/adapters/TruSeq3-SE.fa:2:28:10 LEADING:28 TRAILING:28 SLIDINGWINDOW:4:28 MINLEN:36
EOF

sbatch /projects/researchers/researchers01/jonbra/Beroe/scripts/trimmomatic_${SAMPLE_ID_R1}.slurm

done
```
