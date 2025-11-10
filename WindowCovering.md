| Field | Required | Description |
|-------|----------|-------------|
| `maximumPosition` | No | Set a maximum to use values (i.e. 1, 2, 3) rather than a percentage for position |
| `topicGetPositionState` | Yes | Get position state (Decreasing, Increasing, Stopped) |
| `topicGetCurrentPosition` | Yes | Get current position percent |
| `topicGetTargetPosition` | Yes | Get target position percent |
| `topicSetTargetPosition` | Yes | Set target position percent |
| `topicGetCurrentHorizontalTiltAngle` | No | Get current horizontal angle (-90° to 90°) |
| `topicGetTargetHorizontalTiltAngle` | No | Get target horizontal angle (-90° to 90°) |
| `topicSetTargetHorizontalTiltAngle` | No | Set target horizontal angle (-90° to 90°) |
| `topicGetCurrentVerticalTiltAngle` | No | Get current vertical angle (-90° to 90°) |
| `topicGetTargetVerticalTiltAngle` | No | Get target vertical angle (-90° to 90°) |
| `topicSetTargetVerticalTiltAngle` | No | Set target vertical angle (-90° to 90°) |
| `topicSetHoldPosition` | No | Set hold (true/false) |
| `topicGetObstructionDetected` | No | Get obstruction detected |
| `valuePositionDecreasing` | No | Closing |
| `valuePositionIncreasing` | No | Opening |
| `valuePositionStopped` | No | Stopped |
| `valuePositionHold` | No | Hold |
| `valuePositionResume` | No | Resume |
| `valuePositionObstructed` | No | Obstruction detected |