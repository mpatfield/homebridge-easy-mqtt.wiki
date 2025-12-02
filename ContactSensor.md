| Field | Required | Description |
|-------|----------|-------------|
| `autoReset` | No | [Automatically](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Auto%E2%80%90Reset) reset the sensor after a delay |
| `topicGetContactSensorState` | Yes | Whether or not sensor has detected contact |
| `topicGetStatusFault` | No | Whether or not the sensor has a generic fault |
| `topicGetStatusTampered` | No | Whether or not the sensor has been tampered with |
| `valueContactDetected` | Yes | Accessory has detected contact |
| `valueFault` | No | Accessory has a fault |
| `valueTampered` | No | Accessory has been tampered with |
