[Eve app](https://apps.apple.com/us/app/eve-for-matter-homekit/id917695792) users can also add custom characteristics to display any arbitrary numeric information.

<img width="281" height="262" alt="image" src="https://github.com/user-attachments/assets/3b35682e-0fa9-4dff-a297-1a2960049933" />

Due to the complexity, this was intentionally left out of the plugin config UI, so this can only be configured manually.

```json
{
  "info": …
  "mqtt": …
  "customCharacteristics": [
    {
      "uuid": "string",
      "name": "string",
      "getTopic": "string",
      "format": "string",
      "units": "string",
    }
    … // Topic & Values
  ],
}
```
| Field | Description |
| ----- | ----------- |
| uuid | A unique string (recommend using a [UUID generator](https://www.uuidgenerator.net/)) |
| name | The display name for the characteristic |
| getTopic | The topic which provides the numeric value |
| format | One of "bool", "int", "float", "string", "uint8", "uint16", "uint32" (default), "uint64", "data", "tlv8" |
| units | The units that will be displayed at the end of the numeric value |

Since `customCharacteristics` is an array, you may define as many custom characteristics as you wish.