This article is work in progress

# General things 

## XML file

## `@Intent` annotation

## Grammar Format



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