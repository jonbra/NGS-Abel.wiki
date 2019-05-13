NB: there are other, and much more extensive and useful, pages compared to this one. For instance [Stephen Turners Bioinformatics one-liners](https://github.com/stephenturner/oneliners). This page is simply my own collection of frequently used commands. 

Delete the fasta symbol

```
tr -d ">"
```

Sort a file based on a column (in this case column 4, assuming columns are separated by blanks):
```
sort -k 4,4
```

Extract a specific line from a file (nr. 5 in this case):
```
sed -n '5p' file
```
  
Insert a string to the beginning of each fasta header:

```
#!/bin/bash

#NOTE: This script overwrites input file!

array=("Species_one.fasta" "Species_two.fasta" "Species_three.fasta")

for FILENAME in "${array[@]}"
    
do
    #Extracts first two words (separated by underscores) and turns it into variable SPECIES_ID
    SPECIES_ID=$(echo ${FILENAME} | cut -d'_' -f 1,2)
    
    #Searches for every occurence of ">" as the first character in a line in FILENAME and replaces with current SPECIES_ID, then overwrites FILENAME
    sed -i "s/^>/>"$SPECIES_ID"_/g" ${FILENAME}
    
    #For every line in FILENAME which starts with ">", replace all spaces with underscores
    sed -i '/^>/ s/ /_/g' ${FILENAME}
done
```

List directories and their total file sizes (including sub files and directories)
```
du -sh *
```
