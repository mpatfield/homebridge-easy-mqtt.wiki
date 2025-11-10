| Field       | Required?  | Description |
| ----------- | ---------- | ----------- |
| id          | yes        | A unique ID to identify this accessory. Changing this value will result in a new accessory. |
| name        | yes        | The display name for the accessory in HomeKit |
| type        | yes        | The type of accessory. See list of currently supported types here. |



- `group` - Items sharing the same group name will be grouped together in the Home app UI
    - ⚠️ Changing the group name will require you to reconfigure any HomeKit scenes/automations for those accessories
- `manufacturer` - The accessory manufacturer which will display in HomeKit device details
- `model` - The accessory model which will display in HomeKit device details
- `serialNumber` - The accessory serial number which will display in HomeKit device details
- `version` - The accessory software version which will display in HomeKit device details