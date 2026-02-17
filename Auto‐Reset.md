Certain accessories can be configured to automatically reset after a specific amount of time. This will return the accessory to its "default" state. For example, lights that are turned "on" will be turned "off" automatically, locks that are "unlocked" will be "locked" automatically, and garage doors that are "opened" will be "closed" automatically.

Note that the timer will be reset every time the accessory receives an "on/unlock/open" MQTT message.

<img width="413" height="100" alt="image" src="https://github.com/user-attachments/assets/a3ffd48a-a3dd-4275-b5cc-9c728b05ce49" /><br/>

Here is the list of currently supported accessories:
- [AirPurifier](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/AirPurifier)
- [CarbonDioxideSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/CarbonDioxideSensor)
- [CarbonMonoxideSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/CarbonMonoxideSensor)
- [ContactSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/ContactSensor)
- [Fan (v2)](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Fanv2)
- [GarageDoorOpener](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/GarageDoorOpener)
- [HeaterCooler](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/HeaterCooler)
- [LeakSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/LeakSensor)
- [Lightbulb](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Lightbulb)
- [LockMechanism](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/LockMechanism)
- [MotionSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/MotionSensor)
- [OccupancySensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/OccupancySensor)
- [Outlet](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Outlet)
- [SmokeSensor](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/SmokeSensor)
- [Switch](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Switch)

To configure via JSON, add the following to your accessory config:

```json
{
  "autoReset": {
    "time": 2,
    "units": "SECONDS"
  }
}
```

Valid values for `units` are `MILLISECONDS`, `SECONDS`, `MINUTES`, or `HOURS`.