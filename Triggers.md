Triggers add an action to the queue when a boolean is met. This could be a joystick controller interaction or literally anything by extending the `Trigger` abstract class.

The `triggered()` method returns whether the action should be triggered. When the action is triggered, `triggerSet` can be set to false, preventing re-triggering. The Robot Manager will keep calling `resetTrigger()` until it sets triggerSet to true again.

Here are the default triggers:
|Name                        |Description                                                     |
|----------------------------|----------------------------------------------------------------|
|JoystickButtonPressTrigger  |Triggered when a button is pressed                              |
|JoystickButtonReleaseTrigger|Triggered when a button is released                             |
|JoystickAxisTrigger         |Triggered when an axis is above a threshhold (default 0.5)      |
|JoystickDPadPressTrigger    |Triggered when a DPad is pressed                                 |
|JoystickDPadReleaseTrigger  |Triggered when a DPad is released                                |