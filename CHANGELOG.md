# Changelog

All major changes and updates will be documented here. This changelog starts at version 2.1.

### 2026-12-12
Addition: added fault detection
- A fault will be raised when the target speed is greater than, and robot is moving slower than `stallThreshold` for more than `allowedStallTime`. Both thresholds are defined in `IWConfig`
- The fault flag can be reset by running `resetFaults()`, and checked externally using `checkFault()`. `updateFaults()` is kept as a method to allow other possible faults to be added
- A timeout has also been added for motion actions
- Each implementation of `Movement` is now expected to provide a estimated runtime as `getEstimatedRuntime()`. This method can return null if a timeout is not needed
- Motionactions are now terminated if a fault is raised (currently only because of a stall), or if the runtime exceeds `timeoutFactor` of the runtime

Addition: added new prebuilt action `ActionSwitchOnInit`
- This new action behaves similarly to the traditional `ActionSwitch`, except that the action is now decided on init, instead of being switched throughout runtime
- This is basically an if statement, and allows for the robot to run different paths during auto depending on an external input