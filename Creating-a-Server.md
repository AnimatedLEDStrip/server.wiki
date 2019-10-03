# Creating a Server
The AnimatedLEDStripServer library is combined with a [device library](Device-Libraries) to run a server on that device.
Both are added to the pom.xml as dependencies and a short main method is added.

Example main method:
```
fun main(args: Array<String>) {
    startServer(args, AnimatedLEDStripPi::class)
}
```
Replace `AnimatedLEDStripPi::class` with the class from the device library being used.

See the [AnimatedLEDStripPiServerExample](https://github.com/AnimatedLEDStrip/AnimatedLEDStripPiServerExample)
for an example of how to create a server executable.

## Examples
- [Raspberry Pi](https://github.com/AnimatedLEDStrip/AnimatedLEDStripPiServerExample)