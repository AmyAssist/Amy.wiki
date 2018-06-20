# Use the Logger
You can use the DI to get a logger.
It is important that you use the correct Logger `org.slf4j.Logger`.

``` java
import org.slf4j.Logger;

@Service
public class MyService {
	@Reference
	private Logger logger;

...
		this.logger.info("important info");
```

If DI can't be used or the Class is not a Service use the `LoggerFactory` to get a logger for that class.

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class MyClass {
	private final Logger logger = LoggerFactory.getLogger(MyClass.class);
...
```

The [logger api](https://www.slf4j.org/api/org/slf4j/Logger.html) is very simple.
## Log level
The five logging levels used by Log are (in order):

1. trace (the least serious)
2. debug
3. info
4. warn
5. error (the most serious)

# Debugging
To debug a problem you want more verbose output from amy.
Therefore you can lower the logger log level in the `core/src/main/resources/logback.xml` root logger.
You don't have to change any code, the logger prints all logged data higher or equal to the log level to the console.