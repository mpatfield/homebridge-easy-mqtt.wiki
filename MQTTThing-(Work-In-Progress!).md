This page is intended to provide some tips and examples for users migrating from MQTTThing:

Table of Contents:
* [Notable Differences](#notable-differences)
* [Examples](#examples)
* > [Shelly Lightbulb](#shelly-lightbulb)
* > [Z-Wave Lightbulb](#z-wave-lightbulb)

## Notable Differences

#### Apply -> Value Transformers

In MQTTThing, making adjustments to incoming or outgoing messages is done via `apply`. In Easy MQTT, these same adjustments are made using [Value Transformers](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Advanced-Topic-Notation#value-transformer) defined as part of the topic.

## Examples

### Shelly Lightbulb
<table>
  <tr>
    <th>MQTTThing</th>
    <th>Easy MQTT</th>
  </tr>
  <tr>
  <td>
<pre>
{
    "type": "lightbulb-OnOff",
    "name": "Garage Lights",
    "url": "mqtt://10.10.10.1:1883",
    "logMqtt": true,
    "topics": {
        "getOn": {
            "topic": "Shelly-Garage-Lights/status/switch:0",
            "apply": "return JSON.parse(message).output;"
        },
        "setOn": {
            "topic": "Shelly-Garage-Lights/rpc",
            "apply": "return JSON.stringify({id: 123, src: 'user_1', method: 'Switch.Set', params: {id: 0, on: message}});"
        }
    },
    "accessory": "mqttthing"
}
</pre>
    </td>
    <td>
<pre>
{
    "info": {
        "name": "Garage Lamp2",
        "type": "Lightbulb",
        "id": "<RANDOM UUID>"
    },
    "mqtt": {
        "broker": "mqtt://10.10.10.1"
    },
    "topicGetOn": "Shelly-Garage-Lights/status/switch:0$.output",
    "topicSetOn": "Shelly-Garage-Lights/command/switch:0",
    "valueOn": "on",
    "valueOff": "off"
}
</pre>
    </td>
  </tr>
</table>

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