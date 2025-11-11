This page is intended to provide some tips and examples for users migrating from MQTTThing:

Table of Contents:
* Notable Differences(#notable-differences)
* [Examples](#examples)
* > [Z-Wave Lightbulb](#z-wave-lightbulb)

## Notable Differences

## Examples

### Z-Wave Lightbulb

<table>
  <tr>
    <th>MQTTThing</th>
    <th>Easy MQTT</th>
  </tr>
  <tr>
    <td>
<pre>
{
    "type": "lightbulb",
    "name": "Kitchen Dimmer",
    "url": "mqtt://mqtt.home:1883",
    "username": "mqttuser",
    "password": "***redacted***",
    "topics": {
        "getOn": {
            "topic": "zwave/main/kitchen_sink_dimmer/38/0/currentValue$.value"
        },
        "setOn": {
            "topic": "zwave/main/kitchen_sink_dimmer/38/0/targetValue/set",
            "apply": "return Math.round( JSON.parse(message));"
        },
        "getBrightness": {
            "topic": "zwave/main/kitchen_sink_dimmer/38/0/currentValue$.value"
        },
        "setBrightness": {
            "topic": "zwave/main/kitchen_sink_dimmer/38/0/targetValue/set",
            "apply": "return Math.round( JSON.parse(message));"
        }
    },
    "integerValue": true,
    "onValue": 100,
    "offValue": 0,
    "accessory": "mqttthing",
    "logMqtt": false
}
</pre>
    </td>
    <td>
<pre>
{
    "info": {
        "id": "d4f8a6b2-2e3c-4d5f-9a0b-1c2d3e4f5a6b",
        "name": "Kitchen Dimmer",
        "type": "Lightbulb"
    },
    "mqtt": {
        "broker": "mqtt://mqtt.home:1883",
        "username": "mqttuser",
        "password": "***redacted***"
    },
    "history": {
        "enabled": false
    },
    "topicGetOn": "zwave/main/kitchen_sink_dimmer/38/0/currentValue$.value|(value > 0)",
    "topicSetOn": "zwave/main/kitchen_sink_dimmer/38/0/targetValue/set",
    "valueOn": "true",
    "valueOff": "false",
    "topicGetBrightness": "zwave/main/kitchen_sink_dimmer/38/0/currentValue$.value",
    "topicSetBrightness": "zwave/main/kitchen_sink_dimmer/38/0/targetValue/set",
    "disableLogging": false
}
</pre>
    </td>
  </tr>
</table>