> "Do what you can, with all you have, wherever you are" Theodore Roosevelt 

## Using RGT is straightforward, all you need is:
### 1. The RGT executable:
* [linux executable](https://sourceforge.net/projects/rgt/files/Linux/) (tested on Ubuntu Ubuntu 18.10 and above)
* or [macOS executable](https://sourceforge.net/projects/rgt/files/macOS/) (tested on macOS 12.7.5 and macOS 14.5)
### 2. The fastq files:
* One direction amplicon sequencing reads (forward or reverse)
* Preferably demultiplexed
### 3. Settings file
* You can check the settings file from [here](https://github.com/hossam26644/RGT/wiki/Settings-file)
* You can take a look on sample settings files from [here](https://sourceforge.net/projects/rgt/files/Settings_files_samples/)
### 4. Output directory
* You may want to specify an output directory for the results
* If the output directory doesn't already exists, RGT will create it for you
### 5. Number of threads (optional)
* By default RGT works in parallel using number of processes equals the number of cores of your processor
* You may specify manually the number of threads you want RGT to use
    * I don't think of another reason than giving it less resources so that you can do something else with your computer comfortably 

## Let's genotype some repeats:
* Download the RGT executable from [sourceforge](https://sourceforge.net/projects/rgt/) ([macOS executable](https://sourceforge.net/projects/rgt/files/macOS/), [linux executable](https://sourceforge.net/projects/rgt/files/Linux/)). Typical download time is less than a minute using a standard internet connection.
* unzip the zipped executable (RGT.zip for macOS and RGT_linux.zip for linux. The name of the unzipped linux executable is RGT(linux). It can be renamed to remove parentheses or called in command lines using single quote marks (i.e. as 'RGT(linux)'). On some Mac computers, macOS unzips RGT.zip automatically after download is complete. Unzipping may thus sometimes not be necessary on some Mac computers)
* Navigate to the directory RGT executable is in
* command should look like this:

`$ ./RGT -i path/to/your/inputfastqfilesdirectory -o path/to/your/desired/outputdirectory -s path/to/settings/file `  
or  
`$ ./'RGT(linux)' -i path/to/your/inputfastqfilesdirectory -o path/to/your/desired/outputdirectory -s path/to/settings/file ` (if you have not removed the parentheses from the linux executable name)

## What if I want to run it from the source code?

`$  pip3 install -r requirements.txt` (this installation takes less than 5 min)  
`$  python3 main.py -i path/to/your/inputfastqfilesdirectory -o path/to/your/desired/outputdirectory -s path/to/settings/file`