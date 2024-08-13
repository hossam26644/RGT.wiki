> "If you know the enemy and know yourself you need not to fear the results of a hundred battles" Sun Tzu

## WOW congratulations you got result 🔥 

### RGT exports five "things" as results:
1. ####  The ResultsSummary.xlsx excel file
    * Holds genotypes for every sample
    * Identified alleles structures
    * Discarded reads percentage
    * Flags
2. ####  Total counts plots for each sample
    * The plot of total count of repeat units vs the number of reads having this number of repeat units
    * bars representing the identified alleles are coloured and the identified alleles structures are put in the legend
3. ####  Specified units counts plots of each sample
     * Similar to the total counts plots but for user specified units only
4. #### 3D plots
    * Plots user defined units vs each other
        * User defines units for the x-axis, and units for the y-axis
        * Structures number of units are plotted with the number of reads having those structures
5. ####  sample-specific spreadsheet
    * For each sample a spreadsheet will be created, with three sheets:
    * _genotype_ sheet will hold every allele structure identified within the fastq file processed, with the number of repeat units identified in each allele structure, and the number of reads having it
    * _counts_ sheet will hold the number of repeat units (regardless of structure) and the number of reads having such a number
    * _unique counts_ is the same as the _counts_ sheet, except for it exports the number of the specific repeat units identified by the user

## Through all result files, traffic light colour coding is used:
* Red for samples that are probably miss-genotyped by RGT ![#f03c15](https://placehold.it/15/f03c15/000000?text=+)
* Green for samples that are probably genotyped correctly by RGT ![#00ff00](https://placehold.it/15/00ff00/000000?text=+)
* Orange for samples that requires user manual checking ![#ffa500](https://placehold.it/15/ffa500/000000?text=+) 


