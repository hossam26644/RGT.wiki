## Some recommendations (To make life easier):
* Put the RGT executable one directory up from the input files directory
* Choose the output directory to be one directory down the input directory, e.g:
```
|
|__RGT
     |__ input_directory
     |            |__ input1.fastq
     |            |__ input2.fastq
     |
     |__ output_directory
     |
     |__ settings_file.json
```
* If you have that structure, the command to run RGT will be (if you are working from the directory where RGT executable is located):

` $ ./RGT -i input_directory -o output_directory -s settings_file.json `
* if you want to specify the number of threads (put the number of threads instead on "n"):

` $ ./RGT -i input_directory -o output_directory -s settings_file.json -t n `

* Avoid spaces and weird characters while naming the input directory, output directory or the settings file. Use dashes "-" and underscores "_" instead.
* Remember you input the directory of the fastq files not the name of files
* if files extension is **.FASTQ** try change to **.fastq**
* You don't type the dollar sign "$" in the command, it just means what follows is a unix command
