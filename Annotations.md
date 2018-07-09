# Annotations used for Dependency Injection

Dependency Injection manages and injects run-time dependencies like objects.
To do this DI have to know which Services exists and the runtime dependencies they have.
There are many ways to provide this information, e. g. config files, naming conventions, api, Decorators/Annotations.
We use Annotations because they are simple to use and visible in the code.

## `@Service`
The `@Service`-Annotation is used to tell the DI that the annotated class should be managed.
So other Services can have the Service as a dependency.
Important to note is the separation of the implementation and the interface definition.
The `@Service`-Annotation declares the Implementation and the parameter is the interface of the Service.

``` Java
@Service(SimpleServiceAPI.class)
class MyService implements SimpleServiceAPI {
...
}
```

The implementation and the interface can be the same.
``` Java
@Service(SimpleService.class)
class SimpleService {
...
}
```

## `@Reference`
The `@Reference`-Annotation declares the runtime dependencies of Service implementation.
The DI hide implementation details of dependencies, so a Service only has to know the interface of the dependency and not the class that implements that interface.
``` Java
@Service(SimpleServiceAPI.class)
class MyService implements SimpleServiceAPI {
    @Reference
    private MailServiceAPI mailService;

    @Override
    public void sentMessage() {
        this.mailService.sendMail(...);
    }
}
```

# Annotations used in the Speech Class of Plugins

## The Amy Grammar Format used in `@Grammar`
This annotation is used to tell the core how to activate your plugin via speech recognition or similar services.
Use them above the corresponding methods.

The syntax is derived from [jsgf](https://www.w3.org/TR/jsgf/) with special characters for pre defined grammar rules and some limitations like no kleene star. 

### Basics
The Amy Grammar Format consists of sentences, the main sentence is the string specified in the @Grammar Annotation.     Sentences are Strings containing any number of OR Groups, Optional Groups, Words and Rules in any order.    
OR groups and optional groups may contain one or more sentences them selfs. This means recursion is possible.  
For example: `@Grammar("test (test2 | test3 [test4|test5])")` is a valid grammar in AGF.   
Where `test (test2 | test3 [test4|test5])` , `test2`, `test3 [test4|test5]`, `test4` and `test5` are sentences.  

Longer AGF grammars will most likely be harder for the speech recognition to spot. Try to keep them light.  

Internally AGF grammars are represented by tree structures.  
These structures can be parsed in valid JSGF Grammars, which are used by the Speech Recognizer.  
But they are also used to map any natural language input to the corresponding `@Grammar` Annotation.  
More details can be found in the natlang package in core. _(not merged yet)_  

The validity of AGF strings will be checked after loading the plugin. _(not merged yet)_  

### **OR Groups**
These groups may contain one or more sentences seperated by `|`. 
#### Example:
* `(word1|word2)` - word1 or word2 has to be used
* `word6 (word7|word8)` - possible sentences: "word6 word7", "word6 word8"

### **Optional Groups**
Optional groups work just like OR groups, but they are not necessary in the input.  
They may contain one or more sentences seperated by `|`
#### Example:
* `[word3]` - word3 is optional
* `[word4|word5]` - word4 or word5 can be used

### **Custom Rules**
These rules are predefined to prevent every developer from using similar patterns. Like Numbers.
Right now the only custom rule implemented are numbers ranging from 0 to 99.
A number may not follow another number, without this limitation the speech recognition will have a hard time.

#### Example:
* `word9 # oh #` - word9 followed by a number followed by `oh` and then followed by another number

### List of all predefined rules:
(more to come)
* `#` - a number from 0 to 99

### Usage hints
* try to avoid too general keywords like ("turn on" or "activate")
* try to avoid too many words splitted by an "or" at the same time (word1|word2|word3|word4|..|...)

### More Examples
`@Grammar(weather (today|tomorrow) [at # [oh #] (AM|PM)])`

(some) possible sentences corresponding to weather grammar: 
* "weather today at 10 PM"
* "weather tomorrow at 9 oh 29 AM"
* "weather today"
* etc

### Possible Future Features
* Custom rules might be able to be defined by plugins them selfs
* Add Grammars during runtime