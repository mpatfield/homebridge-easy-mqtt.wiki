⚠️ `ElectricalMeter` is a Matter-only accessory. Please read the [Matter Support](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Matter-Support) wiki first.

In Apple Home, `ElectricalMeter` is not displayed like a typical accessory. You can find the values by clicking on "Energy". Easy MQTT supports Current, Power, and Voltage, but currently Apple only displays Power. The others are implemented in case Apple decideds to add support in the future.

<img width="99" height="62" alt="Screenshot 2026-11-18 at 11 28 21 AM" src="https://github.com/user-attachments/assets/179d7148-e998-4aeb-9eeb-b49f0e692cf2" /><br/><img width="120" height="112" alt="Screenshot 2026-11-18 at 11 28 39 AM" src="https://github.com/user-attachments/assets/6fc271cb-6c13-4d28-b9ce-171150e74b2e" />

| Field | Required | Description |
|-------|----------|-------------|
| `topicGetCurrent` | No | Electrical current in Amperes |
| `topicGetPower` | No | Electrical power in Milliwatts |
| `topicGetVoltage` | No | Electrical voltage in Millivolts |

Since Power and Voltage are expecting `millis`, you may need to [Value Transformers](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Advanced-Topic-Notation#value-transformer) to adjust the value you recieve via MQTT.