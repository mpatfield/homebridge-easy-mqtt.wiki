| Field | Required | Description |
|-------|----------|-------------|
| `autoReset` | No | [Automatically](https://github.com/mpatfield/homebridge-easy-mqtt/wiki/Auto%E2%80%90Reset) close the door after a delay |
| `topicGetCurrentDoorState` | Yes | Current state of the garage door (open/opening/closed/closing/stopped) |
| `topicGetTargetDoorState` | Yes | Target state of the garage door (open/closed) |
| `topicSetTargetDoorState` | Yes | Set the target door state (open/closed) |
| `topicGetObstructionDetected` | Yes | Whether or not the garage door is obstructed |
| `topicGetCurrentLockState` | No | Current state of the garage lock (locked/unlocked) |
| `topicGetTargetLockState` | No | Target state of the garage lock |
| `topicSetTargetLockState` | No | Set the target state of the garage lock |
| `valueDoorObstructed` | Yes | Door is obstructed |
| `valueDoorStateClosed` | No | Door is closed |
| `valueDoorStateClosing` | No | Door is closing |
| `valueDoorStateOpen` | No | Door is open |
| `valueDoorStateOpening` | No | Door is opening |
| `valueDoorStateStopped` | No | Door is stopped |
| `valueLockStateJammed` | No | Door lock is jammed |
| `valueLockStateSecured` | No | Door is locked |
| `valueLockStateUnsecured` | No | Door is unlocked |