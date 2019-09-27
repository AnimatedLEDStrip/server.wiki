The AnimatedLEDStripServer is designed to run animations on a LED strip in parallel.
Animations can be started by clients (using the [AnimatedLEDStripClient](https://github.com/AnimatedLEDStrip/AnimatedLEDStripClient) library).

## Creating a Server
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
