# Networking
**Next Section:** [broken link]()   
### Overview of networking
The networking system collects data, settings, and available commands and packages the data up. This package is sent to a server to be distributed to the clients. 
### Communication 

**Sending a packet:**
* call the method `Communication.sendToServer(PacketObject);`
* for more info on creating packets see the packets section

**Closing the connection:** closing the connection is handled by the `OnApplicationQuit()` method. This is called automatically when the Unity game stops.

### Network Settings

### Metrics Compiler

**Sending Metrics:** the networking system automatically complies the data from `DirecorObjects.getData().getFloatList()` into a packet and sends it to the server every 100ms. To send data simply add the data to the data list.

### Command Tracker

**Create a command:**  `Command command = new Command("CommandName", isCommandEnabled)`

**Add new command to tracker:** `CommandTracker.registerCommand(new Command("CommandName", isCommandEnabled))`

**Enable/Disable a command:** to enable a command call the `CommandTracker.setCommandEnabled("NameOfCommand", boolValue)`. This will set the local value if the command is available and automatically create and send a packet to the server to change the server's value. 

**Notify Objects:** the notify object that is called by a command to let other scripts to know the command was set to execute. To use it create and store a NotifyObject and then register it to a command using `CommandTracker.registerNotifyObject("NameOfCommand", notifyObject)`

**Updating the server:** The command tracker will automatically send any added or changed command to the server.

**Activating a command:** Calling the method `recievedCommand()` passing in a packet with the command name as the command will execute the command.

### Packets
**Overview:**
To send and receive data the networking system uses packets. Each packet(`PacketObject`) has a destination, a command, and a list of data nodes(`PacketNode`). The destination is how each end knows what class to send the packet to, the command is how each class knows what to do with the packet, and the data (which is optional) is what the class would use to execute a command.

**Creating a packet:**
1. Create a packet object: `PacketObject packet = new PacketObject();`
2. Set a destination: `packet.setDestionation("DestinationString");`
3. Set a command: `packet.setCommand("CommandString");`
4. add data nodes `packet.addNode(new PacketNode("key", value));`

**Sending a packet:**
* call the method `Communication.sendToServer(PacketObject);`

**Parsing a string into a packet:**
* call the method `PacketObject.parseString("StringToParse");`

**Packet to String:**
* call `PacketObject.toString()`

**Methods for accessing packet data:**
* `getDestination()` get destination string.
* `getCommand()` get command string.
* `numberOfNodes()` get int for number of nodes.
* `getNode(int index)` get a PacketNode at an index.
* `int findIndexOfNodeWithKey(string keyName)` get the int index of the node with name.









