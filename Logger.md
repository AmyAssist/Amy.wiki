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

If DI can't be used or the Class is not a Service use the LoggerFactory to get a logger for that class

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class MyClass {
	private final Logger logger = LoggerFactory.getLogger(MyClass.class);
...
```

The [logger api](https://www.slf4j.org/api/org/slf4j/Logger.html) is very simple.
