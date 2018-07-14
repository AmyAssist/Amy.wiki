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
TODO...