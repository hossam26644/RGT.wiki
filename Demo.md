## Let's run RGT on a demo fastq file

### Description of the Demo RGT fastq file
The Demo RGT fastq file ([GenerationScotland3D_blood_demo10kMiSeqR1.fastq](https://github.com/hossam26644/RGT/blob/master/Demo/DemoFASTQinputR1file/GenerationScotland3D_blood_demo10kMiSeqR1.fastq)) corresponds to 10,000 MiSeq sequencing reads (forward R1) of *HTT* repeat amplicons generated (as described in Ciosi et al. 2018 - https://dx.doi.org/10.1038/protex.2018.089) from 20 ng of blood DNA from a GS:3D* control sample.

> The structure of each sequencing read in the Demo RGT fastq file GenerationScotland3D_blood_demo10kMiSeqR1.fastq is:
![Semantic description of image](https://github.com/hossam26644/RGT/blob/master/Demo/TheStructureOfEachSequencingReadIs.png)

### Process demo RGT fastq file on linux
1) download demo RGT fastq file from [here](https://github.com/hossam26644/RGT/blob/master/Demo/DemoFASTQinputR1file/GenerationScotland3D_blood_demo10kMiSeqR1.fastq) (e.g. by clicking on ![image](https://github.com/user-attachments/assets/bb360489-6aac-4156-8551-1fbf8e486700))
2) download the RGT settings file HD.json from [SourceForge](https://sourceforge.net/projects/rgt/files/Settings_files_samples/HD.json/download) or by clicking on ![image](https://github.com/user-attachments/assets/bb360489-6aac-4156-8551-1fbf8e486700) [here](https://github.com/hossam26644/RGT/blob/master/Demo/HD.json). This HD.json settings file is specifically designed for RGT to genotype the _HTT_ repeat between the start_flank "GAGTCCCTCAAGTCCTTC" and the end_flank "CTTCCTCAGCCGCCG" and is the one used in GeM-HD Consortium 2024 ([link](https://doi.org/10.1101/2024.06.10.597797)).
3) download RGT linux executable by clicking on the RGT_linux.zip link [here](https://sourceforge.net/projects/rgt/files/Linux/)
4) unzip RGT_linux.zip. The name of the unzipped executable is RGT(linux). It can be renamed to remove parentheses (e.g. RGT_linux in example below) or called in command line using single quote marks (i.e. as 'RGT(linux)')
5) move the resulting RGT executable, HD.json settings file to a convenient directory (/Documents/RGTdemoDirectory in the example below) and the GenerationScotland3D_blood_demo10kMiSeqR1.fastq file in a directory below it (see directory and file tree below)
```
|
|__/Documents/RGTdemoDirectory
                        |
                        |__ RGTexecutable
                        |
                        |__ HD.json
                        |
                        |__ inputfastqfilesdirectory
                                              |__ GenerationScotland3D_blood_demo10kMiSeqR1.fastq
```

assuming you are using the above file and directory structure, do the following:  
6) open terminal  
7) change working directory by running the command ```cd  Documents/RGTdemoDirectory``` in terminal  
8) run the following command:  
```./RGT_linux -i ./inputfastqfilesdirectory -o RGToutputdirectory -s HD.json``` 
or  
```./'RGT(linux)' -i ./inputfastqfilesdirectory -o RGToutputdirectory -s HD.json```  (if you have not removed the parentheses from the linux executable name)

if, after running one of the commands above, you get a "Permission denied" error message it is possibly because the RGT executable does not have the 'executable' permission on your linux computer. To allow your linux computer to execute the RGT executable run the following command in the working directory that contains the RGT executable:  
```chmod +x RGT_linux```  
or  
```chmod +x 'RGT(linux)'``` (if you have not removed the parentheses from the linux executable name)  
you can now rerun the command described in 8) above

On a linux computer (with ubuntu 22.04.4 LTS) running RGT on a single AMD Ryzen Threadripper 2950X 16-Core Processor, RGT processed GenerationScotland3D_blood_demo10kMiSeqR1.fastq with the command above in 22 seconds.

### Process demo RGT fastq file on Mac  
1) download demo RGT fastq file from [here](https://github.com/hossam26644/RGT/blob/master/Demo/DemoFASTQinputR1file/GenerationScotland3D_blood_demo10kMiSeqR1.fastq) (e.g. by clicking on ![image](https://github.com/user-attachments/assets/bb360489-6aac-4156-8551-1fbf8e486700))  
2) download the RGT settings file HD.json from [SourceForge](https://sourceforge.net/projects/rgt/files/Settings_files_samples/HD.json/download) or by clicking on ![image](https://github.com/user-attachments/assets/bb360489-6aac-4156-8551-1fbf8e486700) [here](https://github.com/hossam26644/RGT/blob/master/Demo/HD.json). This HD.json settings file is specifically designed for RGT to genotype the _HTT_ repeat between the start_flank "GAGTCCCTCAAGTCCTTC" and the end_flank "CTTCCTCAGCCGCCG" and is the one used in GeM-HD Consortium 2024 ([link](https://doi.org/10.1101/2024.06.10.597797))  
3) download RGT linux executable by clicking on the RGT.zip link [here](https://sourceforge.net/projects/rgt/files/macOS/)
4) unzip RGT.zip (On some Mac computers, macOS unzips RGT.zip automatically after download is complete. Unzipping may thus sometimes not be necessary on some Mac computers)
5) double-click on the unzipped executable. A message like ""RGT" was blocked from use because it is not from an identified developer" will appear.
6) Close this message and click on "Open Anyway" next to ""RGT" was blocked from use because it is not from an identified developer" in Settings/Privacy&Security (withint he "Settings" App from macOS)
5) move the resulting RGT executable, HD.json settings file to a convenient directory (/Documents/RGTdemoDirectory in the example below) and the GenerationScotland3D_blood_demo10kMiSeqR1.fastq file in a directory below it (see directory and file tree below)
```
|
|__/Documents/RGTdemoDirectory
                        |
                        |__ RGTexecutable
                        |
                        |__ HD.json
                        |
                        |__ inputfastqfilesdirectory
                                              |__ GenerationScotland3D_blood_demo10kMiSeqR1.fastq

```

