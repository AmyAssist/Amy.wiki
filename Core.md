The core is the central part of the Java application.

The core uses the plugin loader to load the plugins. In that process it also analyses the [annotations](https://github.com/AmyAssist/Amy/wiki/Annotations) to pass classes to the [DI](https://github.com/AmyAssist/Amy/wiki/Dependency-Injection-(DI)) and the natural language processing.

The core contains a few major sub categories:
 - The plugin manager
 - The natural language processing
 - The speech classes
   - Speech recognition
   - [Text to speech](https://github.com/AmyAssist/Amy/wiki/Text-To-Speech)
 - The persistence classes
   - Database connection
   - Registry

List of Services provided by the core and can be used by other Services:
* [Environment](https://github.com/AmyAssist/Amy/blob/dev/api/src/main/java/de/unistuttgart/iaas/amyassist/amy/core/io/Environment.java)
* [ConfigurationLoader](https://github.com/AmyAssist/Amy/blob/dev/api/src/main/java/de/unistuttgart/iaas/amyassist/amy/core/configuration/ConfigurationLoader.java)
* [Logger](https://github.com/AmyAssist/Amy/wiki/Logger)