You can find a full list of the currently supported accessories [below](#available-accessory-types). All accessory types have the following fields available:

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

## Available Accessory Types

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
* [StatelessProgrammableSwitch](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/StatelessProgrammableSwitch)
* [Valve](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Valve)
