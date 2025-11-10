| Field | Required? | Description |
| ----------- | ---------- | ----------- |
| id | yes | A unique ID to identify this accessory. Changing this value will result in a new accessory. |
| name | yes | The display name for the accessory in HomeKit |
| type | yes | The type of accessory. See the list of currently supported types on the [Home](https://github.com/mpatfield/homebridge-easy-mqtt/wiki) page. |
| group | no | Items sharing the same group name will be grouped in the Home app UI <br> ⚠️ Changing the group name will require you to reconfigure scenes/automations for those accessories |
| manufacturer | no | The accessory manufacturer that will display in HomeKit device details |
| model | no | The accessory model that will display in HomeKit device details |
| serialNumber | no | The accessory serial number that will display in HomeKit device details |
| version | no | The accessory software version which will display in HomeKit device details |