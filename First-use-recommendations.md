## An example (To make life easier):
* Put the RGT executable in the directory containing the input fastq files directory
* Choose the output directory in the directory containing the input fastq files directory, e.g:
```
|
|__Directory_containing_RGTexecutable
     |
     |__ RGTexecutable
     |
     |__ input_directory
     |            |__ inputFastqSample1.fastq
     |            |__ inputFastqSample2.fastq
     |            |__ inputFastqSample3.fastq
     |            |__ ...
     |
     |__ output_directory
     |
     |__ settings_file.json
```
* If you have that structure, the command to run RGT will be (if you are working from the directory where RGT executable is located):

` $ ./RGTexecutable -i input_directory -o output_directory -s settings_file.json `
* if you want to specify the number of threads (put the number of threads instead on "n"):

` $ ./RGTexecutable -i input_directory -o output_directory -s settings_file.json -t n `

* Avoid spaces, dots and weird characters while naming the input directory, input fast files, output directory or the settings file. Use dashes "-" and underscores "_" instead and use dots "." only for the file extensions (i.e. ".fastq", ".json")
* Remember you input the directory of the fastq files not the name of files
* if files extension is **.FASTQ** try change to **.fastq**
* You don't type the dollar sign "$" in the command, it just means what follows is a unix command
