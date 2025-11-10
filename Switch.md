| Field | Required | Description |
|-------|----------|-------------|
| `topicGetOn` | Yes | The current state of the switch, i.e. on/off |
| `topicSetOn` | Yes | For setting the state of the switch |
| `topicGetCurrentConsumption` | No | Get the current power rate in watts ([Eve only](#eve-app-support)) |
| `topicGetElectricCurrent` | No | Get the electrical current in amps ([Eve only](#eve-app-support)) |
| `topicGetTotalConsumption` | No | Get the total energy use in kWh ([Eve only](#eve-app-support)) |
| `topicGetVoltage` | No | Get the current voltage ([Eve only](#eve-app-support)) |
| `valueOn` | Yes | Turned on, e.g. "true", or "1", or "On" |
| `valueOff` | Yes | Turned off, e.g. "false", or "0", or "Off" |