# Device Libraries
- [Raspberry Pi (AnimatedLEDStripPi)](https://github.com/AnimatedLEDStrip/AnimatedLEDStripPi)

## Creating a Device Library
New device libraries are fairly simple to create.
They must include at least two classes, one that extends `AnimatedLEDStrip` and one that implements `NativeLEDStrip`.
The `ledStrip` property of `AnimatedLEDStrip` must be overridden with an instance of the class implementing `NativeLEDStrip`.

The class extending `AnimatedLEDStrip` must have one argument in its primary constructor:
A `StripInfo` instance (see below) that is passed to the parent class.

See [AnimatedLEDStripPi](https://github.com/AnimatedLEDStrip/AnimatedLEDStripPi) for an example of a device library.

### StripInfo
The `StripInfo` class defines parameters for creating the LED strip such as:
- The number of LEDs
- The pin number
- Whether to enable image debugging
- The name of the output file for image debugging
- Number of renders between image debugging writes
- A multiplier for the number of threads used (default 100)
  - `animationThreadPool` contains `threadCount` threads
  - `parallelAnimationThreadPool` contains `3 * threadCount` threads