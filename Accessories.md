## Accessory Info

All accessory types have the following fields available.

| Field | Required? | Description |
| ----------- | ---------- | ----------- |
| id | yes | A unique ID to identify this accessory. Changing this value will result in a new accessory. |
| name | yes | The display name for the accessory in HomeKit |
| type | yes | The type of accessory. See the list of currently supported types below. |
| group | no | Items sharing the same group name will be grouped in the Home app UI <br> ⚠️ Changing the group name will require you to reconfigure scenes/automations for those accessories |
| manufacturer | no | The accessory manufacturer that will display in HomeKit device details |
| model | no | The accessory model that will display in HomeKit device details |
| serialNumber | no | The accessory serial number that will display in HomeKit device details |
| version | no | The accessory software version which will display in HomeKit device details |

## Topics & Values

You will need to make sure to populate the appropriate topics based on the accessory type linked [below](#available-accessory-types). See [Advanced Topic Notation](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Advanced-Topic-Notation) for details on JSONPath and Value Transformer.

You will also need to populate the appropriate values based on the type. Note that while they are defined as strings, they will be auto-converted to the appropriate primitives (e.g. boolean or number) where appropriate. These values are used for both determining the current state and, if applicable, publishing the new state to MQTT.

Here is the list of the optional *Topics & Values* available to all accessories:

| Field | Description |
| ----- | ----------- |
| topicGetAvailable | Whether or not the accessory is available/reachable |
| topicGetStatusActive | Whether or not the accessory is active/inactive |
| topicGetBatteryLow | Whether or not the accessory has a low battery |
| topicGetBatteryLevel | Battery percentage as a number |
| valueAvailable | Accessory is available/reachable, e.g. "true", "1", or "Alive" |
| valueStatusActive | Accessory is active, e.g. "true", "1", or "Active" |
| valueBatteryLow | Accessory has a low battery level |

## Persistance

By default, all accessory values are saved and reloaded when the plugin restarts. However, you may override this behavior by selecting `Reset on Restart` option and accessories will be reset to defaults whenever the plugin or Homebridge restarts.

- `"resetOnRestart": true`

## Available Accessory Types

Available *Topics & Values* can be found for each accessory by visiting the page links.

### Climate
* [AirPurifier](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/AirPurifier)
* [Fanv2](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Fanv2)
* [HeaterCooler](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/HeaterCooler)
* [Thermostat](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Thermostat)

### On/Off
* [Lightbulb](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Lightbulb)
* [Outlet](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Outlet)
* [Switch](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Switch)

### Open/Close
* [GarageDoorOpener](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/GarageDoorOpener)
* [Window](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Window)
* [WindowCovering](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/WindowCovering)

### Security
* [Doorbell](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Doorbell)
* [LockMechanism](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/LockMechanism)
* [SecuritySystem](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/SecuritySystem)

### Sensors
* [AirQualitySensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/AirQualitySensor)
* [CarbonDioxideSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/CarbonDioxideSensor)
* [CarbonMonoxideSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/CarbonMonoxideSensor)
* [ContactSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/ContactSensor)
* [HumiditySensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/HumiditySensor)
* [LeakSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/LeakSensor)
* [LightSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/LightSensor)
* [MotionSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/MotionSensor)
* [OccupancySensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/OccupancySensor)
* [SmokeSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/SmokeSensor)
* [TemperatureSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/TemperatureSensor)

### Misc
* [ElectricalMeter](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Electrical-Accessories) (Matter Only)
* [ElectricalSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Electrical-Accessories) (Matter Only)
* [StatelessProgrammableSwitch](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/StatelessProgrammableSwitch)
* [IrrigationSystem](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/IrrigationSystem)
* [Valve](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Valve)
