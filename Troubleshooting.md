> “I don’t fix problems. I fix my thinking. Then problems fix themselves.” Louise Hay
### First refer to the [First use recommendations](https://github.com/hossam26644/RGT/wiki/First-use-recommendations) and [Demo](https://github.com/hossam26644/RGT/wiki/Demo) it might give a hint.

* ## I get tons of warnings before RGT starts the analysis?
    Yes, excuse the developer's laziness. It's just working fine.

* ## No fastq files found in the input directory?
    * Make sure you are specifying the correct working directory
    * Make sure you have the files with .fastq extension, not tar.gz not FASTA

* ## Please enter a valid number of threads or leave blank?
    * Make sure you input a valid number, not a special character, and not typing the number
        * e.g. "3" not "Three"
* ## Cannot acces or create output directory?
    * Make sure you are giving a valid directory
    * RGT can't make a nested directory 
         * e.g. if you specify `-o firstlevel/secondlevel` while the first level does not exist it will give an error
        * while if you specify `-o firstlevel` it will create the first level directory if it doesn't exist, provided that you have permissions to create a directory 

* ## Settings file not be found?
     * Make sure you specify the right path to the settings file 
     * Try the absolute path to the settings file

* ## Settings file should be in json format?
     * Make sure your settings file has the .json extension 
     * make sure your settings file name has no dots "."  


* ## "Permission denied" error message after running RGT command
     * if, after running and RGT command like ```./RGT_linux -i ./inputfastqfilesdirectory -o RGToutputdirectory -s settingsFile.json ```, you get a "Permission denied" error message it is possibly because the RGT executable does not have the 'executable' permission. To allow your computer to execute the RGT executable, run the following command in the working directory that contains the RGT executable:
```chmod +x RGT_linux```

     * you should now be able to run RGT using the command ```./RGT_linux -i ./inputfastqfilesdirectory -o RGToutputdirectory -s HD.json```