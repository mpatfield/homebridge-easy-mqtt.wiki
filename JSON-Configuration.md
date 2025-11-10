Using the Homebridge Config UI is the easiest way to set up this plugin. However, if you wish to do things manually then you will need to add the following to your Homebridge `config.json`:

```json
{
  "name": "Easy MQTT",
  "accessories": [
    {
      "info": {
        "id": "string",
        "name": "string",
        "type": "string",
        "group": "string",
        "manufacturer": "string",
        "model": "string",
        "serialNumber": "string",
        "version": "string"
      },
      "mqtt": {
        "broker": "string",
        "username": "string",
        "password": "string",
        "options": "string",
        "onConnect": [
          {
            "topic": "string",
            "message": "string",
          }
          …
        ]
      },
      "history": {
        "enabled": true,
        "disableRepeatLastData": false,
        "size": 4032,
      },
      "customCharacteristics": [
        {
          "uuid": "string",
          "name": "string",
          "getTopic": "string",
          "units": "string",
        }
        …
      ],
      "resetOnRestart": false,
      "disableLogging": false,
      … // Topics & Values (see below)
  ],
  "verbose": false,
  "platform": "HomebridgeEasyMQTT"
}
```

For Topics & Values, you can visit the individual accessory page to see a table of possible fields. You can find a full list of available accessory types on the [Accessories](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Accessories) page.