# Configuration
The AnimatedLEDStripServer can be configured via the command line and/or with a file called `led.config`.

## Command Line Options

- `-d` - Enable debug level logging
- `-t` - Enable trace level logging
- `-v` - Enable verbose logging statements
- `-q` - Disable log outputs
- `-E` - Emulate the LED strip
- `-f FILE` - Specify the properties file
- `-i` - Enable image debugging
- `-o FILE` - Specify the output file name for image debugging
- `-r RENDERS` - Specify the number of renders between saves
- `-P` - Persist animations across restarts
- `-T` - Run test animation
- `-L PORT` - Specify local connection port number
- `-C` - Connect to a running server with a command line

## `led.config` Options
### `numLEDs`
The number of LEDs in the strip can be set using `numLEDs=#`. The default is `240` LEDs.
### `persist`
The server will persist animations across restarts if persist is set to true using `persist=true`.
The default is `false`.
### `pin`
The pin can be set using `pin=#`. The default is pin `12`.
### `ports`
The ports used can be set using a space-delimited list of port numbers (e.g. `ports=5 6`).
### `renders`
When using the image debugging feature, the number of renders before saving can be set
using `renders=#`. The default is `1000` renders.