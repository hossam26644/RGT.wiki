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


***

## The exploration mode (I just made that name while writing the manual 😃) :
####  You can explore files that you don't know their contents (e.g. unannotated files) by:
* Not specifying flanking sequences (don't put the keys)
* Put every repeat unit you can think of
* Put larger allowance for interruptions and smaller allowed repeat structures
* When you run you will have some structures that are probably stretched to more than your repeat structures 
    * You can then rerun again with more strict parameters after you have an idea about the contents of the files

