# Welcome to the RGT wiki!
> "We are what we repeatedly do. Excellence, then, is not an act, but a habit" Aristotle.

## Is RGT the right software solution for you?

## What is RGT used for?

* RGT is used to export the **gremline/inherited alleles structures** from **Targeted sequencing reads** (Amplicon sequencing)
* RGT is not used to export any gremline alleles. The **R** in RGT is for Repeats, RGT is only used for **Simple Sequence  Repeats** structures (Microsatellites) 
* RGT plots the number of reads vs the number of repeat units in repeat structures in those reads.
* RGT also plots (in 3D) repeat units vs each other with their abundance, more details in the results interpretation section.

## Ok, you think you have the right data, can you use RGT 🤔?

* ### Take it easy ☺️ .. make sure you have targeted sequencing files of a repeat locus in fastq format
* ### These should be fastq files, not fastq.gz files. What if you have the fastq.gz files 😮 ?!
    * don't panic.. just Unzip them, it's just one linux command, or double click on them if you work from MacOS
    * An example of the linux command: `gzip -d filefastq.gz` for a single file or `gzip -d *fastq.gz` to deunzip all fastq.gz files into a directory
* ###  Do you have forward and reverse reads?
    * RGT only works in one direction. So, you better remove the other direction files from the directory.
    * If RGT works on both reads it will treat every file as a separate sample, meaning you will have results for both, and those for the other direction will be meaningless
        * By the other direction I mean the reverse strand if you are working on the forward strand, or the forward strand if you are working on the reverse strand.
* ### These files are usually multiplexed with reads from multiple loci:
    * The optimum use case will be using demultiplexed files (i.e. fast files containing sequencing reads from a single locus):
        * In this case: you will have informative percentage of discarded reads, otherwise it will just depend on the percentage of reads from the chosen locus to all other reads in the file.
        * In the case of running RGT on multiplexed files, you may end up with structures from other loci, especially if you don't use flanking sequences.
        * But in most cases it will just work, if you are too lazy 😴 you can run the multiplexed files as long as you put into consideration that you don't care about the percentage of discarded reads.


Now if you think you are ready.. let's genotype some repeats the, go to the [usage](https://github.com/hossam26644/RGT/wiki/Usage) page