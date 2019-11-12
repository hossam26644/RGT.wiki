> "The victory of success is half won when one gains the habit of setting goals and achieving them" Og Mandino

## The settings file is the core of RGT, you can change how RGT behaves completely using the settings file. 

## The settings file uses a json format, what is a json format?
* Check the wikipedia page of course 📖: [wikipedia](https://en.wikipedia.org/wiki/JSON)
* Basically a key value format e.g: 
```
{
  "FirstKey": "FirstValue",
  "SecondKey": "SecondValue"
}
```
* I would suggest start by modifying a settings file from here, instead of writing one from scratch

***

* The settings file should have the .json extension
* It should start with an open curly bracket "{" and ending with a closed curly bracket "}"
* Every key or value in the file should be put between quotation marks " ", except numbers
* Numbers are not put between quotation marks, e.g. `"max_interrupt_tract": 7` (putting this again for a reason)
* Keys and values are separated by a colon ":"
* Put a comma after every key-value pair except for the final one (meaning use commas as separators)
* Some values excepts a list not a single value (like repeat units), in this case the value will be a list e.g. `"repeat_units": ["CAA","CAG"]` (items between square brackets, and every item is surrounded by quotation marks.
* If you want to put a single value in for a key that accepts a list, put it as a single valued list e.g. `"repeat_units": ["CAA"]`
* Put every key-value pair on a separate line (to make it readable, won't make a difference for the software but conventions are made for a reason)

## Settings file fields:
### Flanking sequences (**“start_flank”** and **“end_flank”**):
* They are not mandatory fields, however it is strongly recommended to set them
* Flanking sequences are advised to be the first few bases before and after the repeat structure.
* Flanking sequences are advised to be short, e.g. around 10 bases
    * **“start_flank”**: the upstream flanking sequence of the repeat
    * **“end_flank”**: the downstream flanking sequence of the repeat
* If the flanking sequences are not identified by the user, the exported repeat structures may be stretched to include repeat units from the flanking sequences, if they exist 
* If you don't want to put flanking sequences just don't put their keys in the settings file

***

### **“repeat_units”**: 
* All the possible units that may exist in the repeat structure
* This field is mandatory, and identified as the core of identifying repeat structures
* Please put all the units that are expected to be in the repeat structure, including possible interruptions, or less common units. Units do not have to have the same size (number of bases)
### **"unique_repeat_units"**:
* A subset of the repeat units that you may be interested in their count specifically
* Default value is the same repeat units (if the user doesn't set a value), it will count the number of repeat units in the structure, but without putting variations (either real variations as a SNP or sequencing errors) into that count. While total counts (That are also exported to the user) take these variations into consideration

### **“grouping_repeat_units”**:
* The units to group the repeat structure by, as an example setting this value to CTG will result in exporting a structure of “CTGCTGCTGCTGCTG” as “[CTG]5”
* Not setting a value for this field results in grouping the repeat structure by any repeating units, this may not give the exact conventional form of grouping the repeat loci.
* e.g: The conventional form of exporting HD loci is: [CAG]n[CAACAG]n[CCGCCA]n[CCG]n[CCT]n
While grouping by any repeating unit results in exporting the loci in the following form: [CAG]17CAACA[GCC]nA[CCG]10[CCT]2

### “Min_size_repeate”: 
* minimum number of repeat units within the repeat sequence, to be considered by the software
* e.g setting this value as 5 will discard all repeats that has repeat units less than 5 units, [CTG]4 will be discarded in this case
* Default value is **5** (if the user doesn't set a value)

### "Max_interrupt_tract": 
* The maximum number of bases that does not form a repeat unit within the repeat sequence
* Default value is **5** (if the you don't set a value)

### “discard_reads_with_no_end_flank” :
* A true or false value of whether to discard reads when the downstream flank is not found. User is advised to set this value ‘False’, as the expanded alleles may not have downstream flanking sequence
* You may want to set this value as false in the case where reads with no identified downstream flanking sequence form another small peak shifted from the original peak
    * Meaning just for aesthetic reason for the graphs
    * If you didn't see this another tiny peak then don't worry about this value
* Default value is **False** (if the you don't set a value)

### "Discarded_reads_flag_percentage": 
* The minimum percentage of discarded reads to flag the sample
* Reads are discarded when the upstream flank is not found, or when the downstream flank is not found and the user raised the flag of **“discard_reads_with_no_end_flank”**
* Default value is **10%** (if the you don't set a value)

### “Reverse_strand”: 
* A true or false value of whether the user is working on the reverse strand
* More details about working on the reverse strand here
* Default value is **False** (if the user doesn't set a value)

### “Minimum_no_of_reads”: 
* minimum number of the most abundant identified allele reads
* Having less reads than this threshold will flag the sample to the user
* Default value is **30** (if the you don't set a value), you are advised to change this value to a higher threshold depending on your sample, an experimental run might help identify the optimum number 

***

### "3D_plot_parameters":
* Parameters for the 3D plot
* They are put into a json form, so it's like a json form within a json file
    * **"X_units"**: the units to have their count plotted on the x-axis
    * **"z_units"**: the units to have their count plotted on the z-axis
    * **"Before_x_seq"**: the sequence expected before the x-units
    * **"after_x_seq"**: the sequence expected after the x-units
    * **"Before_z_seq"**: the sequence expected before the x-units
    * **"After_z_seq"**: the sequence expected after the z-units
* The before and after sequence are used to identify the region of the repeat units, it is introduced to identify a specific region of repeat units when the repeat structure is complex and the units appear in more than one location
* You can leave any field blank (except the units on the axises of course)
* If the repeat units are after or before the flanking sequence, just put the after seq. or before seq. blank
    * "Before_z_seq" : ""
* You can put more than one repeat unit on the axis
    * e.g: "X_units" :["CAA","CAG"]
    * If it is only one unit, it also has to be put in the form of a set: "X_units" :["CAA"]
* But you only specify one region, meaning the before seq. and after seq. are just one value


***

## The exploration mode (I just made that name while writing the manual 😃) :
####  You can explore files that you don't know their contents (e.g. unannotated files) by:
* Not specifying flanking sequences (don't put the keys)
* Put every repeat unit you can think of
* Put larger allowance for interruptions and smaller allowed repeat structures
* When you run you will have some structures that are probably stretched to more than your repeat structures 
    * You can then rerun again with more strict parameters after you have an idea about the contents of the files

