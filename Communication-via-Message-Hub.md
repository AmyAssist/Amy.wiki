The message hub in the framework is a programatic API to publish and subscribe to topics using [MQTT](https://mqtt.org/). 

Take a look at the [MQTT Standard](https://mqtt.org/tag/standard) to get an overview of topics, QoS etc. If your not familiar with it already. 

Take note that we do not support leading `/` for example `/smarthome/location/room` is not supported. 

We restrict first topic levels to the following system level topics:
* `smarthome`
* `system`
* `user`
* `info` 

## System Level Topics 

### `smarthome`
Examples:
* `smarthome/home/kitchen`
* `smarthome/home/`

The 2nd and 3rd topic levels specify the location like this: smarthome/location/room  

Every topic level after this can be used as desired.  

### `system`
tba
### `user`
tba
### `info` 
tba