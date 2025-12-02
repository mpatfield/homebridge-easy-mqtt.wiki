Certain accessories can be configured to automatically turn off.

<img width="413" height="100" alt="image" src="https://github.com/user-attachments/assets/a3ffd48a-a3dd-4275-b5cc-9c728b05ce49" />

Note that the timer will be reset every time the accessory receives an "on" MQTT message.

Here is the list of currently supported accessories:
- [Lightbulb](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Lightbulb)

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