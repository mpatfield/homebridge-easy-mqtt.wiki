⚠️ `ElectricalMeter` and `ElectricalSensor` are Matter-only accessories. Please read the [Matter Support](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Matter-Support) wiki first.

In Apple Home, `ElectricalMeter` and `ElectricalSensor` are not displayed like a typical accessory. You can find the values by clicking on "Energy". Easy MQTT supports Current, Power, and Voltage, but Apple currently displays only Power. The others are implemented in case Apple adds support in the future.

`ElectricalMeter` and `ElectricalSensor` behave very similarly, but they are displayed slightly differently. With `ElectricalMeter` it shows each of the meters, but the total displayed at the top level is the last received value. `ElectricalSensor` does not display the individual elements, but it sums the values.

<br/>
<img align="top" width="100" src="https://github.com/user-attachments/assets/179d7148-e998-4aeb-9eeb-b49f0e692cf2" />
<img align="top" width="150" src="https://github.com/user-attachments/assets/ab3d6914-df2f-4c1c-aa41-f81229c25b36" />
<img align="top" width="523" src="https://github.com/user-attachments/assets/1b8b6475-4f53-4dd4-a747-7ee1621dd19d" />
<br/><br/>

| Field | Required | Description |
|-------|----------|-------------|
| `topicGetCurrent` | No | Electrical current in Amperes |
| `topicGetPower` | No | Electrical power in Milliwatts |
| `topicGetVoltage` | No | Electrical voltage in Millivolts |

Since Power and Voltage are expecting `millis`, you may need to use [Value Transformers](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Advanced-Topic-Notation#value-transformer) to adjust the value you receive via MQTT.