**Create a command:**  `Command command = new Command("CommandName", isCommandEnabled)`

**Add new command to tracker:** `CommandTracker.registerCommand(new Command("CommandName", isCommandEnabled))`

**Enable/Disable a command:** to enable a command call the `CommandTracker.setCommandEnabled("NameOfCommand", boolValue)`. This will set the local value if the command is available and automatically create and send a packet to the server to change the server's value. 

**Notify Objects:** the notify object that is called by a command to let other scripts to know the command was set to execute. To use it create and store a NotifyObject and then register it to a command using `CommandTracker.registerNotifyObject("NameOfCommand", notifyObject)`

**Updating the server:** The command tracker will automatically send any added or changed command to the server.

**Activating a command:** Calling the method `recievedCommand()` passing in a packet with the command name as the command will execute the command.