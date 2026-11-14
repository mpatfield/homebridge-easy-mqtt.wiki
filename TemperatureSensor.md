| Field | Required | Description |
|-------|----------|-------------|
| `temperatureUnits` | No | The temperature units of the incoming value supplied by the sensor, `C` for Celsius (default) `F` for Fahrenheit |
| `minimumTemperature` | No | The lowest possible temperature in the `temperatureUnits` above |
| `maximumTemperature` | No | The highest possible temperature in the `temperatureUnits` above |
| `topicGetCurrentTemperature` | Yes | The current temperature of the sensor |
| `temperatureUnits` | No | The temperature units of the incoming value supplied by the sensor, `C` for Celsius (default) `F` for Fahrenheit |
| `topicGetStatusFault` | No | Whether or not the sensor has a generic fault |
| `topicGetStatusTampered` | No | Whether or not the sensor has been tampered with |
| `valueFault` | No | Accessory has a fault |
| `valueTampered` | No | Accessory has been tampered with |
