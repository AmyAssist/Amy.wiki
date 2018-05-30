# @Grammar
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
`@Grammar(weather (today|tomorrow) [at # [#]] (AM|PM)])`

(some) possible sentences corresponding to weather grammar: 
* "weather today at 10 PM"
* "weather tomorrow at 9 29 AM"
* "weather today"
* etc