# Networking
**Next Section:** [broken link]()   
### Overview of networking
The networking system collects data, settings, and available commands and packages the data up. This package is sent to a server to be distributed to the clients. 
### Communication 

### Network Settings

### Data Sender

### Command

### Command Tracker

### Packets
Creating a packet
1. Create a packet object: `PacketObject packet = new PacketObject();`
2. Set a destination: `packet.setDestionation("DestinationString");`
3. Set a command: `packet.setCommand("CommandString");`
4. add data nodes `packet.addNode(new PacketNode("key", value))`
Sending a packet
1. call the method `Communication.sendToServer(packet)`







