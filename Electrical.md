⚠️ `ElectricalMeter` is a Matter-only accessory. Please read the [Matter Support](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Matter-Support) wiki first.

In Apple Home, `ElectricalMeter` is not displayed like a typical accessory. You can find the values by clicking on "Energy". Easy MQTT supports Current, Power, and Voltage, but currently Apple only displays Power. The others are implemented in case Apple decideds to add support in the future.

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

Since Power and Voltage are expecting `millis`, you may need to [Value Transformers](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Advanced-Topic-Notation#value-transformer) to adjust the value you recieve via MQTT.