# Plugin info
This plugin provides some functions of a calendar.
The existing functionalities make it possible to get your existing events [today](https://github.com/AmyAssist/Amy/wiki/Calendar-Plugin#calendar-events-today-and-tomorrow) or [tomorrow](https://github.com/AmyAssist/Amy/wiki/Calendar-Plugin#calendar-events-today-and-tomorrow). It is also possible to get your [next](https://github.com/AmyAssist/Amy/wiki/Calendar-Plugin#next-calendar-events) `#`events, where `#` stands for any desired number between 1 and 99.   
The given informations to your events include the title of the event, the start date and time as well as the end time or alternatively the information, that the event lasts the whole day.  
Ths only works if you connencted your Google account with Amy and only for the events, which are stored in your Google Calendar.

In the future it should be possible to create new events in the calendar by using our [Web app](https://github.com/AmyAssist/Amy-Web).

## Plugin features
The following segments will explain the various features the plugin provides. The commands presented will have jsgf form as there are sometimes too many possible alternatives for one command to list them entirely. You can read all about the jsgf form we use [here](https://github.com/AmyAssist/Amy/wiki/Annotations) at the paragraph `@Grammar`.

### Calendar events today and tomorrow
The command for Amy to get your calendar events today or tomorrow is  
`events (today|tomorrow)`.
You will get the events listed in chronological order with their start time.

### Next calendar events
The command for Amy to get your next `#`events, where `#` stands for any desired number between 1 and 99 is `get next # event[s]`. Of course the `#` is optional and Amy also understands `get next event`, which leads to Amy reading out your next event.  
The events are listed in chronological order with the additional information of date, start and end time.