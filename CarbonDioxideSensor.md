| Field | Required | Description |
|-------|----------|-------------|
| `autoReset` | No | [Automatically](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Auto%E2%80%90Reset) reset the sensor after a delay |
| `topicGetCarbonDioxideDetected` | Yes | Whether or not the sensor has detected carbon dioxide |
| `topicGetCarbonDioxideLevel` | No | The current carbon dioxide level |
| `topicGetCarbonDioxidePeakLevel` | No | The peak carbon dioxide level |
| `topicGetStatusFault` | No | Whether or not the sensor has a generic fault |
| `topicGetStatusTampered` | No | Whether or not the sensor has been tampered with |
| `valueCarbonDioxideDetected` | Yes | Accessory has detected carbon dioxide |
| `valueFault` | No | Accessory has a fault |
| `valueTampered` | No | Accessory has been tampered with |
