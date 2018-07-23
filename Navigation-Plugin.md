# Plugin info
This plugin provides some navigation functions. The locations, which will in the following be described as point A and point B have to be entered into the Amy location registry. To start with, there are the three locations home, work and mother implemented.

The first function is to [calculate the time](https://github.com/AmyAssist/Amy/wiki/Navigation-Plugin#route-time) it takes from point A to point b with a chosen mean of transport. It can also calculate which mean of transport is the [fastest](https://github.com/AmyAssist/Amy/wiki/Navigation-Plugin#fastest-transport) to get from point A to point B. The last useful feature is, that Amy can tell you [when you have to start](https://github.com/AmyAssist/Amy/wiki/Navigation-Plugin#when-do-i-have-to-start) your route to arrive at point B to a desired time.

## Plugin features
The following segments will explain the various features the plugin provides. The commands presented will have jsgf form as there are sometimes too many possible alternatives for one command to list them entirely. You can read all about the jsgf form we use [here](https://github.com/AmyAssist/Amy/wiki/Annotations) at the paragraph `@Grammar`.

### Route time
To calculate the route time from a starting point A to your destination point B the speech command is  
`from (home|work|mother) to (home|work|mother) by (car|transport|bike)`.  
If you want the route time calculated to a different time of the day you can use the speech command  
`from (home|work|mother) to (home|work|mother) by (car|transport|bike) at (# o clock| (#|quarter) (past|to) #)`.  
There might be differences in the results due to traffic issues or different departure time of public transports.

### Fastest transport
To calculate the fastest transport from your starting point A to your destination point B, there is the speech command  
`best transport from (home|work|mother) to (home|work|mother) now`.

### When do I have to start?
There are multiple possible speech commands to ask Amy when you have to start at point A to be at a certain time at point.  The first possible speech command is  
`when i have to leave (home|work|mother) to get to (home|work|mother) at (# o clock | ((#| quarter) (past|to) #)`.  
The second possible speech command is  
`when i have to leave (home|work|mother) to get (home|work|mother) at (# o clock| ( #|quarter) (past|to) #) by (bus|train|transit)`.