assuming you are using the above file and directory structure, do the following:  
6) open terminal  
7) change working directory by running the command ```cd  Documents/RGTdemoDirectory``` in terminal  
8) run the following command:  
```./RGT -i ./inputfastqfilesdirectory -o RGToutputdirectory -s HD.json``` 

On a Mac computer (with macOS 14.5) running RGT on a single 2.6 GHz 6-Core Intel Core i7 processor, RGT processed GenerationScotland3D_blood_demo10kMiSeqR1.fastq with the command above in 50 seconds.

### Expected output

Running RGT as described above will result in the following file and directory structure:
```
|
|__/Documents/RGTdemoDirectory
                        |
                        |__ RGTexecutable
                        |
                        |__ HD.json
                        |
                        |__ inputfastqfilesdirectory
                        |                     |__ GenerationScotland3D_blood_demo10kMiSeqR1.fastq
                        |
                        |__ RGToutputdirectory
```
Within the RGToutputdirectory, the expected output file and directory structure is the following:
```
|
|__RGToutputdirectory
               |               
               |__ResultsSummary.xlsx
               |
               |__FilesSpecificResults
               |                |__GenerationScotland3D_blood_demo10kMiSeqR1.xlsx
               |
               |__Plots
               |    |__3d_plots
               |    |       |__GenerationScotland3D_blood_demo10kMiSeqR1.png
               |    |
               |    |__specified-units-count-plots
               |    |       |__GenerationScotland3D_blood_demo10kMiSeqR1.png
               |    |
               |    |__specified-units-count-plots
               |            |__GenerationScotland3D_blood_demo10kMiSeqR1.png
               |
               |__ RGToutputdirectory

```

The content of the expected output directory obtained if running RGT as described above can be seen [here](https://github.com/hossam26644/RGT/tree/master/Demo/RGToutputDemoFASTQinputR1file)

The top of GenerationScotland3D_blood_demo10kMiSeqR1.xlsx is
![Semantic description of image](https://github.com/hossam26644/RGT/blob/master/Demo/GenerationScotland3D_blood_demo10kMiSeqR1dotxlsx_screenshot.png)
Showing the two most abundant sequence structures detected by RGT between the start_flank "GAGTCCCTCAAGTCCTTC" and the end_flank "CTTCCTCAGCCGCCG" in GenerationScotland3D_blood_demo10kMiSeqR1.fastq as [CAG]15[CAACAG]2[CCGCCA]1[CCG]7[CCT]3[CAG]1 and [CAG]35[CAACAG]1[CCGCCA]1[CCG]7[CCT]2[CAG]1. Note also the presence of many other sequence structures.

The top of ResultsSummary.xlsx is
![Semantic description of image](https://github.com/hossam26644/RGT/blob/master/Demo/ResultsSummarydotxlsx_screenshot.png)
Showing the two _HTT_ alleles genotyped by RGT from GenerationScotland3D_blood_demo10kMiSeqR1.fastq as [CAG]15[CAACAG]2[CCGCCA]1[CCG]7[CCT]3[CAG]1 and [CAG]35[CAACAG]1[CCGCCA]1[CCG]7[CCT]2[CAG]1

***

Footnote:  
*The Generation Scotland Donor DNA Databank (GS:3D, Kerr et al. 2010 BMC Medical Genetics, 11(1), 166. [https://doi.org/10.1186/1471-2350-11-166](https://doi.org/10.1186/1471-2350-11-166)) has built a large collection of human control DNA samples and plasma from blood donors attending sessions at the Scottish National Blood Transfusion Service throughout Scotland. The purpose of GS:3D is to provide a long-term, well-maintained resource of human DNA control samples obtained with consent from the Scottish population. The collected data, DNA and plasma samples were unlinked and fully anonymised 28 days after collection. Recruitment took place during 2008 and the cohort contains almost exactly 5,000 samples and data. Ethical approval for the GS:3D study was obtained from the Scotland A Research Ethics Committee.
Generation Scotland receives core support from the Chief Scientist Office of the Scottish Government Health Directorates and the Scottish Funding Council. We are grateful to all the individuals who took part, and the whole Generation Scotland team, which includes interviewers, computer and laboratory technicians, clerical workers, research scientists, volunteers, managers, receptionists, healthcare assistants and nurses.