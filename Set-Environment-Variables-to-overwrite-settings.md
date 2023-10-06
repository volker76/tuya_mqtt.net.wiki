global settings default values can be overwritten by using environment variables.

Note the '__' as double-underscore

### default values
```
   Global__ExceptionsHealthDegraded = 10
   Global__ExceptionsUnhealthy = 40
   Global__MqttDisconnectUnhealthy = 00:10:00 # 10 minutes
   Global__MqttReconnect = true               # automatically reconnect to MQTT in case of connection loss
```

### enable general debug logging
```
   Logging__LogLevel__Default=Debug           
```