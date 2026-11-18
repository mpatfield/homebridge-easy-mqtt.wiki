WIP

Matter Only

export type ElectricalMeterConfig = BaseAccessoryConfig & {
  topicGetCurrent?: string, // ampers
  topicGetPower?: string, // milliwatts
  topicGetVoltage?: string, // millivolts
}


Link to advanced topic notation for transforming values