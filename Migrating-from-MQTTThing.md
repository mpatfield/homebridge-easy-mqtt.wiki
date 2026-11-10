This page is intended to provide some tips and examples for users migrating from MQTTThing. It is a work in progress, so please if you have an example of old/new config you'd be willing to share, please [post a message on Discord](https://discord.com/channels/432663330281226270/1412178951295467542) or [open a ticket](https://github.com/mpatfield/homebridge-easy-mqtt/issues/new/choose).

Table of Contents:
* [Notable Differences](#notable-differences)
* [Examples](#examples)
  * [Aquara Double-Rocker Switch](#aquara-double-rocker-switch)
  * [Koolnova Thermostat](#koolnova-thermostat)
  * [Shelly Lightbulb](#shelly-lightbulb)
  * [Shelly Switch](#shelly-switch)
  * [Z-Wave Lightbulb](#z-wave-lightbulb)
  * [Irrigation System](#irrigation-system)

## Notable Differences

#### Apply -> Value Transformers

In MQTTThing, making adjustments to incoming or outgoing messages is done via `apply`. In Easy MQTT, these same adjustments are made using [Value Transformers](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Advanced-Topic-Notation#value-transformer) defined as part of the topic.

## Examples

### Aquara Double Rocker Switch

<table>
  <tr>
    <th>MQTTThing</th>
    <th>Easy MQTT</th>
  </tr>
  <tr>
    <td>
<pre>
{
  "accessory":"mqttthing",
  "type":"custom",
  "name":"Living Room Lights",
  "manufacturer":"Aqara",
  "model":"E1",
  "serialNumber":"QBKG41LM",
  "firmwareRevision":"07.29.24",
  "url":"mqtt://IP:PORT",
  "username":"***redacted***",
  "password":"***redacted***",
  "services":[
    {
      "type":"lightbulb",
      "name":"Left",
      "topics":{
        "getOn":{
          "topic":"zigbee2mqtt/Living Room Switch",
          "apply":"return JSON.parse(message).state_left === 'ON';"
        },
        "setOn":{
          "topic":"zigbee2mqtt/Living Room Switch/set",
          "apply":"return `{ state_left: ${message?'ON':'OFF'} }`;"
        }
      }
    },
    {
      "type":"lightbulb",
      "name":"Right",
      "topics":{
        "getOn":{
          "topic":"zigbee2mqtt/Living Room Switch",
          "apply":"return JSON.parse(message).state_right === 'ON';"
        },
        "setOn":{
          "topic":"zigbee2mqtt/Living Room Switch/set",
          "apply":"return `{ state_right: ${message?'ON':'OFF'} }`;"
        }
      }
    }
  ]
}
</pre>
    </td>
    <td>
<pre>
{
    "name": "Easy MQTT",
    "accessories": [
        {
            "info": {
                "id": "<RANDOM-UUID>",
                "name": "Left",
                "type": "Lightbulb",
                "group": "Living Room Lights",
                "manufacturer": "Aqara",
                "model": "E1",
                "serialNumber": "QBKG41LM",
                "version": "07.29.24"
            },
            "mqtt": {
                "broker": "mqtt://<IP>:<PORT>",
                "username": "<USERNAME>",
                "password": "<PASSWORD>"
            },
            "topicGetOn": "zigbee2mqtt/Living Room Switch$.state_left",
            "topicSetOn": "zigbee2mqtt/Living Room Switch/set$.state_left",
            "valueOn": "ON",
            "valueOff": "OFF"
        },
        {
            "info": {
                "id": "<RANDOM-UUID>",
                "name": "Right",
                "type": "Lightbulb",
                "group": "Living Room Lights",
                "manufacturer": "Aqara",
                "model": "E1",
                "serialNumber": "QBKG41LM",
                "version": "07.29.24"
            },
            "mqtt": {
                "broker": "mqtt://<IP>:<PORT>",
                "username": "<USERNAME>",
                "password": "<PASSWORD>"
            },
            "topicGetOn": "zigbee2mqtt/Living Room Switch$.state_right",
            "topicSetOn": "zigbee2mqtt/Living Room Switch/set$.state_right",
            "valueOn": "ON",
            "valueOff": "OFF"
        }
    ],
    "platform": "HomebridgeEasyMQTT"
}
</pre>
    </td>
  </tr>
</table>

### Koolnova Thermostat

<table>
  <tr>
    <th>MQTTThing</th>
    <th>Easy MQTT</th>
  </tr>
  <tr>
    <td>
<pre>
{
    "type": "thermostat",
    "name": "Bedroom AC",
    "username": "[REDACTED]",
    "password": "[REDACTED]",
    "logMqtt": true,
    "topics": {
        "getCurrentHeatingCoolingState": "koolnova2mqtt/home/zone1/hvacMode",
        "getCurrentTemperature": "koolnova2mqtt/home/zone1/currentTemp",
        "getTargetHeatingCoolingState": "koolnova2mqtt/home/zone1/hvacMode",
        "setTargetHeatingCoolingState": "koolnova2mqtt/home/zone1/hvacMode/set",
        "getTargetTemperature": "koolnova2mqtt/home/zone1/targetTemp",
        "setTargetTemperature": "koolnova2mqtt/home/zone1/targetTemp/set"
    },
    "heatingCoolingStateValues": [
        "off",
        "heat",
        "cool",
        "auto"
    ],
    "minTemperature": 15,
    "maxTemperature": 25,
    "manufacturer": "Koolnova",
    "model": "Smart",
    "accessory": "mqttthing"
}
</pre>
    </td>
    <td>
<pre>
{
  "info":{
    "name":"Bedroom AC",
    "type":"Thermostat",
    "id":"<RANDOM UUID>",
    "manufacturer":"Koolnova",
    "model":"Smart"
  },
  "mqtt":{
    "broker":"mqtt://<HOST>:<PORT>",
    "username":"<USERNAME>",
    "password":"<PASSWORD>"
  },
  "temperatureUnits":"<C or F>",
  "topicGetCurrentTemperature":"koolnova2mqtt/home/zone1/currentTemp",
  "topicGetCurrentHeatingCoolingState":"koolnova2mqtt/home/zone1/hvacMode",
  "topicGetTargetHeatingCoolingState":"koolnova2mqtt/home/zone1/hvacMode",
  "topicSetTargetHeatingCoolingState":"koolnova2mqtt/home/zone1/hvacMode/set",
  "topicGetTargetTemperature":"koolnova2mqtt/home/zone1/targetTemp",
  "topicSetTargetTemperature":"koolnova2mqtt/home/zone1/targetTemp/set",
  "valueModeAuto":"auto",
  "valueModeCool":"cool",
  "valueModeHeat":"heat",
  "valueModeOff":"off"
}
</pre>
    </td>
  </tr>
</table>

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
            "apply": "return JSON.stringify({id: ...});"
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
        "name": "Garage Lights",
        "type": "Lightbulb",
        "id": "c1a14b2b-6153-44e5-bc6d-a68e87c28052"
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

### Shelly Switch

<table>
  <tr>
    <th>MQTTThing</th>
    <th>Easy MQTT</th>
  </tr>
  <tr>
    <td>
<pre>
{
  "accessory":"mqttthing",
  "type":"switch",
  "name":"3DSystem",
  "url":"http://xxx.xxx.xxx.xxx:1883",
  "username":"***redacted***",
  "password":"***redacted***",
  "mqttOptions":{
    "keepalive":0,
    "clean":false,
    "qos":1
  },
  "mqttPubOptions":{
    "qos":1,
    "retain":true,
    "clean":false
  },
  "topics":{
    "getOnline":"shellies/3dDrucker/online",
    "getOn":{
      "topic":"shellies/3dDrucker/events/rpc",
      "apply":"return JSON.parse(message).params[\"switch:0\"].output;"
    },
    "setOn":{
      "topic":"shellies/3dDrucker/rpc",
      "apply":"return JSON.stringify({method: 'Switch.Set'...});"
    },
    "getWatts":{
      "topic":"shellies/3dDrucker/status/switch:0",
      "apply":"return JSON.parse(message).apower;"
    },
    "getTotalConsumption":{
      "topic":"shellies/3dDrucker/status/switch:0",
      "apply":"return (JSON.parse(message).aenergy.total / 1000);"
    }
  },
  "history":"true",
  "onlineValue":"true",
  "manufacturer":"Shelly",
  "model":"Shelly PLUS 1PM",
  "serialNumber":"4855199BBBC8"
}
</pre>
    </td>
    <td>
<pre>
{
  "name":"Easy MQTT",
  "accessories":[
    {
      "info":{
        "id":"15d35127-72aa-4f7d-a22a-997429c0c18d",
        "name":"3DSystem",
        "type":"Switch"
      },
      "mqtt":{
        "broker":"mqtt://192.168.xxx.xxx:1883",
        "username":"***redacted***",
        "password":"***redacted***",
        "options":"{ \"keepalive\": 0, \"clean\": false, \"qos\": 1 }"
      },
      "topicGetOn":"shellies/3dDrucker/events/rpc$.output",
      "topicSetOn":"shellies/3dDrucker/command/switch:0",
      "topicGetStatusActive":"shellies/3dDrucker/online",
      "topicGetCurrentConsumption":"shellies/3dDrucker/status/switch:0$.apower",
      "topicGetElectricCurrent":"shellies/3dDrucker/status/switch:0$.aenergy.total",
      "valueOn":"true",
      "valueOff":"false",
      "valueStatusActive":"true",
      "disableLogging":false
    }
  ],
  "platform":"HomebridgeEasyMQTT"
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
            "topic": "zwave/dimmer/38/0/currentValue$.value"
        },
        "setOn": {
            "topic": "zwave/dimmer/38/0/targetValue/set",
            "apply": "return Math.round( JSON.parse(message));"
        },
        "getBrightness": {
            "topic": "zwave/dimmer/38/0/currentValue$.value"
        },
        "setBrightness": {
            "topic": "zwave/dimmer/38/0/targetValue/set",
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
    "topicGetOn": "zwave/dimmer/38/0/currentValue$.value|(value > 0)",
    "topicSetOn": "zwave/dimmer/38/0/targetValue/set",
    "valueOn": "true",
    "valueOff": "false",
    "topicGetBrightness": "zwave/dimmer/38/0/currentValue$.value",
    "topicSetBrightness": "zwave/dimmer/38/0/targetValue/set",
    "disableLogging": false
}
</pre>
    </td>
  </tr>
</table>


### Irrigation System

<table>
  <tr>
    <th>MQTTThing</th>
    <th>Easy MQTT</th>
  </tr>
  <tr>
    <td>
<pre>
{
    "accessory": "mqttthing",
    "type": "irrigationSystem",
    "name": "Sprinklers",
    "url": "mqtt://mqtt.home:1883",
    "username": "mqttuser",
    "password": "***redacted***",
    "topics": {
        "getOnline": "irrigation/online"
    },
    "onlineValue": "on",
    "offlineValue": "off",
    "zones": [
        {
            "name": "Front Yard",
            "topics": {
                "getActive": "irrigation/1/state",
                "setActive": "irrigation/1/setstate",
                "getInUse": "irrigation/1/inuse",
                "getRemainingDuration": "irrigation/1/duration"
            }
        },
        {
            "name": "Left Side",
            "topics": {
                "getActive": "irrigation/2/state",
                "setActive": "irrigation/2/setstate",
                "getInUse": "irrigation/2/inuse",
                "getRemainingDuration": "irrigation/2/duration"
            }
        },
        {
            "name": "Right Side",
            "topics": {
                "getActive": "irrigation/3/state",
                "setActive": "irrigation/3/setstate",
                "getInUse": "irrigation/3/inuse",
                "getRemainingDuration": "irrigation/3/duration"
            }
        },
        {
            "name": "Front Beds",
            "topics": {
                "getActive": "irrigation/4/state",
                "setActive": "irrigation/4/setstate",
                "getInUse": "irrigation/4/inuse",
                "getRemainingDuration": "irrigation/4/duration"
            }
        }
    ]
}
</pre>
    </td>
    <td>
<pre>
{
    "info": {
        "id": "d9480fe4-232a-470c-abf1-5fc9986eafc1",
        "name": "Sprinklers",
        "type": "IrrigationSystem",
        "protocol": "HomeKit"
    },
    "mqtt": {
        "broker": "mqtt://mqtt.home:1883",
        "username": "mqttuser",
        "password": "***redacted***"
    },
    "valves": [
        {
            "id": "bfcd1579-cb5a-4f33-9e29-9a55165a5401",
            "name": "Front Yard",
            "topicGetValveActive": "irrigation/1/state",
            "topicSetValveActive": "irrigation/1/setstate",
            "topicGetValveInUse": "irrigation/1/inuse",
            "topicGetValveRemainingDuration": "irrigation/1/duration"
        },
        {
            "id": "fa332d10-c976-4212-9f27-9dccf20558d0",
            "name": "Left Side",
            "topicGetValveActive": "irrigation/2/state",
            "topicSetValveActive": "irrigation/2/setstate",
            "topicGetValveInUse": "irrigation/2/inuse",
            "topicGetValveRemainingDuration": "irrigation/2/duration"
        },
        {
            "id": "dd20c76d-2c1f-425c-b2f1-eaf1999da3cf",
            "name": "Right Side",
            "topicGetValveActive": "irrigation/3/state",
            "topicSetValveActive": "irrigation/3/setstate",
            "topicGetValveInUse": "irrigation/3/inuse",
            "topicGetValveRemainingDuration": "irrigation/3/duration"
        },
        {
            "id": "94b91aa8-2c0b-4224-a4d3-bdabffa99668",
            "name": "Front Beds",
            "topicGetValveActive": "irrigation/4/state",
            "topicSetValveActive": "irrigation/4/setstate",
            "topicGetValveInUse": "irrigation/4/inuse",
            "topicGetValveRemainingDuration": "irrigation/4/duration"
        }
    ],
    "minimumDuration": 1,
    "maximumDuration": 120,
    "topicGetAvailable": "irrigation/online",
    "valueAvailable": "on",
    "valueActive": "true",
    "valueInUse": "true",
    "valueInactive": "false"
}
</pre>
    </td>
  </tr>
</table>