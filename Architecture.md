# Hardware
The hardware architecture of our system is based on a Master-Slave concept, with one Master and a number of slaves.
Our software will be the same on the master and the slaves, just configured differently.
On the master there is also a MQTT message broker.
The communication between all Nodes is done with MQTT.

![Hardware Diagram](https://raw.githubusercontent.com/wiki/AmyAssist/Amy/AmyHardwareDiagram.png)

# Software
## Components
![Component Diagram](https://raw.githubusercontent.com/wiki/AmyAssist/Amy/AmyArchitecture.png)

## Classes
Detailed information about the classes can be found in the JavaDoc.