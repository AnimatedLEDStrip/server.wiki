The AnimatedLEDStripServer supports connecting to it with a command line interface from the same device.
This is done by starting another instance of the ledserver jar file with the `-C` flag.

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