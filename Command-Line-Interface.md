The AnimatedLEDStripServer supports connecting to it with a command line interface from the same device.
This interface will receive all logging outputs and can control the server by running commands listed
below.

## Connecting
Start another instance of the ledserver jar file with the `-C` flag. To use a port other than the default
`1118`, add the `-L PORT` flag.

## Commands
### `quit`
Stop the server and close the command line connection.
### `exit`
Exit the command line connection (server continues to run).
### `debug`
Change logging level to debug.
### `trace`
Change logging level to trace.
### `info`
Change logging level to info.
### `clear`
Clear the LED strip (i.e. turn off all pixels).
### `show`
Print a list of all running animations.
### `show ID`
Print information about a specific running animation.
### `end ID`
End a specific running animation.
### `end all`
End all running animations.
### `help`
Show a help message.