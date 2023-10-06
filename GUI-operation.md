## Main page

<img src="https://github.com/volker76/tuya_mqtt.net/blob/master/doc/wiki/start.png" width=50%/>

## Settings

<img src="https://github.com/volker76/tuya_mqtt.net/blob/master/doc/wiki/settings.png" width=70%/>

### Tuya settings (optionally)
* enter the cloud credentials to allow the service to read device data from the cloud API
* select the region where the devices are registered
* test "Try Connect" to verify the proper settings

### MQTT settings
* enter **FQDN or IP**, **port** (default is 1883)
* enable **TLS** switch if the MQTT broker require a secured connection
* enable **Authentication** if needed, enter username and password
* use a **topic name** to get all the device information published in a sub folder 
* "Test Connection" to verify MQTT settings to be correct 

### Save settings 
click the button
<img src="https://github.com/volker76/tuya_mqtt.net/blob/master/doc/wiki/save.png" width=100/>

The data is saved in the docker container as /app/DataDir/MQTTsettings.json
```yaml
{
  "MQTT": {
    "MqttHost": "192.168.3.24",
    "MqttPort": 1883,
    "MqttAuthentication": true,
    "MqttUser": "ipsymcon",
    "MqttPassword": "*******",
    "MqttTopic": "tuya",
    "MqttV5": false,
    "MqttTls": false,
    "MqttNoFragmentation": false
  },
  "TuyaAPI": {
    "TuyaAPIAccessID": "###########",
    "TuyaAPISecret": "###########",
    "TuyaAPIRegion": 3
  }

.... more data here ....

}
``` 
## MQTT client status
<img src="https://github.com/volker76/tuya_mqtt.net/blob/master/doc/wiki/mqttStatus.png" width=50%/>

* a green connection status verifies an established link to the MQTT server
* the **Broker:** item is the data subscribed to the item **_$SYS/broker/version_** 

## TUYA Devices
[continue here](https://github.com/volker76/tuya_mqtt.net/wiki/GUI-operation-for-new-TUYA-devices)

## Log
see the service activities and error messages in this window.

<img src="https://github.com/volker76/tuya_mqtt.net/blob/master/doc/wiki/log.png" width=50%/>

Click on the 'floppy disk' icon to download the current log. The download log will contain more error descriptions and data to identify the problem.  