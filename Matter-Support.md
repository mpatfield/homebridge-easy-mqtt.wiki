Before getting started with Matter on Homebridge Easy MQTT, please be sure you have read the general [Homebridge Matter Support](https://github.com/homebridge/homebridge#matter-support) requirements and limitations.

### Important Notes
- Matter is still a beta feature in Homebridge, so you may encounter issues
- Matter requires Homebridge v2.0 and Homebridge Easy MQTT v2.0.0 or later
- You must `Enable` Matter on the bridge that is running Homebridge Easy MQTT
- ⚠️ If you change a Homebridge Easy MQTT accessory Protocol from `HomeKit` to `Matter` (or vice versa), you will have to set up any Scenes or Automations again for that accessory
- ⚠️ Initialization of Matter accessories is inherently SLOW! Please be patient after restarting Homebridge as it can take quite a while (several minutes or more) before a stable connection is established.
  - Look for a Homebridge log message like `[11/18/2026, 11:38:43 AM] [Matter/InteractionServer] Subscribe successful…`

### Supported Accessories

Here is the list of accessory types that currently support Matter:
- `ElectricalMeter`
- `Lightbulb`
- `Outlet`
- `Switch`

I can add other accessory types as needed, but it's labor-intensive. Please consider whether the currently supported accessory types can support your use case. If not, leave a comment on [this ticket](https://github.com/mpatfield/homebridge-easy-mqtt/issues/237).

### Unsupported Features

The following features are currently not supported, but could theoretically be added if there is a strong use case:
- Groups
- Lightbulb Colors
- Battery Level
- Power/Energy Usage

These features likely require additions to Homebridge — I can look into them if requested:
- Outlet InUse
- Availability

Additionally, History is not possible given that the [Eve app](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Eve-App-Support) uses the HomeKit protocol