This page show nearly all plugin speech commands. For more details look in the respective plugin wiki article  

## Alarmclock
- [set|create] [an|a|new] alarm [(at|for|on) {time}] [today|tomorrow]
  - [(at|for|on)] {time}
- (delete|reset) all alarms
- delete alarm {number}
- deactivate alarm {number}
- activate alarm {number}
- (get|read) alarm [number] {number}
- get all alarms
- edit alarm {number} to {time} [today|tomorrow]

## Calendar
- [what (is|are)] my next [{number}] (events|appointments)
  - {number} [events|appointments]
- [which|what|do i have] [any] [is in my] (calendar|events|appointments) [do i have] [at] [{date}]
  - {date}
- [create|make] new [{allday}] (event|appointment) [from [the] {start}] [(to|until) [the] {end}] [with {remindertype} [notification]] [ [at] {remindertime} [earlier] ] [(named|called) {title}]
  - {title}
  - (yes|true|no|false)
  - [at] [the] {startdate} [at {starttime}]
  - [at] [the] {enddate} [at {endtime}]
  - {description}
  - {location}
  - [via|as] (email|popup)
  - {amyinteger} (minutes|min|hours|days)

## E-Mail
- [do i have|are there] [any] new [important] (messages|mails|miles)
- connect to [amy] mail
- disconnect from [amy] mail
- how many [new] [important] (messages|mails|miles) [do i have]
- (read|get) (all|{amyinteger}) [important] (messages|mails)

## Example
- say hello
- repeat (hello|good morning|something) [{amyinteger} times]
  - {amyinteger} times
- get contacts
- test contacts registry
- test location registry
- test custom registry

## Mensa
- ([tell me] what [s|is|does] (the mensa offer|for (lunch|dinner))|i wonder if i will eat) [{amydate}]

## Navigation
`{mode} = (car|public transport|bike)`

`{time} = ({amytime}|{amydatetime})`

`{start} & {end} = tag from location registry or an address`

- when [do] i have to (go|leave) [by `{mode}`]
  - [from] `{start}`
  - [to] `{end}`
  - [by] `{mode}` 
  - [at] `{time}`
- when [do] i have to go from `{start}` to {end} [`{mode}`] [at `{time}`]
  - [by] `{mode}` 
  - [at] `{time}`
- best transport
  - [from] `{start}`
  - [to] `{end}`
  - [at] `{time}`
- best transport from `{start}` to `{end}` [at `{time}`]
  - [at] `{time}`
- route [by `{mode}`]
  - [from] `{start}`
  - [to] `{end}`
  - [by] `{mode}` 
  - `{time}`
- [route] from `{start}` to `{end}` by `{mode}` [[at]`{time}`]

## Social
- (hello|hi|good (morning|evening|day)) [amy]
- (i am | my name is) `{name}`
- (what|whats) (is|s) your name
- ((what|whats) (is|s) (up|going on)|whatsapp)
- how (are you [feeling]| do you [feel])
- (what (can|may) i ask you [about] | help [me]) [[with] [the plugin] `{pluginname}`]
- (what plugins are installed | (tell me about your [installed] | installed) plugins)
- tell me about `{plugin}`
  - [about] `{plugin}`
- ((tell me|say) (a joke|something funny)|make me laugh)
- what [does] the fox say
- valar morghulis
- what do your (elfeyes|elf eyes) see
- (1|one) does not simply
- (say|repeat) `{phrase}`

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