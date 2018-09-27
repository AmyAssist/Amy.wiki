# Plugin info
This plugin provides you the actual systemtime and date. The existing functionalities make it possible to get the actual time, date and year.

## Plugin features
The following segments will explain the various features the plugin provides. The commands presented will have agf form  as there are sometimes too many possible alternatives for one command to list them entirely. For all possible command variation see in [SystemTimeSpeech.aim.xml](https://github.com/AmyAssist/Amy/blob/dev/plugins/systemtime/src/main/resources/SystemTimeSpeech.aim.xml) You can read all about the agf form and dialogs [here](https://github.com/AmyAssist/Amy/wiki/Dialog-system).

### Time
The command for Amy to tell you the actual systemtime is `[what|tell me the] time [is it]`.
### Date
The command for Amy to tell you the actual date is `[what|tell me] [is] [the] (date|day) [is] [today]`.
### Year
The command for Amy to tell you the actual year is `[what|tell me the] year [do we have|is it|are we living in]`.
### Day of the week
Following command: `[what] (week day|day [of the] week) [do we have|is|was] [the] [{date}]`. <br>
You can ask `what week day do we have today` and Amy will answer you this question. <br>
If you don't add `today|tomorrow` or any date she will ask `At which date?` and you can answer with `today` or `tomorrow` or a date. 
### How many days
You can ask Amy how many days are between today and any other date with the following command: <br>
`How many days [have passed] (until|since) [the {date}]` <br>
If the date is missing she will ask `Which date?` and you can answer with a date.