## Plugin info
The [Alarm Clock plugin](https://github.com/AmyAssist/Amy/tree/dev/plugins/alarmclock) provides an alarm and timer functionality.  
This plugin makes it possible to set, delete, activate, deactivate and edit alarms and timers.  
  
Timers and alarms created are stored in the core storage. Our goal is to store them persistently but that is yet to come.  

The associated plugin speech keywords are `alarm` and `alarm clock`. This means that either one of these phrases have to precede a speech command to make it work.  

## Plugin features
The following segments will explain the various features the plugin provides.
The commands presented will have jsgf form as there are sometimes too many possible alternatives for one command to list them entirely. You can read all about the jsgf form we use [here](https://github.com/AmyAssist/Amy/wiki/Annotations) at the paragraph `@Grammar`   
Also, the commands will not have the speech keywords at front, as they are mandatory for every command.
### Creating alarms and timers 
The command for creating an alarm is `(set|create) alarm (at|for) # oh #`  
The first `#` stands for the hour of the alarm, ranging from 0 to 23, there is no am or pm.  
The second `#` stands for the minute of the alarm, ranging from 0 to 60.  
The alarm will ring at the given hour, the given minute and 0 seconds of the next occurence of the set time of day. 
   
The command for creating a timer is `(set|create) timer (for|on) [# (hour|hours)] [# (minute|minutes)] [# (second|seconds)]`
The `#` in the command stands for the amount of its corresponding unit of time.  
Any possible combination of hours, minutes and seconds will work.  

Creating an alarm or timer will allocate it a unique alarm/timer id, which will be incremented independently everytime one of these objects is created.

### Deleting alarms and timers
The command to delete an alarm or timer is `delete (alarm|timer) #`, where the `#` corresponds to the id of the alarm/timer.  
If you wish to delete all alarms/timers, use the command `reset (alarms|timers)`

### Activate and deactivate alarms and timers
When setting an alarm or timer, it is initially activated and will ring at the given time or after the specified delay.  
To deactivate an alarm or timer, use `deactivate (alarm|timer) #`, the hashtag representing the id of the alarm/timer. This command will deactivate the timer so it will not go off, but it will still be present in the storage ready to be activated again.  
Regarding the activation of alarms and timers, we came to the conclusion that activating timers back again is rather impractical so it is only possible to reactivate alarms with the command `activate alarm #`, the `#` referring to the corresponding alarm id.

### Output of alarms and timers
If you wish to get details of your set alarms and timers, use the command `get (alarm|timer) #`, where the hashtag is representing the alarm/timer id 
This command will give you the time when it will ring and if it is activated.  
It is also possible, to get every alarm/timer with the command `get all (alarms|timers)`  
This command will give you the id, ring time and state of activation of every alarm/timer that is stored.

### Edit alarms
To edit the time of an existing alarm to your liking, use the command `edit alarm # to # oh #`  
The first hashtag in the command refers to the alarm id, the second and third for the new hour and minute of the alarm.  

### Getting the remaining delay of a timer
If you want to know when exactly a timer is going off, use the command `when (does|is) timer # (ringing|ring)` and Amy will give you back the amount of hours, minutes and seconds until the timer rings.