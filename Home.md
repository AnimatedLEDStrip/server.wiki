The AnimatedLEDStripServer is designed to run animations on a LED strip in parallel.
Animations can be started by clients (using the [AnimatedLEDStripClient](https://github.com/AnimatedLEDStrip/AnimatedLEDStripClient) library).

## Server
- [Raspberry Pi](https://github.com/AnimatedLEDStrip/AnimatedLEDStripPiServerExample)

The AnimatedLEDStripServer library is combined with a device library to run a server on that device.
Both are added to the pom.xml as dependencies and a short main method is added.

Example main method:
```
fun main(args: Array<String>) {
    val cmdLine = DefaultParser().parse(options, args)

    if (cmdLine.hasOption("C"))
        CommandLine().loop()
    else
        AnimatedLEDStripServer(args, AnimatedLEDStripPi::class).start().waitUntilStop()
}
```
Replace `AnimatedLEDStripPi::class` with the class from the device library being used.

See the [AnimatedLEDStripPiServerExample](https://github.com/AnimatedLEDStrip/AnimatedLEDStripPi)
for an example of how to create a server executable.

## Device Libraries
- [Raspberry Pi (AnimatedLEDStripPi)](https://github.com/AnimatedLEDStrip/AnimatedLEDStripPi)

### Creating a Device Library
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
