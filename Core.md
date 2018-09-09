The core is the central part of the Java application.

The core uses the plugin loader to load the plugins. In that process it also analyses the [annotations](https://github.com/AmyAssist/Amy/wiki/Annotations) to pass classes to the [DI](https://github.com/AmyAssist/Amy/wiki/Dependency-Injection-(DI)) and the natural language processing.

## Categories
The core contains a few major sub categories:
 - The [plugin manager](https://github.com/AmyAssist/Amy/wiki/PluginManager)
 - The natural language processing
 - The [audio system](https://github.com/AmyAssist/Amy/wiki/AudioSystem)
 - The speech classes
   - Speech recognition
   - [Text to speech](https://github.com/AmyAssist/Amy/wiki/Text-To-Speech)
 - The [MessageHub](https://github.com/AmyAssist/Amy/wiki/MessageHub)
 - The persistence classes
   - Database connection
   - Registry

## Services
All services must be deployed with a deployment descriptor.
This is a file in the jar `META-INF/de.unistuttgart.iaas.amyassist.amy.core.di.Services` in this file the full name of the Service must be added in a single line.
Each maven project can have it's own `META-INF/de.unistuttgart.iaas.amyassist.amy.core.di.Services` file.
They will be combined at build time or available on the classpath (in case of eclipse).
This is done with the `maven-shade-plugin` [transformers](https://maven.apache.org/plugins/maven-shade-plugin/examples/resource-transformers.html).

**TL;TR** as Service developer add the full name of the service class to `META-INF/de.unistuttgart.iaas.amyassist.amy.core.di.Services`

List of Services provided by the core and can be used by other Services:
* [Environment](https://github.com/AmyAssist/Amy/blob/dev/api/src/main/java/de/unistuttgart/iaas/amyassist/amy/core/io/Environment.java)
* [ConfigurationManager](https://github.com/AmyAssist/Amy/blob/dev/api/src/main/java/de/unistuttgart/iaas/amyassist/amy/core/configuration/ConfigurationManager.java)
* [ConfigurationLoader](https://github.com/AmyAssist/Amy/blob/dev/api/src/main/java/de/unistuttgart/iaas/amyassist/amy/core/configuration/ConfigurationLoader.java)
* [Logger](https://github.com/AmyAssist/Amy/wiki/Logger)