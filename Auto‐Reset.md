Certain accessories can be configured to automatically turn off.

Note that the timer will be reset every time the accessory receives an "on" MQTT message.

Here is the list of currently supported accessories:
- TODO

```json
{
  "autoReset": {
    "time": 2,
    "units": "SECONDS"
  }
}
```

Valid values for `units` are `MILLISECONDS`, `SECONDS`, `MINUTES`, or `HOURS`.