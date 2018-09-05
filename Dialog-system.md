This article is work in progress

# General things 

## XML file

## @Intent annotation

## Grammar Format
The syntax is derived from [jsgf](https://www.w3.org/TR/jsgf/) with special characters for pre defined grammar rules and some limitations like no kleene star. 

### Basics  
Sentences are Strings containing any number of OR Groups, Optional Groups, Words and Rules in any order.    
OR groups and optional groups may contain one or more sentences them selfs. This means recursion is possible.  
For example: `@Grammar("test (test2 | test3 [test4|test5])")` is a valid grammar in AGF.   
Where `test (test2 | test3 [test4|test5])` , `test2`, `test3 [test4|test5]`, `test4` and `test5` are sentences.  

Longer AGF grammars will most likely be harder for the speech recognition to spot. Try to keep them light.  

Internally AGF grammars are represented by tree structures.  
More details can be found in the natlang package in core.
(These structures can be parsed in valid JSGF Grammars, which are used by the Speech Recognizer.)

The validity of AGF strings will be checked after loading the plugin.  

### **OR Groups**
These groups may contain one or more sentences seperated by `|`. 
#### Example:
* `(word1|word2)` - word1 or word2 has to be used
* `word6 (word7|word8)` - possible sentences: "word6 word7", "word6 word8"

### **Optional Groups**
Optional groups work just like OR groups, but they are not necessary in the input.  
They may contain one or more sentences seperated by `|`
#### Example:
* `[word3]` - word3 is optional
* `[word4|word5]` - word4 or word5 can be used

### **Custom Rules**
These rules are predefined to prevent every developer from using similar patterns. Like Numbers.
Right now the only custom rule implemented are numbers ranging from 0 to 99.
A number may not follow another number, without this limitation the speech recognition will have a hard time.

### List of all predefined rules:
(more to come)
* `#` - a number from 0 to 99

### Usage hints
* try to avoid too general keywords like ("turn on" or "activate")
* try to avoid too many words splitted by an "or" at the same time (word1|word2|word3|word4|..|...)

### More Examples


## Predefined Entities
The dialog system provide a set of predefined entities that kann used for the grammar xml. Do not use the predefined entities in a intent or prompt grammar directly. The best practice is to create a own entity and put the predefined entity in the grammar from the entity.  
Example:
```
<EntityTemplate id="number" required="true">
	<gram>{amyinteger}</gram>
</EntityTemplate>
````
### Integer
with `{amyinteger}` you can get a integer with `entityData.getNumber()`.  
Example input: `100` you get a integer value of 100 

### Time
with `{amytime}` you can get a LocalTime object with `entityData.getTime()`.  
The gramar for the time is: `(HOUR (x|oh|:) MINUTE| ((HOUR|quarter|half)(past|to) MINUTE )|HOUR  [o clock])[am|pm|p.m.|a.m.]`  
Example Inputs: 
* `10:00 a.m.`
* `10 oh 10 p.m.`
* `11 to 5`
* `quarter past 10`
* `12 o clock`

### Date
with `{amydate}` you can get a LocalDate object with `entityData.getDate()`.  
The grammar for the time is : `[DAYOFWEEK [the]] DAYOFMONTH [of|.] (MONTHASNUMBER|MONTHASWORD) [[.]YEAR]`  
Example Inputs for the 3.9.2018:
* `3.9.2018`
* `3.9`
* `3th of september 2018` 
* `3th of september`
* `monday the 3th of september 2018`
* `monday the 3.9.2018`

### Date and Time
with `{amydatetime}` you can get a LocalDateTime obejct with `entityData.getDateTime`.  
The grammar fo the date and time is: `DATE at TIME`  
DATE and TIME see above.
Example inputs for the 3.9.2018 at 10:00 am:
* `3th of september 2018 at 10:00 a.m.
* `3.9 at 10 o clock` 