> "Do what you can, with all you have, wherever you are" Theodore Roosevelt 

## Using RGT is straightforward, all you need is:
### 1. The fastq files:
* One direction amplicon sequencing reads (forward or reverse)
* Preferably demultiplexed
### 2. Settings file
* You can check the settings file from here
* You can take a look on sample settings files from here
### 3. Output directory
* You may want to specify an output directory for the results
* If the output directory doesn't RGT will try to create it for you
* If you don't specify an output directory RGT will create a directory from were it is located an put the results inside
### 4. Number of threads (optional)
* By default RGT works in parallel using number of processes equals the number of cores of your processor
* You may specify manually the number of threads you want RGT to use
    * I don't think of another reason than giving it less resources so that you can do something else with your computer comfortably 

## Let's genotype some repeats:
* Download the RGT executable from [sourceforge](https://sourceforge.net/projects/rgt/) 
* Navigate to the directory RGT executable is in
* command should look like this:

`$ ./RGT -i path/to/your/fastqfiles -o path/to/your/desired/outputdirectory -s path/to/settings/file `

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

## Why can't I install it using apt-get or pip:
* Because I am a lazy person 💤  and I didn't put it on either

## What if I want to run it from the source code?
* `$  pip3 install -r requirements.txt`
* `$  python3 main.py`