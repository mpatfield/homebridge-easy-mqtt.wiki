| Field | Required | Description |
|-------|----------|-------------|
| `autoReset` | No | [Automatically](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Auto%E2%80%90Reset) turn off the outlet after a specified time |
| `topicGetOn` | Yes | The current state of the outlet, i.e. on/off |
| `topicSetOn` | Yes | For setting the state of the outlet |
| `topicGetOutletInUse` | No | Whether or not the outlet is in use |
| `valueOn` | Yes | Turned on, e.g. "true", or "1", or "On" |
| `valueOff` | Yes | Turned off, e.g. "false", or "0", or "Off" |
| `valueOutletInUse` | No | Currently being used, e.g. "true", or "1", or "On" |
| `topicGetCurrentConsumption` | No | Get the current power rate in watts ([Eve only](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Eve-App-Support)) |
| `topicGetElectricCurrent` | No | Get the electrical current in amps ([Eve only](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Eve-App-Support)) |
| `topicGetTotalConsumption` | No | Get the total energy use in kWh ([Eve only](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Eve-App-Support)) |
| `topicGetVoltage` | No | Get the current voltage ([Eve only](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Eve-App-Support)) |