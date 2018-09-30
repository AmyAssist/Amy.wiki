# Plugin info
This plugin provides you the most important weather data for the following days. It is possible to get the weather forecast for [today](https://github.com/AmyAssist/Amy/wiki/Weather-Plugin#weather-today), [tomorrow](https://github.com/AmyAssist/Amy/wiki/Weather-Plugin#weather-tomorrow), [the weekend](https://github.com/AmyAssist/Amy/wiki/Weather-Plugin#weather-weekend) and the [current week](https://github.com/AmyAssist/Amy/wiki/Weather-Plugin#weather-week).  
The information given includes the temperature maximum and minimum as well as the probability and sort of precipitation. On top of that it shows you the time of the sunrise and the sunset.  
This feature is also available in our [web app](https://github.com/AmyAssist/Amy-Web).

## How to setup
For this plugin you will need an account on [Dark Sky](https://darksky.net/dev) to get an API:
1. Go to [Console](https://darksky.net/dev/account) and copy your Secret Key.
2. Create a new file called `de.unistuttgart.iaas.amyassist.amy-plugin-weather.properties`, write `DARKSKY_API_SECRET=` then paste what you have copied before.
3. Save this file in `Amy/config`.

## Plugin features
The following segments will explain the various features the plugin provides. The commands presented will have agf form  as there are sometimes too many possible alternatives for one command to list them entirely. For all possible command variation see in [WeatherSpeech.aim.xml](https://github.com/AmyAssist/Amy/blob/dev/plugins/weather/src/main/resources/WeatherSpeech.aim.xml) You can read all about the agf form and dialogs [here](https://github.com/AmyAssist/Amy/wiki/Dialog-system).
### Weather today
The command for Amy to get your weather report for today is `weather today`.  
The informations given include the temperature maximum and minimum as well as the probability and sort of precipitation. On top of that it shows you the time of the sunrise and the sunset. 

### Weather tomorrow
The command for Amy to get your weather report for today is `weather tomorrow`.  
The informations given include the temperature maximum and minimum as well as the probability and sort of precipitation. On top of that it shows you the time of the sunrise and the sunset. 

### Weather weekend
The command for Amy to get your weather report for the following weekend is `weather weekend`.  
The informations given include the temperature maximum and minimum as well as the probability and sort of precipitation. On top of that it shows you the time of the sunrise and the sunset for saturday and sunday.

### Weather week
The command for Amy to get your weather report for the following week is `weather week`.  
The informations given include the most important weather data for the next seven days.  

## Weather in <location name>
This command reads the current weather at almost any location on earth. The full grammar is:
`[(whats|what is)] [the] weather [like] in {locationname}`

Examples:


<img width="505" alt="bildschirmfoto 2018-09-24 um 15 47 20" src="https://user-images.githubusercontent.com/1275898/45955895-623de280-c011-11e8-90c6-5ddeb9b32f50.png">
