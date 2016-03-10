### What do you need?  
For defining lncRNAs you should preferably have transcriptome data available. This is because most genome sequenced species are often only annotated for protein coding genes. And the more data from different cell types, life stages, etc. the better. It is also very helpful if you have the genome available as well as an already published transcriptome (a file with the annotated genes, usually ending with .gtf of .gff3).

### Starting from raw Illumina data

#### If you don't have your own data (or just want to get public data)
A good place to start looking for publicly available transcriptome data is the [NCBI Sequence Read Archive (SRA)](http://www.ncbi.nlm.nih.gov/sra/). Getting sequences from SRA can be a little tricky, but the best way is to use the [SRA Toolkit](https://github.com/ncbi/sra-tools) from the command line. See [here](https://github.com/jonbra/NGS-Abel/wiki/Downloading-data-from-SRA-to-Abel) for an example of how to download paired-end Illumina data from SRA to Abel.  


#### If you have your own sequence data
If you haven't uploaded the sequences to Abel, you should (but the best is to download them directly to Abel). A good idea is to make a single root directory for your project. Inside you make a directory called `raw_data` where you put the sequences as they come straight from the sequencing lab. The data should be treated as _read only_ and no analyses or anything else should go into this directory.

#### Ok, I have data, what do I do?
If you have downloaded raw NGS transcriptome data, or you have your own sequence data, the next step is to perform [Quality check and trimming](https://github.com/jonbra/NGS-Abel/wiki/Quality-check-and-trimming). If you have a genome available you then [map reads to the genome](link), if not then you do [_de novo_ assembly of the transcriptome](link) and then [map the reads to the transcriptome](link).