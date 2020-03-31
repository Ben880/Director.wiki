# Networking
**Next Section:** [broken link]()   
### Overview of networking
The networking system collects data, settings, and available commands and packages the data up. This package is sent to a server to be distributed to the clients. 
### Pages
* [ServerConnection](https://github.com/Ben880/Director/wiki/ServerConnection)
* [Command Tracker](https://github.com/Ben880/Director/wiki/CommandTracker)

### Network Settings
The network settings keep track of needed data for the system to work and are handled privately by ServerConnection 

### Metrics Compiler

**Sending Metrics:** the networking system automatically compiles the data from `DirecorObjects.getData().getFloatList()` into a packet and sends it to the server every 100ms. To send data simply add the data to the data list.










