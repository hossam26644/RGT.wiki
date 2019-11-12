## You should have a results summary files like this (If you are lucky 🍀)
![resultssummary](https://github.com/hossam26644/RGT/blob/master/ImagesForReadme/resultssummary.png)

## Although I think it is clear enough, I will briefly state the fields of the results summary spreadsheet:
* Sample ID: the name of the fastq file, so you should probably have your files named by your sample ID
* First allele structure and second allele structure; no interpretation needed I think 🤔 
* Comments and flags: check below
* Identified peaks: the number of repeat units where peaks are identified (summative number of all repeat units)
* Discarded reads percentage: you can know more about it from the [settings file parameters](https://github.com/hossam26644/RGT/wiki/Settings-file-fields)  

***

## Comments and flags:
* Colour-coded by confidence:
    * Green: results are probably correct, needs minimum revision from user
    * Orange: results needs manual checking from user
    * Red: results are probably not correct
* Zygosity will be put in the comments and flags field:
    * Homozygous individuals samples are commented as Homozygous
    * Heterozygous individuals samples are commented as Heterozygous

### Orange flags:
* Peaks are found after expanded allele, please check manually
    * When the two alleles are identified by another peak is detected after the second detected allele, in most cases it's a result of the expanded allele flat peak curve structure 
* Expanded allele detected with small count, please check
    * When the detected larger (more units) allele peak is less than 20% of the first allele
### Red flags:
* Many of them but they all mean the same thing, which is don't trust the results
