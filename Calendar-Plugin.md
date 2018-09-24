# Plugin info
This plugin provides some functions of the google calendar.
You can ask for your events [today](https://github.com/AmyAssist/Amy/wiki/Calendar-Plugin#calendar-events-today-and-tomorrow) or [tomorrow](https://github.com/AmyAssist/Amy/wiki/Calendar-Plugin#calendar-events-today-and-tomorrow). Or you can ask for the [next](https://github.com/AmyAssist/Amy/wiki/Calendar-Plugin#next-calendar-events) upcoming events.   
The given informations to your events include the title of the event, the start date and time as well as the end time or alternatively the information, that the event lasts the whole day.  
Ths only works if you connencted your Google account with Amy and only for the events, which are stored in your Google Calendar.

You can also [create new events](https://github.com/AmyAssist/Amy/wiki/Calendar-Plugin#create-new-event) with a dialog.


## How to setup
For this plugin you need to turn on the Google Calendar API:
1. Go to your [Google Cloud Console Dashboard](https://console.cloud.google.com/apis/dashboard) and then click on `ENABLE APIS AND SERVICES`
2. Search for `Google Calendar API` and click on the result with the same name.
3. Click on `Activate`. You will be redirect to your Dashboard.
4. Go to your [Credentials](https://console.cloud.google.com/apis/credentials) (in the menu on the left) and choose an existing project or create a new one. 
5. Then click on `Create credentials` in the `Credentials` tab. Choose the `OAuth client ID` option, `other` as Application type, enter a name and click on `create`. Now your new client ID and client secret is displayed, there you can press on `OK`. 
6. Next click on the download icon next to your OAuth 2.0 client ID and it should download a `.json` file. 
7. Open the file in an Editor copy what is inside.
8. Make a new file called `de.unistuttgart.iaas.amyassist.amy-plugin-calendar.properties`, write `CREDENTIALS_JSON=` then paste what you have copied before.
9. Save this file in `Amy/config`.

To connect your Google Calendar to Amy in the current state you have to run the backend and say or type any of the calendar grammar. The authentication will send a link to the console and make an attempt to open it right away in your standard browser. There you can give Amy the authorisation to use your Google Calendar. This will be saved into `\temp\calendarauth\StoredCredential`.

## Plugin features
The following segments will explain the various features the plugin provides. The commands presented will have jsgf form as there are sometimes too many possible alternatives for one command to list them entirely. You can read all about the jsgf form we use [here](https://github.com/AmyAssist/Amy/wiki/Annotations) at the paragraph `@Grammar`.

### Calendar events today and tomorrow
The command for Amy to get your calendar events today or tomorrow is `[which] events [do i have] [{today|tomorrow}]`.
If you don't tell Amy on which day she will ask `today or tomorrow?` and you can answer `(today|tomorrow)`.

### Next calendar events
The command for Amy to get your next `number` events, where `number` is an integer, is `what (is|are) my next [{number}] event`. If you don't say any number Amy will ask `How many events should i show?` and you can answer `{number} [event]`.

### Create new event
The command for Amy to set up a new event is `[create] new event` and it will trigger following dialogue:
* `What is the title of the event?`
  - `{title}`
* `Is it an all day event?`
  - `(yes|true|no|false)`
* `When does the event start?`
  - `[at] [the] {startdate} [at {starttime}]`
* `When does the event end?`
  - `[at] [the] {enddate} [at {endtime}]`
* `You can add a description to the event or just say no if you don't want to.`
  - `{description}`
* `You can add a location to the event or just say no if you don't want to.`
  - `{location}`
* `Do you want to receive a notification via email or as popup?`
  - `[via|as] (email|popup)`
* `How many minutes/ hours/ days earlier do you want to be reminded of the event?` 
  - `{remindertimevalue} (minutes|min|hours|days)`