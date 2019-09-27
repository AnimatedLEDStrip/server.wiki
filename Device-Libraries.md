# Device Libraries
- [Raspberry Pi (AnimatedLEDStripPi)](https://github.com/AnimatedLEDStrip/AnimatedLEDStripPi)

## Creating a Device Library
New device libraries are fairly simple to create. They must include at least three classes,
one that extends `AnimatedLEDStrip`, one that extends `AnimatedLEDStripNonConcurrent`, and one
that implements `LEDStripInterface`. The `ledStrip` property of `AnimatedLEDStrip` and `AnimatedLEDStripNonConcurrent`
must be overridden with an instance of the class implementing `LEDStripInterface`.

The class extending `AnimatedLEDStrip` must have the following arguments in its primary constructor:
- `numLEDs: Int` - The number of LEDs in the strip
- `pin: Int` - The pin to connect to
- `imageDebugging: Boolean = false` - Enable or disable image debugging
- `fileName: String? = null` - The file name used for image debugging
- `rendersBeforeSave: Int = 1000` - The number of renders during image debugging between saves

See [AnimatedLEDStripPi](https://github.com/AnimatedLEDStrip/AnimatedLEDStripPi) for an example of a device library.