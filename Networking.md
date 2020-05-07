# Networking

For server-side networking see [Director Server](https://github.com/Ben880/Director-Server/wiki)

### Overview of networking
The networking system collects data, settings, and available commands and packages the data up. This package is sent to a server to be distributed to the clients. 
### Pages
* [Server Connection](https://github.com/Ben880/Director/wiki/ServerConnection)
* [Command Tracker](https://github.com/Ben880/Director/wiki/CommandTracker)
* [Routing Protobufs](https://github.com/Ben880/Director/wiki/Routing)

### Network Settings
The network settings keep track of needed the name of the client and if the session is public

### Network Config
The network settings keep track of port and IP needed by ServerConnection 

### Metrics Compiler

**Sending Metrics:** the networking system automatically compiles the data from `DirecorObjects.getData().getFloatList()` into a packet and sends it to the server every 100ms. To send data simply add the data to the data list.










