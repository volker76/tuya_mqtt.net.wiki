## Publishing MQTT data items

All monitored (connected) devices ([see WIKI here](https://github.com/volker76/tuya_mqtt.net/wiki/GUI-operation-for-TUYA-devices#connected-devices)) publish their datapoints under the 

`MAIN MQTT Topic/<device ID or name>/DPx`

for example, a device bfcac4e... 
![MQTT Explorer example](https://github.com/volker76/tuya_mqtt.net/blob/master/doc/wiki/MQTTExplorer.png)

publishes a data items 1 under `tuya/bfcac4e409xxxxxxxxx/DP1` , and so also 9,18,19...26

additionally a item "TS" is published, representing the timestamp of the most recent update activity.

## Controlling data items

Each data point also can be written to. If the data point is writeable is device dependent. 

Writing is done by adding `command` to the topic. 

In the above ecample, changing the switch could be achieved by sending False/True to `tuya/bfcac4e409xxxxxxxxx/DP1/command`
![Publishing data to MQTT topic/command](https://github.com/volker76/tuya_mqtt.net/blob/master/doc/wiki/MQTTExplorerWrite.png)
