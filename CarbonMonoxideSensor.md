| Field | Required | Description |
|-------|----------|-------------|
| `autoReset` | No | [Automatically](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Auto%E2%80%90Reset) reset the sensor after a delay |
| `topicGetCarbonMonoxideDetected` | Yes | Whether or not the sensor has detected carbon monoxide |
| `topicGetCarbonMonoxideLevel` | No | The current carbon monoxide level |
| `topicGetCarbonMonoxidePeakLevel` | No | The peak carbon monoxide level |
| `topicGetStatusFault` | No | Whether or not the sensor has a generic fault |
| `topicGetStatusTampered` | No | Whether or not the sensor has been tampered with |
| `valueCarbonMonoxideDetected` | Yes | Accessory has detected carbon monoxide |
| `valueFault` | No | Accessory has a fault |
| `valueTampered` | No | Accessory has been tampered with |