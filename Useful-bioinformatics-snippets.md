NB: there are other, and much more extensive and useful, pages compared to this one. For instance [Stephen Turners Bioinformatics one-liners](https://github.com/stephenturner/oneliners#awk--sed-for-bioinformatics). This page is simply my own collection of frequently used commands. 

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
