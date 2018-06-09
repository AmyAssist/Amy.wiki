# Basic Structure

the basic structure of a plugin consists of two classes
* a service class
* a speech class

optional components
* a rest class
* (not jet) a console class

## Service class
the service class is not only used internally in your plugin it can be used by other plugins.
its best practice to create a interface of the service.
Take note of the possible Annotations needed for Dependency Injection. [Annotations Wiki Article](https://github.com/AmyAssist/Amy/wiki/Annotations)  
A complete example can  be found [here](https://github.com/AmyAssist/Amy/tree/dev/plugins/example/src/main/java/de/unistuttgart/iaas/amyassist/amy/plugin/example)

## Speech class

This class is used by the core to extract the grammars needed to activate your plugin functionality.
The grammars have to be above the corresponding method in the form shown [here ](https://github.com/AmyAssist/Amy/wiki/Annotations).  
Every method using the @Grammar annotation may be called by the core, thats why they have to be `public` and need to return a `String`. This String is the corresponding output (via speech or commandline) from Amy.   
  
Example:  
```
@Grammar(timer at # oh #)  
public String setAlarm(String[] param){  
    return "Timer is set at " + param[2] + " " + param[4]; 
}
```
  
Note that `String[] param` has to be used. It contains the input received via Speech or Commandline.   
In this example param contains `{"timer", "at", "13", "oh", "23"}` if the user said something like `amy alarm set timer at 13 oh 23`. Where alarm is the keyword of the plugin.  


