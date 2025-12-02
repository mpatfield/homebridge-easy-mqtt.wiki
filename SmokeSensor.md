| Field | Required | Description |
|-------|----------|-------------|
| `autoReset` | No | [Automatically](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Auto%E2%80%90Reset) reset the sensor after a delay |
| `topicGetSmokeDetected` | Yes | Whether or not sensor has detected smoke |
| `topicGetStatusFault` | No | Whether or not the sensor has a generic fault |
| `topicGetStatusTampered` | No | Whether or not the sensor has been tampered with |
| `valueSmokeDetected` | Yes | Accessory has detected smoke |
| `valueFault` | No | Accessory has a fault |
| `valueTampered` | No | Accessory has been tampered with |
