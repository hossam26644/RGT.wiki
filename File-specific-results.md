## For every processed sample, a spreadsheet with every identified structure is created

### Three sheets are created:
1. The genotype spreed sheet:
    * _genotype_ sheet holds every identified structure, with the number of repeat units identified in it, and the number of reads having it
![genotype](https://github.com/hossam26644/RGT/blob/master/ImagesForReadme/genotype_sheet.png)
    * The x-axis and z-axis units count are in columns "D" & "E"
    * The specified units count are in column F
    * Abundance is the number of reads having that structure 
2. _counts_ sheet holds the number of repeat units (regardless of structure) and the number of reads having such a number
![counts](https://github.com/hossam26644/RGT/blob/master/ImagesForReadme/counts_sheet.png)
3. _unique counts_ is the same as the counts sheet, except for it exports the number of the specific repeat units identified by the user
