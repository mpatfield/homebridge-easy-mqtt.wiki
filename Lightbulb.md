| Field | Required | Description |
|--------|-----------|-------------|
| `autoReset` | No | [Automatically](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Auto%E2%80%90Reset) turn off after a delay |
| `maximumBrightness` | No | Set a maximum to use values (i.e. 1, 2, 3) rather than a percentage for brightness |
| `topicGetOn` | Yes | The current state of the outlet, i.e. on/off |
| `topicSetOn` | Yes | For setting the state of the outlet |
| `valueOn` | Yes | Turned on, e.g. "true", or "1", or "On" |
| `valueOff` | Yes | Turned off, e.g. "false", or "0", or "Off" |
| `topicGetBrightness` | No | The current brightness as a percent |
| `topicSetBrightness` | No | For setting the brightness |
| `topicGetColorTemperature` | No | The current color temperature of the lightbulb |
| `topicSetColorTemperature` | No | For setting the color temperature of the lightbulb |
| `topicGetHue` | No | The lightbulb's current hue |
| `topicSetHue` | No | For setting the lightbulb's current hue |
| `topicGetSaturation` | No | The current saturation setting of the lightbulb |
| `topicSetSaturation` | No | For setting the saturation setting of the lightbulb |
| `topicGetCurrentConsumption` | No | Get the current power rate in watts ([Eve only](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Eve-App-Support)) |
| `topicGetElectricCurrent` | No | Get the electrical current in amps ([Eve only](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Eve-App-Support)) |
| `topicGetTotalConsumption` | No | Get the total energy use in kWh ([Eve only](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Eve-App-Support)) |
| `topicGetVoltage` | No | Get the current voltage ([Eve only](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Eve-App-Support)) |

WIP
colorType?: ColorType,   HSB, RGB, RGBW, RGBWW
coldWhite?: string,
warmWhite?: string,
switchWhites?: boolean,
noWhiteMix?: boolean,
rgbHexPrefix?: string,
rgbThresholds?: string,
topicGetRGB?: string,
topicSetRGB?: string,
topicGetWhite?: string,
topicSetWhite?: string,