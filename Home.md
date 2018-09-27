Welcome to the Amy wiki!

Amy is a personal assistance system, which tries to use as few cloud services as necessary.

The main audience of this wiki are developers, who want to contribute or just understand the code.
If you are looking for instructions on how to install Amy look in our [README](https://github.com/AmyAssist/Amy/blob/dev/README.md).

Our code is based on some rough [architecture sketches](https://github.com/AmyAssist/Amy/wiki/Architecture).
A short explanation of how we use issues can be found [here](https://github.com/AmyAssist/Amy/wiki/Issues).

## Building
Due to an [issue](https://github.com/AmyAssist/Amy/issues/246) with jersey and an [issue](https://github.com/AmyAssist/Amy/issues/247) with MaryTTS, the project currently only builds with java 8.

### IDE
We are using Eclipse to develop Amy.
In git the required eclipse config are present, for Eclipse Oxygen and Eclipse Photon.
IntelliJ can also be used, by importing the project as eclipse project.

## The code

Our project can be seperated in to major parts. The framework and the plugins.

The framework mainly consist of these parts:
 - The [core](https://github.com/AmyAssist/Amy/wiki/Core)
 - The [dependency injection](https://github.com/AmyAssist/Amy/wiki/Dependency-Injection-(DI))
 - The [http server](https://github.com/AmyAssist/Amy/wiki/HTTP-Server)
 - The [message hub](https://github.com/AmyAssist/Amy/wiki/Message-Hub)
 - The rest resources of the framework
 - The main part of the [web app](https://github.com/AmyAssist/Amy-Web)
 - The [dialog system](https://github.com/AmyAssist/Amy/wiki/Dialog-system)

Then there are currently the following plugins:
 - [Example and Hello World](https://github.com/AmyAssist/Amy/wiki/Example-and-Hello-World-Plugin)
 - [Alarmclock](https://github.com/AmyAssist/Amy/wiki/Alarm-Clock-Plugin)
 - [Calendar](https://github.com/AmyAssist/Amy/wiki/Calendar-Plugin)
 - [Email](https://github.com/AmyAssist/Amy/wiki/Email-Plugin)
 - [Navigation](https://github.com/AmyAssist/Amy/wiki/Navigation-Plugin)
 - [Spotify](https://github.com/AmyAssist/Amy/wiki/Spotify-Plugin)
 - [Systemtime](https://github.com/AmyAssist/Amy/wiki/Systemtime-Plugin)
 - [Timer](https://github.com/AmyAssist/Amy/wiki/Timer-Plugin)
 - [Weather](https://github.com/AmyAssist/Amy/wiki/Weather-Plugin)
 - [Tosca](https://github.com/AmyAssist/Amy/wiki/Tosca-Plugin)

## How To's
 - [How to create a plugin](https://github.com/AmyAssist/Amy/wiki/How-to-create-a-plugin)
 - [How to test](https://github.com/AmyAssist/Amy/wiki/How-to-Test)
