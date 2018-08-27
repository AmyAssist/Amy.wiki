The message hub is a way to communicate between multiple instances of Amy or even between multiple parts of one instance.

Currently the backend for this is MQTT, so for running Amy you need to have a MQTT Broker on your System.
The path of the broker defaults to `tcp://localhost` and can be configured in the mqtt.config.properties file.
