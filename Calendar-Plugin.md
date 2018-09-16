# Plugin info
This plugin provides some functions of a calendar.
The existing functionalities make it possible to get your existing events [today](https://github.com/AmyAssist/Amy/wiki/Calendar-Plugin#calendar-events-today-and-tomorrow) or [tomorrow](https://github.com/AmyAssist/Amy/wiki/Calendar-Plugin#calendar-events-today-and-tomorrow). It is also possible to get your [next](https://github.com/AmyAssist/Amy/wiki/Calendar-Plugin#next-calendar-events) `#`events, where `#` stands for any desired number between 1 and 99.   
The given informations to your events include the title of the event, the start date and time as well as the end time or alternatively the information, that the event lasts the whole day.  
Ths only works if you connencted your Google account with Amy and only for the events, which are stored in your Google Calendar.

In the future it should be possible to create new events in the calendar by using our [Web app](https://github.com/AmyAssist/Amy-Web).


## How to setup
For this plugin you need to turn on the Google Calendar API:
1. Go to your [Google Cloud Console Dashboard](https://console.cloud.google.com/apis/dashboard) and then click on `ENABLE APIS AND SERVICES`
2. Search for `Google Calendar API` and click on the result with the same name.
3. Click on `Activate`. You will be redirect to your Dashboard.
4. Go to your [Credentials](https://console.cloud.google.com/apis/credentials) (in the menu on the left) and choose an existing project or create a new one. 
5. Then click on `Create credentials` in the `Credentials` tab. Choose the `OAuth client ID` option, `other` as Application type, enter a name and click on `create`. Now your new client ID and client secret is displayed, there you can press on `OK`. 
6. Next click on the download icon next to your OAuth 2.0 client ID and it should download a `.json` file. 
7. Open the file in an Editor copy what is inside.
8. Make a new file called `de.unistuttgart.iaas.amyassist.amy-plugin-calendar.properties`, write `CREDENTIALS_JSON=` then paste what you have copied before. Write in a new line `STORED_CREDENTIALS_PATH=` and behind it the path you want to choose, e.g. `temp/calendarauth`. 
9. Save this file in `Amy/config`.

To connect your Google Calendar to Amy in the current state you have to run the backend and say or type any of the calendar grammar. The authentication will send a link to the console and make an attempt to open it right away in your standard browser. There you can give Amy the authorisation to use your Google Calendar. This will be saved into `\temp\calendarauth\StoredCredential`.

## Plugin features
The following segments will explain the various features the plugin provides. The commands presented will have jsgf form as there are sometimes too many possible alternatives for one command to list them entirely. You can read all about the jsgf form we use [here](https://github.com/AmyAssist/Amy/wiki/Annotations) at the paragraph `@Grammar`.

### Calendar events today and tomorrow
The command for Amy to get your calendar events today or tomorrow is  
`events (today|tomorrow)`.
You will get the events listed in chronological order with their start time.

### Next calendar events
The command for Amy to get your next `#`events, where `#` stands for any desired number between 1 and 99 is `get next # event[s]`. Of course the `#` is optional and Amy also understands `get next event`, which leads to Amy reading out your next event.  
The events are listed in chronological order with the additional information of date, start and end time.