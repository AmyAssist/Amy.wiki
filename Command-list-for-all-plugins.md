This page show nearly all plugin speech commands. For more details look in the respective plugin wiki article  

## Alarmclock
- get all alarms
- get alarm {number}
- (set|create) (alarm) [(at|for|on) {time}] [{day}]
- delete all alarms
- delete alarm {number}
- deactivate alarm {number}
- activate alarm {number}
- edit alarm {number} to {time} [{day}]

## Calendar
- [which|what|do i have] [any] (events|appointments) [do i have] [at] [{date}]
  - {date}
- what (is|are) my next [{number}] event
  - {number} [event]
- [create|make] new [{allday}] (event|appointment) [from [the] {startdate} [at {starttime}]] [(to|until) [the] {enddate} [at {endtime}]] [with {remindertype} [notification]] [[at ]{remindertime}[ earlier]] [(named|called) {title}]
  - {title}
  - (yes|true|no|false)
  - [at] [the] {startdate} [at {starttime}]
  - [at] [the] {enddate} [at {endtime}]
  - {description}
  - {location}
  - [via|as] (email|popup)
  - {remindertimevalue} (minutes|min|hours|days)

## E-Mail
- [do i have|are there] new [{important}] (messages|mails)
- how many [new] [{important}] (messages|mails|miles) [do i have]
- read ({selection}) [{important}] (messages|mails)
  - {selection} can be "all" or a certain amount as number
- disconnect from mail

## Example

## Mensa

## Navigation
- when i have to go from {start} to {end} by {car|public transport|bike} at {date|time}
- best transport from {start} to {end} at {date|time}
- from {start} to {end} by {car|public transport|bike} at {date|time} 
### Dialogs
- when i have to go
  - [from] {start}
  - [to] {end}
  - [by] {car|public transport|bike} 
  - [at] {date|time}
- best transport
  - [from] {start}
  - [to] {end}
  - [at] {date|time}
- route 
  - [from] {start}
  - [to] {end}
  - [by] {car|public transport|bike} 
  - [at] {date|time}

## Social

## Spotify  
- get music devices
- get current song
- back
- skip
- pause/stop
- resume
- play some music
- set music volume to full|mute|up|down
- set music volume to {number} percent
- get [{number}] own|featured playlists
- play own|featured playlist {number}
- play this song|album|artist|playlist
### Dialogs
- play following song|album|artist|playlist
  - {name to play}
- set music device by name
  - {name from a device}

## Systemtime
- [what|tell me the] time [is it]
- [what|tell me] [is] [the] (date|day) [is] [today]
- [what|tell me the] year [do we have|is it|are we living in]
### Dialogs
- [what] (week day|day [of the] week) [do we have|is|was] [the] [{date}]
  - {date}
- How many days [have passed] (until|since) [the {date}]
  - {date}

## Timer
- get all timers
- get timer {number}
- (set|create) timer (for|on|at) [hour] [minute] [second]
- delete all timers
- delete timer {number}
- pause timer {number}
- (resume|reactivate) timer {number}
- when (does|is) timer {number} (ringing|ring)

## Tosca

## Weather