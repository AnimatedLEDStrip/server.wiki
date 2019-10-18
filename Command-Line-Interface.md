The AnimatedLEDStripServer supports connecting to it with a command line interface from the same device.
This interface will receive all logging outputs and can control the server by running commands listed
below.

## Connecting
Start another instance of the ledserver jar file with the `-C` flag. To use a port other than the default
`1118`, add the `-L PORT` flag.

## Commands
### `quit`
Stops the server and exits the command line connection.
### `exit`
Exits the command line connection (server continues to run).
### `debug`
Change logging level to debug.
### `trace`
Change logging level to trace.
### `info`
Change logging level to info.
### `clear`
Clear all pixels on the strip (i.e. turn off all pixels).
### `show`
Show a list of all running animations.
### `show ID`
Show information about a specific animation.
### `end ID`
End a specific animation.
### `end all`
End all running animations.