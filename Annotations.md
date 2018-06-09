# Annotations used for Dependency Injection

Dependency Injection manages and injects run-time dependencies like objects.
To do this DI have to know which Services exists and the runtime dependencies they have.
There are many way to provide this information, e. g. config files, naming conventions, api, Decorators/Annotations.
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

## `@Grammar`
This annotation is used to tell the core how to activate your plugin via speech recognition.
Use them above the corresponding methods.

The syntax is basically [jsgf](https://www.w3.org/TR/jsgf/) with special characters for pre defined grammar rules. 

### Basics
* `(word1|word2)` - word1 or word2 have to be used
* `[word3]` - word3 is optional
* `[word4|word5]` - word4 or word5 can be used, but are optional
* `word6 (word7|word8)` - possible sentences: "word6 word7", "word6 word8"
* `(word9)+` - word9 on ore more times("at least once")
* `(word10)*` - word 10 as often as wanted

[jsgf](https://www.w3.org/TR/jsgf/) is capable of much more, but keep it simple. I am not sure if the speech recognition supports more advanced features (like kleene star etc)

### List of pre defined rules:
(more to come)
* `#` - a number from 0 to a million

### Usage hints
* try to avoid too general keywords like ("turn on" or "activate")
* try to avoid too many words splitted by an "or" at the same time (word1|word2|word3|word4|..|...)

### Examples
`@Grammar(weather (today|tomorrow) [at # [oh #] (AM|PM)])`

(some) possible sentences corresponding to weather grammar: 
* "weather today at 10 PM"
* "weather tomorrow at 9 oh 29 AM"
* "weather today"
* etc